## Javascript API

Following is a brief description of the cloudeebus Javascript objects and their methods for creating a DBus server. This API is designed to be somewhat similar to the Service-side D-Bus higher level [dbus-python APIs](http://dbus.freedesktop.org/doc/dbus-python/api/toc-dbus.decorators-module.html). All asynchronous methods take optional success and error callbacks.

### cloudeebus

There is one global instance of the `cloudeebus` object created when `cloudeebus.js` is loaded.
 It manages the initial connection to the DBus, and holds the Session and System bus connection.

#### `cloudeebus.connect(uri, manifest, successCB, errorCB)`
Connection to the cloudeebus.py server. Returns nothing.  

`uri` : websocket uri, for instance `ws://localhost:9000`  
`manifest` : A json manifest. See the ["managing security"](Security) section for an example. When server runs in `--opendoor` mode, pass `null`.  
`successCB` : callback fired when connection succeeds, takes no argument.  
`errorCB` : callback fired when connection fails, takes error message string for argument.  

#### `cloudeebus.SessionBus()`
Returns a `cloudeebus.BusConnection` object holding a connection to the Session bus.

#### `cloudeebus.SystemBus()`
Returns a `cloudeebus.BusConnection` object holding a connection to the System bus.

#### `cloudeebus.log(message)`
Does nothing. Replace by your custom method to display internal error messages, for instance: 

	cloudeebus.log = function(msg) {
		alert(msg);
	}


### cloudeebus.BusConnection

#### `cloudeebus.BusConnection.addService(serviceName)`
Attempt to create your own Named Services across DBus. Return a [ DOMFuture ](http://dom.spec.whatwg.org/#futures) and could be used to set optional success and error callbacks using the method [then](http://dom.spec.whatwg.org/#dom-future-then)(successCB, errorCB).  
`serviceName` : your own Named DBus Service requested.

#### `cloudeebus.BusConnection.addService(serviceName).[then](http://dom.spec.whatwg.org/#dom-future-then)(successCB, errorCB)`
`successCB` : callback fired when service creation succeeds, takes the [cloudeebus.service](https://github.com/fpaut/cloudeebus/wiki/Api-Agent#cloudeebusservice) object created for argument on which agents could be added. This same reference can be accessed with member 'service' of cloudeebus.BusConnection (<=> cloudeebus.BusConnection.service).  
`errorCB` : callback fired when service creation fails, takes error message string for argument.  

#### `cloudeebus.BusConnection.removeService(serviceName, successCB, errorCB)`
Remove the service `serviceName` from DBus bus.  
`successCB` : callback fired when removing service succeeds, takes no argument.  
`errorCB` : callback fired when removing service creation fails, takes error message string for argument.  


### cloudeebus.Service
The 'class' object holding the DBus service.

#### `cloudeebus.Service.addAgent(objectPath, xmlTemplate, objectJS, successCB, errorCB)`
Attempt to create an agent attached to the cloudeebus.Service object.

`successCB` : callback fired when agent creation succeeds, takes the objectPath of the agent created for argument.  
`errorCB` : callback fired when agent creation fails, takes error message string for argument.  


####################################################################################################
####################################################################################################

## Example
The following example locks the screen. No manifest is passed, so the server must be executed in `--opendoor` mode:  

`cloudeebus.py --debug --opendoor` 


The Javascript code connects to cloudeebus without a manifest, gets an introspected proxy for the screen saver root object on the session bus, and locks the screen.

	function connectSuccess() {
		var bus = cloudeebus.SessionBus();
		bus.getObject("org.gnome.ScreenSaver", "/", lock);
	}
	
	function lock(proxy) {
		proxy.SetActive(true);
	}
	
	cloudeebus.connect("ws://localhost:9000", null, connectSuccess);



