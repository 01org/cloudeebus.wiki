## Javascript API

Following is a brief description of the cloudeebus Javascript Request interface and its method. This API is designed to be somewhat similar to the [DOMRequest interface](http://www.w3.org/2012/sysapps/runtime/#domrequest-interface).

### cloudeebus.Request

There is the implementation of the [DOMRequest interface](http://www.w3.org/2012/sysapps/runtime/#domrequest-interface) in cloudeebus and only used by [cloudeebus.ProxyObject.callMethod](https://github.com/fpaut/cloudeebus/wiki/Api#callmethodifname-method-args-successcb-errorcb). It is not directly used by the developer using cloudeebus js library because it is indirectly remapped by [cloudeebus.proxyObject](https://github.com/fpaut/cloudeebus/wiki/Api#cloudeebusproxyobject).

#### `cloudeebus.Request.then(successCB, errorCB)`
Set the success/error callbacks of the cloudeebus method using the DOMRequest interface.  
`successCB` : callback fired when the cloudeebus method succeeds. Arguments depends on method.   
`errorCB` : callback fired when the cloudeebus method fails, takes error message string for argument.  


## Example
The following example locks the screen. No manifest is passed, so the server must be executed in `--opendoor` mode:  

`cloudeebus.py --debug --opendoor` 


The Javascript code connects to cloudeebus without a manifest, gets an introspected proxy for the screen saver root object on the session bus, and locks the screen. The success/error callbacks are setted with the method 'then' from the DOMRequest interface.

	function connectSuccess() {
		var bus = cloudeebus.SessionBus();
		bus.getObject("org.gnome.ScreenSaver", "/", lock);
	}
	
	function lockSuccess() {
                cloudeebus.log('Device successfully locked');
	}
	
	function lockFail(error) {
                cloudeebus.log('Lock fails!');
	}
	
	function lock(proxy) {
		proxy.SetActive(true).then(lockSuccess, lockFail);
	}
	
	cloudeebus.connect("ws://localhost:9000", null, connectSuccess);



