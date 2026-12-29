---
title: "kafka - useable"
date: 2026-12-29
tags: ["Kafka", "高可用", "ISR", "Raft"]
excerpt: "一个 partition 有 3 个同步副本，min.insync.replicas 配成 2，到底要等几个副本写完？如果最后只剩下一个副本，它能不能成为 leader？"
---

# kafka - useable

这篇文章主要讲解一下 kafka 在实现高可用的路径上做了哪些事情，它又为什么选择了一种叫做 ISR 的同步方式，而不是选择 raft 算法来作为数据同步的依据。

我们在[上一篇文章](/blog/tool/kafka-producer-consumer/)中讲到 consumer 是主动去 broker 拉取消息的，其实 kafka 在做副本同步的时候也是这么做的。

比如说一个 partition 的复制因子是 3，那么这个 partition 一共有 3 个副本 A、B、C，A 是 leader，B 和 C 是 follower。生产者把消息发送给 A，B 和 C 就和 consumer 一样，主动去 A 拉取消息，批量写到自己的日志里。

kafka 中有一个特殊的节点叫做 controller，它负责和各个 broker 通信，同时分发元数据信息。那么如何判断 C 所在的 broker 是否存活呢？如果它还活着，是不是就说明 C 的数据跟得上 A 呢？

1. 对于 broker 而言，在给定时间内要和 controller 进行通信，即保持心跳。这个超时时间通过 `broker.session.timeout.ms` 配置。
2. 对于 follower 而言，该 partition 的数据不能落后 leader 太多。那这个太多是多少条消息呢？kafka 这里看的是有多久没追上过 leader 的日志末尾了，具体时间通过 `replica.lag.time.max.ms` 配置。

kafka 把每个 partition 中保持同步的副本放在一个集合里，叫做 [ISR](https://kafka.apache.org/44/design/design/#replication)（In-Sync Replicas），这里面也包括 leader。所以同一个 broker 上，可能 partition 0 的副本被移出了 ISR，partition 1 的副本还在自己的 ISR 里面。等 partition 0 的副本追上了自己的 leader，就可以再加回来。

在简单介绍了 ISR 之后，我们来了解一下对于生产者和消费者有哪些配置和影响。

首先对于生产者来说，它有一个配置叫做 `acks`，为 0 表示不等 broker 返回，为 1 表示只等待 leader 写完自己的日志就返回，为 -1（也就是 all）表示等待所有的同步副本写完。

同时还可以给 topic 指定 ISR 的最小写入规模 `min.insync.replicas`。对于 `acks=all` 的写入，只有当 ISR 的规模达到指定的最小值时，分区才会接受写入操作。

对于消费者而言，假设我们发送的是一条普通的非事务消息，那么消费者想要看到这条消息就必须满足两个条件。

1. 这条消息已经被复制到所有的同步副本中。
2. 同步副本的数量不少于 `min.insync.replicas`。

这里我有一个问题，假如 A、B、C 都在 ISR 里面，我把 `min.insync.replicas` 配置成 2，那么 A 和 B 都写完了，C 还没写，消费者能看到这条消息吗？

看不到，还得等 C。即使我配置了 `acks=1`，生产者早就收到成功的回复了，消费者还是看不到。

那如果 C 一直没写呢？等到 leader 把 C 移出 ISR，A 和 B 就是全部的同步副本了，这条消息就可以提交了。

假如消费者已经把这条消息消费了，C 还没来得及同步，A 和 B 就都宕机了，能让 C 成为 leader 吗？

如果让 C 成为 leader，等到 A 和 B 恢复了，还得反过来跟 C 同步，那我们刚刚消费过的这条消息就丢了。

kafka 还有一个配置是关于谁可以参加选举的，叫做 `unclean.leader.election.enable`，默认是 false。上面这种情况下就只能等 A 或者 B 恢复，期间这个 partition 不可用。如果配置成 true，在没有其他安全人选的时候就允许选 C，代价就是可能丢失已经提交的消息。

## kafka 为什么不采用 raft 算法

我们都知道 raft 是保证副本一致性很常用的一个算法，kafka 在管理 metadata 的时候也用了 [KRaft](https://kafka.apache.org/44/operations/kraft/)，那为什么在同步 partition 的日志时没有用 raft 呢？

还是上面这个例子，我们就改一个地方，假如 C 也写完了这条消息，一直在 ISR 里面。现在 A 和 B 都宕机了，能不能选 C 呢？

假如用的是 [raft](https://www.usenix.org/system/files/conference/atc14/atc14-paper-ongaro.pdf)，A 当上 leader 之后收到一条新消息，A 和 B 写完就可以提交了。选举的时候也需要 2 票，那么不管哪两个副本投了票，至少有一个是 A 或者 B。再加上投票时会比较日志的新旧，就能保证新 leader 有这条消息。现在就算 C 有这条消息，它自己也凑不够 2 票。

对于 kafka 来说，前面我们一直在等 C 写完，等的好处在这里就体现出来了。每次 ISR 发生变化，kafka 都会把这个变化记录到集群元数据中。C 一直在 ISR 里面，已经提交的消息它都有，controller 就可以直接选 C 来做这个 partition 的 leader。当然这里有个前提，controller 自己还得有多数派在正常工作。

那现在生产者还能不能继续写呢？之前提交的消息我们还可以消费，但是别忘了，前面我们把 `min.insync.replicas` 配置成了 2，现在 ISR 里面只剩下 C 了，新的消息用 `acks=all` 去写就会失败。

那 kafka 为什么要这么做呢？我觉得主要有这么几个原因。

1. kafka 想用更少的副本来完成更高的容错。对于 raft 算法而言，如果你想在 f 个投票节点出现问题后还能继续选主和提交，你至少需要 2f+1 个投票节点。也就是说如果我们想要容忍两个节点出现问题，那么至少需要 5 个节点。这对于元数据来说或许可以接受，但是 kafka 里面存储的是海量数据，数据量可能是 TB 或者 PB 级别的，这样的存储和网络开销就非常大了。kafka 文档里说的 f+1 指的是上面的另一件事，3 个数据副本宕机了 2 个，只要剩下的那个副本一直在 ISR 里，已经提交的消息就还在。能不能继续写，还得看前面的配置。
2. Kafka 集群中可能存在成千上万个分区，每个分区都有自己的 Leader 和 Follower。如果每个分区都独立运行一套 Raft 协议，那么当某个 Broker 宕机时，它所负责的大量分区可能同时触发 Leader 选举，产生大量的选举请求和网络通信开销。Kafka 通过引入 Controller，集中管理各个分区的 Leader 和 ISR。当 Broker 发生故障时，Controller 可以批量处理多个分区的 Leader 变更，同时从整个集群的角度均衡 Leader 的分布。
3. Raft 的一致性保证依赖于稳定存储（Stable Storage），节点在响应相关 RPC 请求之前，需要将相应的持久化状态写入稳定存储，以确保节点崩溃重启之后不会丢失这些状态。

   而 Kafka 作为一个高吞吐量的消息系统，如果频繁执行 `fsync` 强制刷盘，等待磁盘完成持久化，就会严重影响写入性能。

   Kafka 允许数据先写入操作系统的 Page Cache（页缓存），通过多个副本之间的复制来提供数据持久性保障，再由操作系统在后台完成刷盘。

   即使某个副本因为宕机而丢失了尚未刷盘的数据，它也必须重新与 Leader 完成数据同步之后，才能重新加入 ISR。

   这种设计使得 Kafka 可以在保证数据可靠性的同时获得更高的写入吞吐量。

   注意，Raft 也可以通过批量刷盘优化性能，并不要求每条消息单独执行一次 `fsync`。

当然 raft 也有一个好处。假如 B 同步得很快，C 每次都慢一点，但是每次又都能在规定时间内追上 A，那么 C 会一直在 ISR 里面。这个时候用 `acks=all`，B 再快我们也得等 C，而 raft 等到 B 写完就可以提交了。
