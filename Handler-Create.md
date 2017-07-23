Create handler:

![handler](https://github.com/yangxikun/monitor-man/raw/master/public/images/handler.png)

You can create handler to handle collection test failures.

handler is some js code that will be run by [safe-eval](https://www.npmjs.com/package/safe-eval), and you can use some injected variable:
* [summary](https://github.com/postmanlabs/newman#newmanruncallbackerror-object--summary-object)
* [console](https://nodejs.org/api/console.html)
* [redis](https://www.npmjs.com/package/co-redis)
* [co](https://www.npmjs.com/package/co)
* [request](https://www.npmjs.com/package/postman-request)
* [date](https://www.npmjs.com/package/date-and-time)
* [sprintf/vsprintf](https://www.npmjs.com/package/sprintf-js)
* handlerParams: see collection create
* distribute: the value of distribute name environment variable(distribute branch only)

For simple example:
```js
function() {
    console.log(handlerParams, summary)
}()
```

complicated example:
```js
function() {
  var alarm = function(groupName, subject, content) {
      request.post({url: "http://alarm.com/alarm?", form: {group_name: groupName, subject: subject, content: content}},  function(error, response, body){
	        console.log(sprintf("%s alram.result: error %s response %s body %s ", groupName, error, response, body))
	    });
  };

  var failures = summary.run.failures;
  var length = failures.length;
  var _failures = {};
  for (var i=0; i < length; i++) {
    _failures[failures[i].cursor.ref] = failures[i];
  }
  length = summary.run.executions.length;
  for (var i=0; i < length; i++) {
    var failure = _failures[summary.run.executions[i].cursor.ref];
    if (failure) {
      failure['execution'] = JSON.stringify(summary.run.executions[i]);
    }
  }

  co(function* () {
    for (var id in _failures) {
      console.log(_failures[id].error.message);
      var key = sprintf('%s-%s-%s', _failures[id].parent.name, _failures[id].source.name, _failures[id].error.message);
      console.log(key)
      var count = yield redis.incr(key);
      redis.expire(key, handlerParams.errExpire);
      if (count > handlerParams.errThreshold) {
        yield redis.del(key);
        alarm(handlerParams.groupName, sprintf('%s %s message: %s', _failures[id].parent.name, _failures[id].source.name, _failures[id].error.message), _failures[id].execution);        
      }
    }
  }).catch(function (err) {
    console.log(err);
  });
}()
```