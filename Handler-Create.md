Create handler:

![handler](https://github.com/yangxikun/monitor-man/raw/master/static/images/handler.png)

You can create/debug handler to handle collection test failures.

handler is some js code that will be run by [safe-eval](https://www.npmjs.com/package/safe-eval), and you can use some injected variable:
* failures: failure assertion or testscript
* [console](https://nodejs.org/api/console.html)
* [redis](https://www.npmjs.com/package/redis)
* [request](https://www.npmjs.com/package/postman-request)
* [date](https://www.npmjs.com/package/date-and-time)
* [sprintf/vsprintf](https://www.npmjs.com/package/sprintf-js)
* handlerParams: collection relate info passed to handler, see collection create

For simple example:
```js
(async function() {
    // send message to alarm system
    return 'Hello monitor-man.';
})()
```

complicated example:
```js
(async function() {
    // collect debug info
    var debug = [];
    //var handlerParams = JSON.parse('{"groupName": "alarm_group", "errExpire": 7200, "errThreshold": 16}')
    debug.push(handlerParams)
    
    // send message to alarm system
    var alarm = function(groupName, subject, content) {
        debug.push('send alarm')
        request.post({url: "http://alarm.corp.net", form: {group_name: groupName, subject: subject, content: content}},  function(error, response, body){
            console.log(sprintf("%s alram.result: error %s response %s body %s ", groupName, error, JSON.stringify(response), body))
        });
    };

    // check error threshold
    for (var id in failures) {
        for (var index in failures[id].failures) {
            var failure = failures[id].failures[index]
            var execution = failures[id].execution
            debug.push(failure.error.message);
            if (failure.parent.info) {
                var parentName = failure.parent.info.name;
            } else { // postman folder
                var parentName = failure.parent.name;
            }
            var key = sprintf('%s-%s', parentName, failure.source.name);
            debug.push(key);
            var count = await redis.incrAsync(key);
            if (count == 1) {
                redis.expireAsync(key, handlerParams.errExpire);
            }
            debug.push(count)
            if (count === handlerParams.errThreshold) {
                debug.push("call alarm")
                alarm(handlerParams.groupName, sprintf('%s %s message: %s', failure.parent.info.name, failure.source.name, failure.error.message), execution);        
            }   
        }
        
    }
    
    return debug
})()
```