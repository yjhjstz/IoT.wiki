## tutorial

### 配置连接数据库
- 新增 `config/config.js` 文件
 ```js
'use strict';
var config = {
    name: 'production',
    mongodb: 'mongodb://user:pass@host1:port1,host2:port2/iot?replicaSet=name'
};

module.exports = config;
```
- app.js
```js
 var mongoose = require("mongoose");
 // Connect to mongodb
 mongoose.connect(config.mongodb, function(err) {
    if (err) throw err;
    console.log("Successfully connected to mongodb");
 });
```

### 定义 Schema
- models/air.js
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
airSchema.index({location: '2dsphere'});

const ModelClass = mongoose.model('air', airSchema);

module.exports = ModelClass;
```

### 数据接收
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
### 数据保存
- mqtt/stats.js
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