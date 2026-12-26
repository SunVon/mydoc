客户端 → Ocelot 网关 → Consul 服务发现 → 微服务
Ocelot: www.threemammals.com/ocelot
Consul: https://www.consul.io 下载consule，启动cmd -> consule.exe agent -dev 
访问：localhost:8500
Polly

Polly 是 .NET 生态的弹性与瞬时故障处理库——专门解决"下游调用失败了该怎么办"。接在你前面那条链路里，它就是 Ocelot 熔断/重试那层能力的真正实现者.
Ocelot 负责路由，Polly 负责"路由过去之后失败了怎么办"，两者是上下游互补，不是替代


1. Nginx 的定位：高性能入口
核心能力：反向代理、负载均衡，背后对接单个集群。
突出优势：高性能、高吞吐、安全。
本质：更偏向于基础设施层的流量入口，擅长处理高并发连接和静态资源，作为统一接入层非常成熟。
2. Ocelot 的定位：业务治理路由
核心能力：同样具备反向代理、负载均衡，但强调可以覆盖N组集群（多服务场景）。
突出优势：本质为了做路由，以及各种服务治理（如限流、熔断、JWT鉴权、请求聚合等）。
本质：更偏向于应用层的业务网关，适合微服务架构中需要精细路由和治理的场景。


RabbitMQ: www.rabbitmq.com --RabbitMQ Server; (www.erlang.org--Erlang语言运行环境)
    Using(IModel channel=connection.CreateModel()){
        channel.QueueDeclare
        channel.ExchangeDeclare
        channel.QueueBind
        channel.BasicPublish        
    }
    Using(IModel channel=connection.CreateModel()){
        var consumer=new EventingBasicConsumer(channel)
        consumer.Received+=(model,ea)=>{

        }
        channel.BasicConsume
    }


这俩经常被放一起讲，但根本不是竞品——一个是"进程内"的消息调度，一个是"跨进程/跨机器"的消息传输。​ 你前面那套架构链里，MediatR 活在单个微服务内部，进程内（同一个 AppDomain）
RabbitMQ 活在服务与服务之间。跨进程、跨机器、跨语言。
但 MediatR 现在收费了（这点必须知道）2025 年 7 月起

DDD(Domain Driven Design)领域驱动设计
CQRS(Command Query Responsibility Segregation)命令查询职责分离
    