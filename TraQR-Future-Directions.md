## This page will cover some of our thoughts concerning:
* ToDo Items (short term, implementable)
* Current Directions (middle term)
* Future plans (longer term)

### Shorter term goals - Todo 
* Add an expanded/advanced data entry point:
  * more complete idInfo and qrInfo data records to minimize site navigation when setting up new user codes
  * original form would still be used for all regen code implementations
* Consolidate auth (need to phase out the original IP based auth, or leverage it differently)
  * currently using 3 different auth configs in various locations of site
    * Apache Basic Auth - 
      * restrict web access to certain locations by group/password
      * completely block web access (but not php) to certain locations (./var/dbs, ./var/bks)
    * TRAQR internal auth - leverages
      * PHP Sessions
      * Login page (verifies against auth db table)
      * Local auth table in db
    * Original IP based auth
      * many original documents have not been updated to use the recently added TRAQR internal auth
* Improve install/config documents
  * Need to add in more info on 

### Middle term ideas
* Whether to rely on apache config or .htaccess files to control web access
  * Using Apache config prevents (or at least helps prevent/minimize):
    * directory scanning
    * misuse of .htaccess by untrained users
    * security implications
  * Using .htaccess allows the config to be self-contained within the github repo
* switch from md5 hash to crypt auth support

### Longer Term strategies
* Incorporate SSO into auth side
  * incorporating that at the campus level could make TraQR more useful
  * currently centered around simple and flexible, switching to SSO could complicate setup and make it less flexible for other possible users 
* Incorporate MFA (Duo?) into auth side


