[[/images/cloudeebus2.png]]

Welcome to the cloudeebus wiki!

## [Getting started](wiki/Getting-started)
Installing Cloudeebus, running the server, testing from a web page.

## Documentation
### [Architecture overview](wiki/Architecture)
A block diagram of the Cloudeebus components. 

### [Cloudeebus API](wiki/API)
Developing with Cloudeebus. How to develop a web app, or implement a web API on top of DBus services using Cloudeebus. Current version is [API level 6](wiki/Api-level-6).
* Cloudeebus versions [0.3.x](https://github.com/01org/cloudeebus/releases/tag/v0.3.2) - [API level 3](wiki/Api-level-3) use async callbacks.
* Cloudeebus versions [0.4.x](https://github.com/01org/cloudeebus/releases/tag/v0.4.0) - [API level 4](wiki/Api-level-4) implement [DOMRequest interface](http://www.w3.org/2012/sysapps/runtime/#domrequest-interface).
* Cloudeebus versions [0.5.x](https://github.com/01org/cloudeebus/releases/tag/v0.5.1) - [API level 5](wiki/Api-level-5) implement [DOMPromise interface](http://dom.spec.whatwg.org/#promises).
* Cloudeebus versions [0.6.x](https://github.com/01org/cloudeebus/releases/tag/v0.6.0) - [API level 6](wiki/Api-level-6) implement [DOMPromise interface](http://dom.spec.whatwg.org/#promises) and support exporting DBus services.

### [Managing security](wiki/Security)
Running the server with credentials and a services whitelist, accessing the Javascript API using a manifest.

## Live demos and applications
Below the live demos url are the commands for running the cloudeebus server from the following live demos and applications main folder, traces enabled. Change the host and port parameters in the url to run cloudeebus on another server.

### [cloudeebus](http://01org.github.com/cloudeebus/index.html) live demo.
From the cloudeebus root folder:

	cloudeebus.py -d -c ./doc/sample/CREDENTIALS -w ./doc/sample/WHITELIST

### [FOSDEM2013](https://fosdem.org/2013/schedule/event/cloudeebus/) live [slides](http://01org.github.com/cloudeebus/FOSDEM2013) on Cloudeebus.
The slides include a live demo. This one doesn't have creds and whitelist files so it can be run from any folder:

	cloudeebus.py -d -o -p 9001

### [cloud-neard](http://01org.github.com/cloud-neard/index.html?host=127.0.0.1&port=9000) NFC application. ([wiki](https://github.com/01org/cloud-neard/wiki))
From the cloud-neard root folder:

	cloudeebus.py -d -c ./js/lib/config/CREDENTIALS -w ./js/lib/config/WHITELIST

### cloud-dLeyna DLNA [test application](http://01org.github.com/cloud-dleyna/index.html?host=127.0.0.1&port=9000) and [mobile DMC](http://01org.github.com/cloud-dleyna/dmc/index.html?host=127.0.0.1&port=9000). ([wiki](https://github.com/01org/cloud-dleyna/wiki))
From the cloud-dleyna root folder:

	cloudeebus.py -d -c ./js/lib/config/CREDENTIALS -w ./js/lib/config/WHITELIST

### [telerender](https://github.com/01org/telerender) DLNA web browser extension.
No live demo for this one, this is an extension not a web page. Install the extension according to the README then run the server, from the telerender root folder:

	cloudeebus.py -d -c ./server/CREDENTIALS -w ./server/WHITELIST

### cloudeebus as DBus service
The following example runs 2 cloudeebus instances, one exposes a DBus service, the other calls it. This also works with one single instance of the server.
#### sample [server](http://01org.github.com/cloudeebus/server.html).
Uses cloudeebus to expose a DBus interface, and can be tested with the corresponding client. From the cloudeebus root folder:

	cloudeebus.py -d -c ./doc/agent/CREDENTIALS -s ./doc/agent/SAMPLELIST -p 9003

#### corresponding [client](http://01org.github.com/cloudeebus/client.html).
Calls sample server. From the cloudeebus root folder:

	cloudeebus.py -d -c ./doc/agent/CREDENTIALS -w ./doc/agent/SAMPLELIST -p 9002

## Packaged distributions

### Python installer on [PyPI](https://pypi.python.org/pypi/cloudeebus)

### node.js version with [npm](https://npmjs.org/package/cloudeebus) 

### yocto / OpenEmbedded [recipe](http://layers.openembedded.org/layerindex/recipe/20514/)