I applied the below configs to oxauth and oxtrust only. I tested the following and no problem was presented:

- Start the applications
- Retrieve the openid-configuration URL
- Retrieve static content (eg. `http://.../oxauth/ext/resources/some_resource.png`)
- Login to oxTrust, create a client, edit scopes, logout
- Obtain oauth tokens via curl (with created client) + instrospecting them
- Change oxauth log level via LDAP and verify proper log statements appeared
- Enable and disable cust scrips via LDAP and verify proper log statements appeared

Installation made using `gluu_install.py --jetty-version 10.0.6`

## Java apps XML descriptors

Examples given for `oxauth`. Other apps should do the same:

### `webapps/oxauth.xml`

Change DTD declaration to:

`<!DOCTYPE Configure PUBLIC "-//Jetty//Configure//EN" "https://www.eclipse.org/jetty/configure_10_0.dtd">`

### `webapps/oxauth_web_resources.xml`

- Update DTD as above

### `oxauth.war#WEB-INF/jetty-env.xml`

- Update DTD as above

- Change `<Ref id="webAppCtx" />` with `<Ref refid="webAppCtx" />`

### `oxauth.war#WEB-INF/jetty-web.xml`

Use:

```
<?xml version="1.0" encoding="UTF-8"?>
<!DOCTYPE Configure PUBLIC "-//Jetty//Configure//EN" "https://www.eclipse.org/jetty/configure_10_0.dtd">
<Configure class="org.eclipse.jetty.webapp.WebAppContext">

	<Get name="systemClassMatcher">
		<Call name="exclude">
			<Arg>javax.mail.</Arg>
		</Call>
	</Get>

	<Get name="serverClassMatcher">
		<Call name="add">
			<Arg>javax.mail.</Arg>
		</Call>
	</Get>

	<Get name="serverClassMatcher">
		<Call name="exclude">
			<Arg>org.eclipse.jetty.util.Decorator</Arg>
		</Call>
	</Get> 	

	<Get name="serverClassMatcher">
		<Call name="exclude">
			<Arg>org.eclipse.jetty.util.DecoratedObjectFactory</Arg>
		</Call>
	</Get> 

	<Get name="serverClassMatcher">
		<Call name="exclude">
			<Arg>org.eclipse.jetty.server.handler.ContextHandler.</Arg>
		</Call>
	</Get>
 	
	<Get name="serverClassMatcher">
		<Call name="exclude">
			<Arg>org.eclipse.jetty.server.handler.ContextHandler</Arg>
		</Call>
	</Get>
	
	<Get name="serverClassMatcher">
		<Call name="exclude">
			<Arg>org.eclipse.jetty.servlet.ServletContextHandler</Arg>
		</Call>
	</Get>
</Configure>
```

## Jetty params

Apparently there is no single `start.ini` file anymore. There are per-module `ini` files inside `$JETTY_BASE/start.d` directory

I just added `jetty.httpConfig.sendServerVersion=false` at the bottom of `http.ini`. Response headers show the Apache (not Jetty) version.


