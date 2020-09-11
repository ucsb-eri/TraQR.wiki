## Introduction
This is a really rough start on some documentation.

## Authentication/Authorization
As of this writing (2020-09-10) there are multiple authentications and authorizations being used.  This is a result of the rapid evolution of this system and needs some straightening out.
* HTTP Basic Authentication 
  * Controls access via the web server config itself
    * Requires an htpasswd and group file to be configured
  * Used to control access to certain directories within TraQR document root
    * Requires group admin for certain directories (Admin/Utils/(?))
    * Just plain blocks access to other directories (directories that the web server really doesn't need to access)
* IP
  * Check users IP address against the $GLOBALS['authorizedIPs'] var in config.php
    * If auth checks out and role is adequate, access is granted.
  * This relies on the global authorized() routine wrapping the appropriate chunks of code.
  * The original auth was via the $GLOBALS array that just has an array of authorized IPs.  
    * This has been reworked to provide access by Roles (see below), so is still viable and comes in handy for dev when working on the auth system itself.
* TRAQR
  * Checks users credentials against the auth table in the sqlite3 db.
    * If auth checks out and role is adequate, access is granted.
  * This relies on the global authorized() routine wrapping the appropriate chunks of code.
  * TraQR's own simple authentication/authorization system that relies on PHP sessions to store authentication credentials
  * User accounts stored in sqlite3 db
    * user
    * crypted hash (blowfish)
    * role

### Order of auth
* HTTP Basic Auth - controls access via the server
* IP - 
* TRAQR - 

## User Management
Most users of TraQR will not need accounts in TraQR.  Only those that have some administrative role will need accounts.


### Creating new administrative users