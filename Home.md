[[/images/cloudeebus2.png]]

Welcome to the cloudeebus wiki!

## [Getting started](wiki/Getting-started)
Installing Cloudeebus, running the server, testing from a web page.

## Documentation
### [Architecture overview](wiki/Architecture)
A block diagram of the Cloudeebus components. 

### [Cloudeebus API](wiki/API)
Developing with Cloudeebus. How to develop a web app, or implement a web API on top of DBus services using Cloudeebus.

### [Managing security](wiki/Security)
Running the server with credentials and a services whitelist, accessing the Javascript API using a manifest.

## Live demos and applications
Commands for running the cloudeebus server from the following live demos and applications main folder, traces enabled:

### [cloudeebus](http://01org.github.com/cloudeebus) live demo.
	cloudeebus.py -d -c ./doc/sample/CREDENTIALS -w ./doc/sample/WHITELIST

### [FOSDEM2013](http://01org.github.com/cloudeebus/FOSDEM2013) slides on Cloudeebus.
The slides include a live demo. This one doesn't have creds and whitelist files so it can be run from any folder.

	cloudeebus.py -d -o -p 9001

### [cloud-neard](http://01org.github.com/cloud-neard) NFC application. ([wiki](https://github.com/01org/cloud-neard/wiki))
	cloudeebus.py -d -c ./js/lib/config/CREDENTIALS -w ./js/lib/config/WHITELIST

### [cloud-dLeyna](http://01org.github.com/cloud-dleyna) DLNA application. ([wiki](https://github.com/01org/cloud-dleyna/wiki))

	cloudeebus.py -d -c ./js/lib/config/CREDENTIALS -w ./js/lib/config/WHITELIST

### [telerender](https://github.com/01org/telerender) DLNA web browser extension.
No live demo for this one, this is an extension not a web page. Install the extension according to the README then run the server.

	cloudeebus.py -d -c ./server/CREDENTIALS -w ./server/WHITELIST


