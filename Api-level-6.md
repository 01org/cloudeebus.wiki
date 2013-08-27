*** 
# Javascript objects and interfaces

Following is a brief description of the cloudeebus Javascript objects and their methods. This API is designed to be somewhat similar to the higher level [dbus-python APIs](http://dbus.freedesktop.org/doc/dbus-python/api/). All asynchronous methods return a [DOMPromise object](http://dom.spec.whatwg.org/#promises).

* [`cloudeebus`](Api-level-6#cloudeebus-object) Object
* [`cloudeebus.BusConnection`](Api-level-6#cloudeebusbusconnection-interface) Interface
* [`cloudeebus.ProxyObject`](Api-level-6#cloudeebusproxyobject-interface) Interface
* [`cloudeebus.Service`](Api-level-6#cloudeebusservice-interface) Interface
* [`cloudeebus.Agent`](Api-level-6#cloudeebusagent-interface) Interface
* [`cloudeebus.Promise`](Api-level-6#cloudeebuspromise-interface) Interface
* [`cloudeebus.PromiseResolver`](Api-level-6#cloudeebuspromiseresolver-interface) Interface

***
## `cloudeebus` Object

There is one global instance of the `cloudeebus` object created when `cloudeebus.js` is loaded.
 It manages the initial connection to the server, and holds the Session and System bus connection.


### Attributes
`version` : current version of the Javascript library  
`minVersion` : minimum supported version of the Python server


### Methods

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


***
## `cloudeebus.BusConnection` Interface

A `BusConnection` object holds a connection to the Session bus or the System bus, for instance:  

	var bus = cloudeebus.SessionBus();


### Methods

#### `getObject(busName, objectPath, introspectCB, errorCB)`
Returns a `cloudeebus.ProxyObject` object that can call DBus methods and be registered for DBus signals. 

`busName` : DBus service, for instance `org.gnome.ScreenSaver`  
`objectPath` : Object for which to get the proxy, for instance `/`  
`introspectCB` : Optional callback. If passed, the object is introspected, i.e. populated with its methods and attributes and passed to the callback as argument.  
`errorCB` : Optional callback fired on introspection error, takes error message string for argument. 



#### `addService(serviceName)`
Creates a DBus Named Service. Returns a `cloudeebus.Promise` object.

`serviceName` : requested DBus Named Service.  


***
## `cloudeebus.ProxyObject` Interface

A `ProxyObject` is a proxy to a remote DBus objects, with its methods and attributes, for instance:

	var obj = bus.getObject("org.gnome.ScreenSaver", "/");


### Attributes
`busName` : DBus service for this object.  
`objectPath` : DBus path for this object.  
`interfaceProxies` : Dictionary of `cloudeebus.ProxyObject` objects indexed by interfaces.  

If the object is [introspected](http://dbus.freedesktop.org/doc/dbus-specification.html#standard-interfaces-introspectable),  i.e. if a `introspectCB` callback was passed to `bus.getObject`, then it also has the [DBus Properties](http://dbus.freedesktop.org/doc/dbus-specification.html#standard-interfaces-properties) of the remote object as attributes.

### Methods

#### `callMethod(ifName, method, args, signature)`  
Calls a DBus method on the proxy object. Returns a `cloudeebus.Promise` object. The Promise's `fulfillCallback` arguments are the method results.

`ifName` : Interface name, for instance `org.gnome.ScreenSaver`  
`method` : Name of the method to call, for instance `SetActive`  
`args` : Argument list for the method, for instance `[true]`  
`signature` : Optional [DBus signature](http://dbus.freedesktop.org/doc/dbus-specification.html#type-system) for the method, for instance `"b"`  

If the object is introspected then the method can be called directly by its name, for instance in the example above:  
`obj.SetActive(true)`  
 instead of:  
`obj.callMethod("org.gnome.ScreenSaver", "SetActive", [true], "b")`

#### `getInterface(ifName)`
Use on introspected objects. Returns a version of this `cloudeebus.ProxyObject` with only attributes and methods of interface which name is passed as parameter. This is useful if the object implements interfaces with conflicting method or attribute names.

`ifName` : Interface name, for instance `org.gnome.ScreenSaver`  
Interface objects are stored in the `interfaceProxies` dictionary. Iterate on the dictionary to get interfaces name.

#### `connectToSignal(ifName, signal, handlerCB, errorCB)`
Connects the proxy object to a DBus signal. Returns nothing.  

`ifName` : Interface name, for instance `org.gnome.ScreenSaver`  
`signal` : Name of the signal to register for, for instance `ActiveChanged`  
`handlerCB` : Signal handler callback, fired when the signal is emitted. Takes the dbus signal data for arguments.  
`errorCB` : Optional callback fired on error, takes error message string for argument.  

#### `disconnectSignal(ifName, signal)`
Disconnects the proxy object from a DBus signal. Returns nothing.  

`ifName` : Interface name, for instance `org.gnome.ScreenSaver`  
`signal` : Name of the signal to register for, for instance `ActiveChanged`  


***
## `cloudeebus.Service` Interface
The object holding the DBus service.

### Methods

#### `remove()`
Unregisters the DBus Named Service corresponding to the current `cloudeebus.Service` object. Returns a `cloudeebus.Promise` object.

#### `addAgent(agent)`
Creates an agent attached to the current `cloudeebus.Service` object. Returns a `cloudeebus.Promise` object.

`agent` : the [agent](https://github.com/01org/cloudeebus/wiki/Api-level-6#cloudeebusagent-interface) to add on the service.  


#### `removeAgent(agent)`
Removes an agent from the current `cloudeebus.Service` object. Returns a `cloudeebus.Promise` object.

`agent` : the [agent](https://github.com/01org/cloudeebus/wiki/Api-level-6#cloudeebusagent-interface) to remove from the service.  


***
## `cloudeebus.Agent` Interface
The object holding a cloudeebus agent.

### Constructor

#### `cloudeebus.Agent(objPath, jsHandler, xml)`  
The `cloudeebus.Agent` constructor.  

`objPath` : the agent's path on its DBus [service](https://github.com/01org/cloudeebus/wiki/Api-level-6#cloudeebusservice-interface).  
`jsHandler` : Javascript object implementing the interfaces/methods for this agent. Methods to emit signals are automatically added to this handler object by the [cloudeebus.Service.addAgent](https://github.com/01org/cloudeebus/wiki/Api-level-6#addagentagent) function, named as the corresponding signal.    
`xml` : description of the interfaces/methods and signals this agent implements, in DBus introspection XML format.  


***
## `cloudeebus.Promise` Interface
This is an implementation of the [DOMPromise interface](http://dom.spec.whatwg.org/#promises) returned by [cloudeebus.ProxyObject.callMethod](Api-level-6#callmethodifname-method-args-signature). The `then` method can be used to set callbacks right on an asynchronous call result, for instance:

	obj.SetActive(true).then(successCB, errorCB);

is equivalent to:

	var promise = obj.SetActive(true);
	promise.then(successCB, errorCB);


### Attributes
`state` : "pending", "fulfilled" or "rejected"  
`result` : method result if fulfilled, error message if rejected  


### Constructor

#### `cloudeebus.Promise(function(resolver){})`
The `cloudeebus.Promise` constructor takes a callback as parameter, the argument of which is a [cloudeebus.PromiseResolver](Api-level-6#cloudeebuspromiseresolver-interface).


### Methods

#### `then(fulfillCallback, rejectCallback)`
Appends callbacks to the current `cloudeebus.Promise` object. Returns a new `cloudeebus.Promise` object in the context of which the callbacks will be executed.  

`fulfillCallback` : optional callback fired when the cloudeebus method succeeds. Arguments depends on method.  
`rejectCallback` : optional callback fired when the cloudeebus method fails, takes error message string for argument.  

#### `catch(rejectCallback)`  
Identical to invoking `promise.then(undefined, rejectCallback)`.   

`rejectCallback` : optional callback fired when the cloudeebus method fails, takes error message string for argument.  

#### `done(fulfillCallback, rejectCallback)`  
Appends callbacks to the current `cloudeebus.Promise` object. Returns nothing.  

`fulfillCallback` : optional callback fired when the cloudeebus method succeeds. Arguments depends on method.  
`rejectCallback` : optional callback fired when the cloudeebus method fails, takes error message string for argument.  


### Static Methods

#### `cloudeebus.Promise.fulfill(value)`
Returns a new `cloudeebus.Promise` object that is fulfilled with result value. 

`value` : any value.  

#### `cloudeebus.Promise.resolve(value)`
Returns a new `cloudeebus.Promise` object that is fulfilled or rejected depending upon value. 

`value` : any value.  

#### `cloudeebus.Promise.reject(value)`
Returns a new `cloudeebus.Promise` object that is rejected with result value. 

`value` : any value.  

#### `cloudeebus.Promise.any(values)`
Returns a new `cloudeebus.Promise` object that is fulfilled or rejected when any value is either fulfilled or rejected. 

`values` : variable number of arguments containing any value.  

#### `cloudeebus.Promise.every(values)`
Returns a new `cloudeebus.Promise` object that is fulfilled or rejected when all values are fulfilled or any is rejected. 

`values` : variable number of arguments containing any value.  

#### `cloudeebus.Promise.some(values)`
Returns a new `cloudeebus.Promise` object that is fulfilled or rejected when any value is fulfilled or all are rejected. 

`values` : variable number of arguments containing any value.  


***
## `cloudeebus.PromiseResolver` Interface



### Attributes
`resolved` : flag. Set when one of the `fulfill`, `resolve`, or `reject` methods is completed.

### Methods

#### `fulfill(value)`
Associated `cloudeebus.Promise` object is fulfilled with result value. 

`value` : any value.  

#### `resolve(value)`
Associated `cloudeebus.Promise` object is fulfilled or rejected depending upon value. 

`value` : any value.  

#### `reject(value)`
Associated `cloudeebus.Promise` object is rejected with result value. 

`value` : any value.  


***
# Examples

## Simple method call
The following example locks the screen. No manifest is passed, so the server must be executed in `--opendoor` mode, for instance:  

	cloudeebus.py --debug --opendoor --port=9001


The Javascript code connects to cloudeebus without a manifest, gets an introspected proxy for the screen saver root object on the session bus, and locks the screen. The success/error callbacks are setted with the method 'then' from the DOMPromise interface.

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
	
	cloudeebus.connect("ws://localhost:9001", null, connectSuccess);



## DBus Named Service creation
The following example creates a sample DBus service and the Javascript object linked with. 

a 'credentials' file and a list of allowed service to be create is passed, so the server must be executed with -c for credientials and -s for list of service to be create :  

	cloudeebus.py -c ./CREDENTIALS -s ./SAMPLELIST -p 9003

the file CREDENTIALS must have the following format:  
	{  
		"cloudeebus": "secret"  
	}  


the file SAMPLELIST represent the list of allowed service that will be created and must have the following format:  
	[  
		"org.cloudeebus.Sample"  
	]  


The Javascript code connects to cloudeebus without a manifest, create a DBus service and add one agent (one interface/three methods/one signal) with one Javascript object linked.  

	var manifest = {
		name: "cloudeebus",
		key: "secret",
		services: [
			"org.cloudeebus.Sample"
		]
	};


	var sampleXml= '<!DOCTYPE node PUBLIC "-//freedesktop//DTD D-BUS Object Introspection 1.0//EN"\n"http://www.freedesktop.org/standards/dbus/1.0/introspect.dtd">\n<node><interface name="org.cloudeebus.Sample"><method name="Add"><arg type="i" name="arg1"/><arg type="i" name="arg2"/><arg type="i" name="result" direction="out"/></method><method name="Div"><arg type="d" name="arg1"/><arg type="d" name="arg2"/><arg type="d" name="result" direction="out"/></method><method name="Variant"><arg type="a{sv}" name="arg1"/><arg type="a{sv}" name="result" direction="out"/></method><signal name="ResultChanged"><arg type="v" name="result"/></signal></interface></node>';

	cloudeebus.log = function(msg) {
	  document.getElementById("log").innerHTML += msg + "\n";
	}

	function logCB(result) {
	  cloudeebus.log(JSON.stringify(result));
	}

	function errorCB(error) {
	  cloudeebus.log(cloudeebus.getError(error));
	}

	sampleObjectHandler = {
	  Add: function(a,b) {
	    cloudeebus.log("Add " + a + " + " + b);
	    this.ResultChanged(a+b);
	    return a+b;
	  }, 
	  Variant: function(a) {
	    cloudeebus.log("Get and return :" + JSON.stringify(a));
	    return a;
	  }, 
	  Div: function(a,b) {
	    cloudeebus.log("Div " + a + " / " + b);
		this.ResultChanged(a/b);
	    return a/b;
	  }
	};

	function addAgent(service) {
	  window.gService = service;
	  var agent = new cloudeebus.Agent("/org/cloudeebus/Sample", sampleObjectHandler, sampleXml);
	  cloudeebus.log("Adding agent " + agent.objectPath + " on " + service.name + ", mapped on Javascript object: 'sampleObjectHandler");
	  service.addAgent(agent).then(logCB, errorCB);
	  window.gAgent = agent;
	}

	function connectSuccess() {
	  cloudeebus.SessionBus().addService("org.cloudeebus.Sample").then(addAgent, errorCB);
	}

	if (!window.gService)
	  cloudeebus.connect("ws://localhost:9003", manifest, connectSuccess, errorCB);

	var xmlTemplate = "<!DOCTYPE node PUBLIC "-//freedesktop//DTD D-BUS Object Introspection 1.0//EN"\n"http://www.freedesktop.org/standards/dbus/1.0/introspect.dtd">\n
	<node>
	  <interface name="org.cloudeebus.Sample">
	    <method name="Add">
	      <arg type="i" name="arg1"/>
	      <arg type="i" name="arg2"/>
	      <arg type="i" name="result" direction="out"/>
	    </method>
	    <signal name="ResultChanged">
	      <arg type="v" name="result"/>
	    </signal>
	  </interface>
	</node>"

        // In this first Javascript sample object, no interface are named, also the methods are searched
        // in the 'root' path of the object. Two methods Add on two interfaces can not be distinguished
        // and can not be created

	JsObjectHandler_sample1 = {
	  Add: function(a,b) {
	    var result = a + b;

	    // Emit a signal with method auto-created and 'result' as argument
	    this.ResultChanged(result);
	    // Return the 'result' to the dbus method
	    return result;
	  }, 
	};

        // In this second Javascript sample object, interface are named, also the methods are searched
        // in the correct interface under 'interfaceProxies' member. Also, two methods Add on two
        // interfaces can be distinguished and can be created

	JsObjectHandler_sample2 = {
  	  interfaceProxies : {
    	    "org.cloudeebus.Sample" : {
      	      Add: function(a,b) {
        	var result = a + b;

	        // Emit a signal with method auto-created and 'result' as argument
	        this.ResultChanged(result);
	        // Return the 'result' to the dbus method
	        return result;
	      } 
	    }
	  }
	};

	function errorCB(error_string) {
	        // Log error
	        cloudeebus.log(error_string);
	};

	function addAgents(service) {
		var agentName = "/org/cloudeebus/Sample"; // = DBUS object name
		cloudeebus.SessionBus().service.addAgent(agentName, xmlTemplate, JsObjectHandler_sample1, logCB, errorCB);
  
		// adding another agent using parameter 'service'
		agentName = agentName +"2";
		service.addAgent(agentName, xmlTemplate, JsObjectHandler_sample2, logCB, errorCB);

		// Now, all refer to Dbus methods will be processed in Javascript object handler
	};

	function connectSuccess() {
		var bus = cloudeebus.SessionBus();
		bus.addService("org.cloudeebus.Sample").then(addAgents, errorCB);
	}
	
	cloudeebus.connect("ws://localhost:9001", null, connectSuccess);




