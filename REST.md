## REST URLs
Below are the REST URLs that are served by bilog. All objects returned by the URLs are in JSON format. These routes may be accessed using any front end app or tools that simulate http methods like Postman. The recommended front end app to be used is of course, IT Log. The codes of bilog are tailored specifically to serve IT Log so the maximum efficiency and functionality could be achieved by using those two apps in tandem.

### User Routes
* [login](#login)
* users
* admin

### Rule Routes
* rules

### System Routes
* systems

### Event Routes
* events
* event
* reserve
* report

### Configuration Routes
* config

## Details
### Login
**HTTP Method(s):** _POST_  
**Accepts:** _User object (single)_  
**Return on success:** _User object with the same username as the input, blank password and updated admin status_  
**Return on failure:** _User object with blank username, blank password and false admin status_  
**Details:**  
This route is designed to be used for authentication. By default, it uses the username and password from the received User object and tries to bind to an LDAP server. If the bind is successful, a User object with the same username as the input is returned. This object contains the updated admin status of the user. The password field is blanked for protection.