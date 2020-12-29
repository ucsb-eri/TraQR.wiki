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
  * This was the original auth setup in TraQR
  * Check users IP address against the $GLOBALS['authorizedIPs'] var in config.php
    * If auth checks out and role is adequate, access is granted.
  * This relies on the global authorized() routine wrapping the appropriate chunks of code.
  * The original auth has been reworked to provide access by Roles (see below):
    * Is still viable
    * Comes in handy for dev when working on the auth system itself.
* TRAQR
  * Checks users credentials against the auth table in the sqlite3 db.
    * If auth checks out and role is adequate, access is granted.
  * This relies on the global authorized() routine wrapping the appropriate chunks of code.
  * TraQR's own simple authentication/authorization system that relies on PHP sessions to store authentication credentials
  * User accounts stored in sqlite3 db
    * user
    * crypted hash (blowfish)
    * role

## User Management
Most users of TraQR will not need accounts in TraQR.  Only those that have some administrative role will need accounts.


### Creating new administrative users

## Admin: QR Code Generator:

### Generate Codes
To generate codes, you must have been assigned an admin role, with your IP address on file with ERI, and a login/password to get onto the admin page.

From the TraQR home page (https://traqr.eri.ucsb.edu/Index.php) go the drop-down and choose “Initial Identity”
In the “Identifier” field, enter the user’s email address 
(Order of preference: UCSB netID email address -> Other email address -> or Full name if you don’t have the email address)
In the “Building Name #1” field, enter the user’s building (ex. Ellison). Leave off building name modifiers (ex. Building, Hall, etc.)
In the “Room #1” field, enter the room number the users will primarily be occupying
Repeat steps 2 - 4 for any other building the user needs to use.
Click the Generate QR button.  This will generate the QR code(s) for that user


Print this page, by going to File -> Print, or by right-clicking and choosing print.

Advanced:
If you wish to send the user the html link(s) as well, right-click on the link that displays the user’s Identifier (ex. Above -> JoeGaucho Ellison 1234), and Choose “Copy link Address” from the menu.
Paste that link into the body of an email for that user by right-clicking in the body of an email, and choosing paste.

### Regenerate Codes
To regenerate codes of users already entered into the system:
* To generate all the codes for a particular user (multi room/building), go to the Admin tab and select “ID Table”, scroll down to the user you are looking for, and click on the “Regen QR” button
* To generate the code for only a specific room, go to the Admin tab and select “QR Table”, scroll down to the user/room combination you are looking for, and click on the “Regen QR” button




## Building Manager/Admin: Data Review:

To view the data, from the TraQR home page, click on (or hover over) the Admin tab, and then select one of the 3 report options:

* Report All: This shows all entries over the entire time the data is being kept, without separating by user or day.
* Report Daily: This breaks down the data by day in chronological order
* Report Daily (Ident): This further breaks down the data by day but keeps individual user’s entries together.

