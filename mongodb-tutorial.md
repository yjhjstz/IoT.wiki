## 实例申请
### Step1 拿到阿里云账号，登陆

### Step2 控制台新建实例
新建实例： https://mongodb.console.aliyun.com/#/buy/mongodb?chargeType=PostPaid

新建实例时，请选择『按量付费』类型，并需要选择合适的CPU 内存规格，磁盘空间、并设置 root 密码（后续连接实例需要用到）。
![](https://cloud.githubusercontent.com/assets/3832082/24092798/89a847f0-0d8b-11e7-9db4-d5c979ad3154.png)

## 连接实例
实例创建成功后，你可以在控制台查看实例的详细信息，包括复制集节点信息、复制集名称，用于客户端 Driver 连接的 Connection String)，根据这些信息就能通过 MongoDB 的客户端 Driver 来访问实例。
![rs1](https://cloud.githubusercontent.com/assets/3832082/24092979/9597350c-0d8c-11e7-898f-7dd559b23ba4.png)

* 配置连接数据库, 新增 `config/config.js` 文件
```js
'use strict';
var config = {
    name: 'production',
    mongodb: 'mongodb://user:pass@host1:port1,host2:port2/iot?replicaSet=name&authSource=admin'
};

module.exports = config;
```
`user:pass`填购买时配置的用户名和密码

`host1:port1` 填节点1的信息，`host2:port2` 填节点2的信息。`replicaSet=name`的`name`替换成副本集的名称。


不使用默认的 `admin` 库，而是用 `admin` 鉴权创建 `iot`库。

生产环境连接 MongoDB 实例时，请确保按复制集的方式正确连接，以保证服务的高可用。