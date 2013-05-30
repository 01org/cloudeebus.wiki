## Javascript API

Following is a brief description of the cloudeebus Javascript Future interface and there methods. These APIs are designed to be somewhat similar to the [DOMFuture interface](http://dom.spec.whatwg.org/#futures). It is not directly used by the developer using cloudeebus js library because it is indirectly remapped by [cloudeebus.proxyObject](https://github.com/fpaut/cloudeebus/wiki/Api#cloudeebusproxyobject).

### `cloudeebus.Future(init)`
Creates a new cloudeebus.Future. The init callback is passed the associated resolver. If the callback throws an exception, the future's associated resolver's reject is run with the thrown exception.

### `newFuture = cloudeebus.Future.then([acceptCallback [, rejectCallback]])`
Appends callbacks to cloudeebus.Future of which one will be invoked with cloudeebus.Future's result.  
`acceptCallback` : callback fired when the cloudeebus method succeeds. Arguments depends on method.  
`rejectCallback` : callback fired when the cloudeebus method fails, takes error message string for argument.  

### `newFuture = cloudeebus.Future.catch([rejectCallback])`  
Identical to invoking cloudeebus.Future.then(undefined, rejectCallback). 

### `cloudeebus.Future.done([acceptCallback [, rejectCallback]])`  
 Appends callbacks to cloudeebus.Future of which one will be invoked with cloudeebus.Future's result.

### `cloudeebus.Future.accept(value)`
Returns a cloudeebus.Future that is accepted with result value. 

### `cloudeebus.Future.resolve(value)`
Returns a cloudeebus.Future that depends upon value. 

### `cloudeebus.Future.reject(value)`
Returns a cloudeebus.Future that is rejected with result value. 

### `cloudeebus.Future.any(values)`
Returns a cloudeebus.Future that is accepted or rejected when any of values is either accepted or rejected. 

### `cloudeebus.Future.every(values)`
Returns a cloudeebus.Future that is accepted or rejected when all values are accepted or any is rejected. 

### `cloudeebus.Future.some(values)`
Returns a cloudeebus.Future that is accepted or rejected when one of values is accepted or all are rejected. 
