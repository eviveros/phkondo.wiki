### No technical knowledge?

For those who have no technical knowledge, Contact [pHAlkaline](http://phalkaline.eu), i offer specialized services and all the necessary knowledge to put this software at your service.

### Requirements
  * HTTP Server. For example: Apache. mod_rewrite is preferred, but by no means required.
  * PHP 5.3 or higher.
  * PHP Ext mcrypt.
  * PHP Framework cakephp 2.6.*
  * MySQL 5.1 or higher.
  * All built-in drivers require PDO. You should make sure you have the correct PDO extensions installed.

If you are unsure whether your server meets these requirements, please check with your host or webmaster before proceeding with the installation.
 

### Use Composer

You must install pHKondo using [Composer](https://getcomposer.org/)

Download Composer or update: 
`composer self-update`

Run:

`php composer.phar create-project -s dev phalkaline/phkondo [phkondo_directory]`

If Composer is installed globally, run:

`composer create-project -s stable phalkaline/phkondo [phkondo_directory]`

Change permitions in [phkondo_directory]/app/tmp folder and subfolders including files , enable Read and Write.


### Set Database
Create a new MySQL database (`utf8_general_ci` collation), and run these two SQL dump files in given order:

`[phkondo_directory]/app/Config/Schema/phkondo.sql`

`[phkondo_directory]/app/Config/Schema/phkondodata.sql`

For database data translation edit `[phkondo_directory]/app/Config/Schema/phkondodata.sql` before install

Edit `[phkondo_directory]/app/Config/database.php.default`, change the details for your database connection at $default and save as `database.php`. 

### Secure
Edit `[phkondo_directory]/app/Config/core.php` file , search for Security.salt and change some random characters.

Do the same with Security.cipherSeed but use only numbers

[random generators](http://www.sethcardoza.com/tools/random-password-generator/)

save core.php

Edit `[phkondo_directory]/app/Config/bootstrap_phapp.php` file , search for Access.open and change value to true

save bootstrap_phapp.php

open your http://[YourAppURL]/users

add or edit each user and change username and passwords

Edit `[phkondo_directory]/app/Config/bootstrap_phapp.php` file , search for Access.open and change value to false

save bootstrap_phapp.php 




