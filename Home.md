## tutorial

### 1 配置连接数据库
- 新增 `config/config.js` 文件
```js
'use strict';
var config = {
    name: 'production',
    mongodb: 'mongodb://user:pass@host1:port1,host2:port2/iot?replicaSet=name&authSource=admin'
};

module.exports = config;
```

不使用默认的 `admin` 库，而是用 `admin` 鉴权创建 `iot`库。

- app.js 连接 DB
```js
 var mongoose = require("mongoose");
 // Connect to mongodb
 mongoose.connect(config.mongodb, function(err) {
    if (err) throw err;
    console.log("Successfully connected to mongodb");
 });
```
执行 `$ node app.js`， 验证是否能成功连接。

### 2 定义 Schema
The various built-in Mongoose Schema Types.
   - String
   - Number
   - Date
   - Buffer
   - Boolean
   - Mixed
   - ObjectId
   - Array


- **models/air.js**

```js
const mongoose = require('mongoose');
const Schema = mongoose.Schema;

const airSchema = new Schema({
    sensorId: { type: Number, default: 0 },
    updated: { type: Date, default: Date.now },
    count: { type: Number, default: 0 },
    sum: { type: Number, default: 0 },
    pm25: [ {} ],
    probe: String,
    location: []
});

airSchema.index({updated:-1, sensorId:1}, {unique: true}); // schema level

const ModelClass = mongoose.model('air', airSchema);

module.exports = ModelClass;
```

### 3.1 数据接收
- mqtt/mqttBroker.js
```js
broker.on('published', function(packet, client){
    console.log(chalk.blue(packet.topic)+'  ' + packet.payload.toString());
    switch(packet.topic) {
        case '/stats/air':
            stats.saveMetrics(packet.payload.toString());
            break;
    }
});
```
### 3.2 数据保存函数
- models/stats.js
```js
'use strict';
const util = require('../utils/common');
const Air = require('../models/air');

// save data to mongodb
exports.saveMetrics = (payload) => {
    var json = JSON.parse(payload);
    if(!json) return;
    var date = new Date(json.updated);
    var ts = util.formatSecond(date);
    var seconds = date.getSeconds();
    var val = {};
    val[seconds] = json.pm25;
    var query = {updated: ts, sensorId:json.sensorId };
    Air.update(query, {$addToSet: {'pm25': val },
                       $set:{ probe: json.probe, location: json.location},
                       $inc: { count: 1, sum: json.pm25 }
                      }, {upsert:true}, function(err, raw) {
          if (err) throw err;
          console.log(raw);
    });
}
```
### 3.3  mock data
* run server: node bin/www
* run mock client: node client/client.js 1

### 3.4 DMS  查看数据
访问Demo：http://106.15.33.105:8001 ,查看AQI指数。

### 4 MapReduce 数据分析
```js
'use strict';
var Air = require('../models/air');


module.exports.getAvgPm25ByID = function(query, callback) {
    var o = {}, self = this;
    o.query = query;
    o.map = function () {
        var ts = this.updated;
        var time = new Date(ts.getFullYear(), ts.getMonth(), ts.getDay());

        emit({ts: time, sensorId: this.sensorId }, this.sum/this.count);
    };
    o.reduce = function (key, values) {
        return Array.sum(values) / values.length;
    };

    o.out = { replace: 'avgPm25ByID' };
    o.verbose = true;

    Air.mapReduce(o, function (err, model, stats) {
      console.log(stats);
      model.find().exec(function (err, docs) {
        callback(err, docs);
      });
    });
};
```