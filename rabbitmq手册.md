Rabbitmq部署文档
[[toc]]

----
#!20 __一、下载Rabbitmq__!

- 官网地址: http://www.rabbitmq.com/
- 下载地址: http://www.rabbitmq.com/download.html

#!20__二、配置yum源__!

``` 
vim /etc/yum.repos.d/rabbitmq.repo
``` 
``` 
[bintray-rabbitmq-server]
name=bintray-rabbitmq-rpm
baseurl=https://dl.bintray.com/rabbitmq/rpm/rabbitmq-server/v3.6.x/el/7/
gpgcheck=0
repo_gpgcheck=0
enabled=1
``` 

#!20__三、yum安装rabbitmq__!
```
yum install rabbitmq-server -y
```
#!20__四、配置mq环境变量__!
```
vim /etc/rabbitmq/rabbitmq-env.conf 
```
```
#数据基础目录
RABBITMQ_MNESIA_BASE=/data/rabbitmq
#日志目录
RABBITMQ_LOG_BASE=/data/logs
#NODENAME=rabbit@gztxy-erp-test-mq001
```
#!20__五、修改主机名__!
```
hostnamectl set-hostname mq001
```
#!20__六、启动rabbitmq__!
```
#创建mq需要的目录
mkdir -p /data/rabbitmq
mkdir -p /data/logs
chown -R rabbitmq:rabbitmq /data/rabbitmq
chown -R rabbitmq:rabbitmq /data/logs
#设置开机启动，并运行mq
systemctl enable rabbitmq-server
systemctl start rabbitmq-server
```
#!20__七、开启web管理插件、创建用户，并设置权限__!
```
rabbitmqctl add_user admin admin
rabbitmqctl set_user_tags admin administrator
rabbitmqctl  set_permissions -p / admin '.*' '.*' '.*'
rabbitmq-plugins enable rabbitmq_management
```
#!20__八、集群配置__!
- 在其他服务器重复以上步骤（即：1---8步，注意： !!#ff0000 第5步修改主机名要设置为不同主机名!! ）
```
#如下，不同机器设置不同主机名：
hostnamectl set-hostname mq001
hostnamectl set-hostname mq002
hostnamectl set-hostname mq003
...
```
- 在mq集群所有主机绑定host，如：
```
cat /etc/hosts

10.125.2.21 mq001
10.125.2.22 mq002
10.125.2.23 mq003
```
- 同步第一台mq的.erlang.cookie到所有mq集群中
```
for i in  mq02 mq03 ;do scp /var/lib/rabbitmq/.erlang.cookie $i:/var/lib/rabbitmq/.erlang.cookie ;done
```
- 将集群中其他节点加入到主节点（在第2、3台机器操作）
```
rabbitmqctl stop_app
join_cluster rabbit@mq001 --ram
rabbitmqctl start_app
```
- 设置集群镜像同步，避免挂掉一个节点后消息丢失
```
rabbitmqctl set_policy -p / ha-all "^" '{"ha-mode":"exactly","ha-params":2,"ha-sync-mode":"automatic"}'
```
- 至此rabbitmq 集群即安装完毕，如果需要用负载均衡，可以用haproxy或者公有云的LB

#!20__九、集群中的节点类型__!

- 在rabbitmq中节点有两种类型
1、Disc（磁盘节点）：集群中最少要拥有一个磁盘 node。 磁盘 node 同时在内存和磁盘上保存状态信息；而内存 node 不像磁盘 node 那样必须在磁盘上保存信息，故内存 node 具有更高效的性能。
2、RAM（内存节点）：内存 node 只在内存中保存状态信息（除了 queue 内容的特殊情况，即如果将 queue 的属性设置为 persistent 或者出现要存放的数据量太大不适合放在内存中的情况时，queue 中的内容会被存放到磁盘上）

- 节点类型的操作方法
```
#加入集群时指定节点类型
rabbitmqctl join_cluster <clusternode> [--ram] 
#更改集群中的节点类型
rabbitmqctl change_cluster_node_type {disc | ram}
```

#!20__十、集群模式__!
- 普通模式：queue创建之后，如果没有其它policy，则queue就会按照普通模式集群。对于Queue来说，消息实体只存在于其中一个节点，A、B两个节点仅有相同的元数据，即队列结构，但队列的元数据仅保存有一份，即创建该队列的rabbitmq节点（A节点），当A节点宕机，你可以去其B节点查看，./rabbitmqctl list_queues发现该队列已经丢失，但声明的exchange还存在。
 1. 优点：性能高，吞吐量大。
 2. 缺点：如果集群中有一个节点挂了，存在消息不可以、或者丢失的情况。
 3. 使用场景：高吞吐量，对消息丢失依赖不大。
 4. 配置方法：rabbitmqctl join_cluster 加入集群后，就是普通模式。
- 镜像模式：消息实体会主动在镜像节点间同步，而不是在consumer取数据时临时拉取。消息实体会主动在镜像节点间同步，而不是在consumer取数据时临时拉取。
 1. 优点：做到了HA，如果有节点挂了，不会导致消息丢失、不可用。
 2. 缺点：性能不如普通好。
 3. 使用场景：适用于消息依赖比较严重的业务，吞吐量不高的业务，具体情况需根据业务场景评估。
 4. 配置方法：rabbitmqctl join_cluster 加入集群后，需要创建一个policy
```
- 所有队列在所有主机都镜像
rabbitmqctl set_policy -p / ha-all "^" '{"ha-mode":"all"}'
- 所有队列最少在一个节点上进行镜像，并强制同步，保证镜像的完整性。
rabbitmqctl set_policy -p / ha-all "^" '{"ha-mode":"exactly","ha-params":2,"ha-sync-mode":"automatic"}'
```

#!20__十一、rabbitmq.config 配置文件详解__!

||参数||~描述||默认值 ||
|| ```tcp_listeners```||监听AMQP连接的端口或主机。||5672 ||
||```num_tcp_acceptors```||Erlang进程的数量，接受TCP监听器的连接数。||10||
||```handshake_timeout``` ||对AMQP 0-8/0-9/0-9-1握手的最大时间(在套接字连接和SSL握手之后)，以毫秒为间隔.||10000||
|| ```ssl_listeners```||用于SSL连接|| ||
||```num_ssl_acceptors``` ||用于接受SSL监听连接的Erlang进程的数量。||1||
||```ssl_options``` ||	SSL配置参数. 详情请看 [SSL documentation.](http://www.rabbitmq.com/ssl.html#enabling-ssl) || ||
||```ssl_handshake_timeout``` ||SSL握手超时，以毫秒为间隔。||5000||
||```vm_memory_high_watermark``` ||触发流控制的内存阈值。详情请看 [memory-based flow control](http://www.rabbitmq.com/memory.html)||0.4||
||```vm_memory_high_watermark_paging_ratio``` ||设置当内存使用超过总内存百分比多少时，队列开始将消息持久化到磁盘以释放内存。||0.5||
||```disk_free_limit``` ||||0.5||
||```log_levels``` ||RabbitMQ存储数据的分区的磁盘空间限制。当可用的磁盘空间低于这个限制时，就会触发流控制。值可以相对于RAM的总数设置(例如，内存比例，1.0)。该值也可以设置为整数的字节数。或者，单位(例如“50 mb”)。默认情况下，空闲磁盘空间必须超过50MB。||50000000||
||```frame_max``` ||框架最大允许大小(以字节为单位)与消费者进行数据交换。设置为0意味着“无限”，但会在一些QPid客户端触发一个bug。<br>设置更大的值可能会提高吞吐量;<br>设置较小的值可能会提高延迟。||131072||
||```channel_max``` ||与消费者进行谈判的最大允许数量。设置为0意味着“无限”。<br>使用更多的通道会增加代理的内存占用。||0||
||```channel_operation_timeout``` ||通道操作超时为毫秒(内部使用，由于消息传递协议的差异和限制而不直接暴露于客户机)。||15000||
||```heartbeat``` ||该值表示服务器在连接中发送的心跳延迟，在几秒钟内。优化框架。如果设置为0，则会禁用心跳。客户端可能不会遵循服务器的建议，请参阅AMQP参考以了解更多细节。<br>在有大量连接的情况下，禁用心跳可能改善性能，但可能会导致连接在关闭非活动连接的网络设备的出现。||60||
||```default_vhost``` ||当RabbitMQ创建一个新的数据库时，创建一个虚拟主机。交换amq.rabbitmq.logwill存在于这个虚拟主机中。||/||
||```default_user``` ||	当RabbitMQ从头创建一个新数据库时，要创建用户名。 ||guest ||
||```default_pass``` ||默认用户的密码。||guest||
||```default_user_tags``` ||默认用户的标记。||administrator||
||```default_permissions``` ||在创建时分配给默认用户的权限。 || ||
||```loopback_users``` ||只允许通过环回接口连接到代理的用户列表(即localhost)。 如果您希望允许缺省的来宾用户远程连接，则需要将其更改为||guest||
||```cluster_nodes``` ||当一个节点开始第一次启动时，将它设置为使集群自动发生。元组的第一个元素是节点试图集群到的节点。第二个元素是磁盘或ram，并确定节点类型。||disc||
||```server_properties``` ||键值对的列表，在连接上向客户端宣布。|| ||
||```collect_statistics``` ||统计数据收集模式。主要与管理插件有关。选项有:<br>  none (不要发布统计数据)<br>coarse (发出每个队列/每个通道/每个连接统计信息)<br>fine (发出的每条数据)<br>通常情况下不需要设置该参数||none||
||```collect_statistics_interval``` ||统计数据收集间隔以毫秒为间隔。 ||5000 ||
||```management_db_cache_multiplier``` ||管理插件将缓存诸如队列清单之类的代价较高的查询的时间。缓存将把最后一个查询的运行时间乘以这个值，并在此时间内缓存结果。 ||5 ||
||```auth_mechanisms``` ||SASL authentication mechanisms to offer to clients. ||['PLAIN', 'AMQPLAIN'] ||
||```auth_backends``` || List of authentication and authorisation backends to use.<br>Other databases than rabbit_auth_backend_internalare available through plugins.||[rabbit_auth_backend_internal] ||
||```reverse_dns_lookups``` ||设置为true，让RabbitMQ对客户端连接执行反向DNS查找，并通过rabbitmqctl和管理插件呈现该信息。 ||false ||
||```delegate_count``` ||用于集群内部通信的委托进程的数量。当为多核CPU时可以考虑设置该值 ||16 ||
||```trace_vhosts``` ||Used internally by the tracer. 通常情况下不需要设置该参数 || ||
||```tcp_listen_options``` ||默认的套接字选项。通常情况下不需要设置该参数 || ||
||```hipe_compile``` ||设置为true，使用HiPE预编译RabbitMQ的部分，这是Erlang的即时编译器。这将增加服务器的吞吐量，以增加启动时间的成本。<br>您可能会看到，在启动时延迟几分钟，您的性能会提高20-50%。这些数据是高度工作负载和硬件依赖的。<br>HiPE支持可能不会编译到您的Erlang安装中。如果不是这样，<br>启用这个选项只会导致一个警告消息被显示，而启动将照常进行。例如，Debian/Ubuntu用户需要安装erlangbase-base-hipe包。<br>HiPE在某些平台上是不可用的，尤其是Windows。<br>HiPE在17.5之前就已经知道了erlangp/otp版本的问题。HiPE推荐使用最新的erlangp/otp版本 ||false ||
||```cluster_partition_handling``` ||如何处理网络分区。可用模式:  ||ignore ||
||```cluster_keepalive_interval``` ||节点应该多频繁地将keepalive消息发送到其他节点(以毫秒为单位)。请注意，这与netticktime不一样; 错过的keepalive消息不会导致节点被认为挂机。 ||10000 ||
||```queue_index_embed_msgs_below``` ||在消息的字节数中，消息将被直接嵌入到队列索引中。详情请看 persister tuning||4096 ||
||```msg_store_index_module``` || 用于队列索引的实现模块。||rabbit_msg_store_ets_index ||
||```backing_queue_module``` || 队列内容的实现模块。通常情况下不需要设置该参数|| rabbit_variable_queue||
||```msg_store_file_size_limit``` ||Tunable value for the persister.  通常情况下不需要设置该参数 || ||
||```mnesia_table_loading_retry_limit``` ||在等待集群中的Mnesia tables可用时，需要重试的次数。 ||16777216 ||
||```mnesia_table_loading_retry_timeout``` ||在集群中等待每个重试的时间，以便可用。|| 30000||
||```queue_index_max_ journal_entries``` ||Tunable value for the persister.  通常情况下不需要设置该参数 ||65535||
||```queue_master_locator``` ||Queue master定位策略 ||client-local||
||```lazy_queue_explicit_gc_run_operation_threshold``` ||调优： 只有在内存压力下有延迟队列时。<br>这是触发垃圾收集器和其他内存减少活动的阈值。一个低的值可以降低性能，一个高的值可以提高性能，但是会导致更高的内存消耗。通常情况下不需要设置该参数 ||1000||
||```queue_explicit_gc_run_operation_threshold``` ||调优： 在内存压力较大时。<br>这是触发垃圾收集器和其他内存减少活动的阈值。一个低的值可以降低性能，一个高的值可以提高性能，但是会导致更高的内存消耗。通常情况下不需要设置该参数 ||1000 ||

#!20__十二、rabbitmq-env.conf 环境详解__!、

||变量||~描述||默认值 ||
||```RABBITMQ_NODE_IP_ADDRESS``` ||如果想绑定到一个固定的IP可以使用此变量. 如果要绑定到两个或两个以上只能通过rabbitmq.config中的tcp_listeners来设置。 ||默认为空字符串，即绑定所有网络接口||
||```RABBITMQ_NODE_PORT``` ||供客户端建立连接端口 || 5672||
||```RABBITMQ_DIST_PORT``` || 用于节点和CLI工具连接的端口， 如果rabbitmq.config中配置了kernel.inet_dist_listen_min 或 kernel.inet_dist_listen_max该参数将被忽略|| RABBITMQ_NODE_PORT + 20000||
||```RABBITMQ_NODENAME``` ||Unix*: rabbit@$HOSTNAME <br>Windows: rabbit@%COMPUTERNAME%|| 节点名字， 必须唯一 ||
||```RABBITMQ_CONF_ENV_FILE``` ||rabbitmq-env.conf/rabbitmq-env-conf.bat 默认位置， 不同系统不同安装方式位置也不同，如果默认位置没找到则需在该位置手动创建一个 || ||
||```RABBITMQ_CONFIG_FILE``` ||	rabbitmq.config 默认位置。 如果默认位置没找到则需在该位置手动创建一个 || ||
||```RABBITMQ_USE_LONGNAME``` ||如果配置为true， 这将导致RabbitMQ使用完全限定的名称来标识节点 || false||
||```RABBITMQ_SERVICENAME``` ||服务名称 || ||
||```RABBITMQ_CONSOLE_LOG``` || || ||
||```RABBITMQ_CTL_ERL_ARGS``` || 在调用rabbitmqctl时使用的erl命令的参数。应该仅用于调试目的。|| None||
||```RABBITMQ_SERVER_ERL_ARGS``` ||在调用RabbitMQ服务器时使用的erl命令的标准参数， 应该仅用于调试目的|| ||
||```RABBITMQ_SERVER_ADDITIONAL_ERL_ARGS``` ||在调用RabbitMQ服务器时使用的erl命令的附加参数。这个变量的值被附加到参数的默认列表(RABBITMQ_SERVER_ERL_ARGS).|| ||
||```RABBITMQ_SERVER_START_ARGS	``` || 在调用RabbitMQ服务器时使用的erl命令的额外参数。这不会覆盖RABBITMQ_SERVER_ERL_ARGS.|| ||
||```HOSTNAME``` ||当前机器名称 || ||
||```COMPUTERNAME``` ||当前机器名称， windows使用该变量 || ||
||```ERLANG_SERVICE_MANAGER_PATH	``` ||erlsrv.exe的路径， erlsrv.exe这个是erlang服务的包装脚本|| ||

#!20__十三、系统优化建议__!、
```
vim /etc/security/limits.conf
rabbitmq    soft    nofile    40960
rabbitmq    hard    nofile    40960
```
 


 