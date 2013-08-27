## Network access restrictions

The Cloudeebus server may accept connections from a restricted list of ip addresses and subnetwork masks. The following netmask line restricts access to the local host, the 192.168.2.0 and 10.12.16.0 networks.

	127.0.0.1,192.168.2.0/24,10.12.16.0/255.255.255.0


## User access control

The Cloudeebus server can restrict DBus services access to the bus names listed in a whitelist. In addition, it will only accept connections from users listed in the credentials files, with the right password.

### Server side configuration

#### Credentials file example

	{
		"cloudeebus": "secret",
		"user1": "hello",
		"user2": "hi"
	}

#### Whitelist / Servicelist file example

	[
		"org.gnome.Nautilus",
		"org.gnome.ScreenSaver"
	]


### Client side manifest

	var manifest = {
		name: "cloudeebus",
		version: "v0.0 / development",
		key: "secret",
		permissions: [
			"org.gnome.ScreenSaver"
		]
	};


