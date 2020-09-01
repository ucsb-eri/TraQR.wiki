## This page will cover some of our thoughts concerning:
* ToDo Items (short term, implementable)
* Current Directions (middle term)
* Future plans (longer term)

### Shorter term goals - Todo 
* Add an expanded/advanced data entry point:
  * more complete idInfo and qrInfo data records to minimize site navigation when setting up new user codes
  * original form would still be used for all regen code implementations
* Consolidate auth
  * currently using 3 different auth configs in various locations of site:
    * Apache Basic Auth - to restrict access by group/password to certain locations and completely block other locations
    * TRAQR internal auth - relies on:
      * PHP Sessions
      * Local auth table in db

    * Original IP based auth
      * many original documents have not been updated to use the recently added TRAQR internal
* Improve install/config documents
  * Need to add in more info on 

### Middle term ideas
* Whether to rely on apache config or .htaccess files to control web access
  * Using Apache config prevents (or at least helps prevent/minimize):
    * directory scanning
    * misuse of .htaccess by untrained users
    * security implications
  * Using .htaccess allows the config to be self-contained within the github repo

### Longer Term strategies
* Incorporate SSO into authentication
  * incorporating that at the campus level could make TraQR more useful
  * currently centered around simple and flexible, switching to SSO could complicate setup and make it less flexible for other possible users 


