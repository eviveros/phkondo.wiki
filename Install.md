### No technical knowledge?

For those who have no technical knowledge, Contact [pHAlkaline](http://phalkaline.eu), i offer specialized services and all the necessary knowledge to put this software at your service.

### Requirements
  * HTTP Server. For example: Apache. mod_rewrite is preferred, but by no means required.
  * PHP 5.3 or higher.
  * MySQL 5.1 or higher.
  * All built-in drivers require PDO. You should make sure you have the correct PDO extensions installed.

If you are unsure whether your server meets these requirements, please check with your host or webmaster before proceeding with the installation.

You will also need one MySQL database with (`utf8_general_ci` collation) and the valid user, password and hostname handy during installation.
 

### Use Composer

You must install pHKondo using [Composer](https://getcomposer.org/)

Download Composer or update: 
`composer self-update`

Run:

`php composer.phar create-project -s dev phalkaline/phkondo [phkondo_directory]`

If Composer is installed globally, run:

`composer create-project -s dev phalkaline/phkondo [phkondo_directory]`

Change permitions in [phkondo_directory]/app/tmp folder and subfolders including files , enable Read and Write.


### Set Database
Create a new MySQL database (`utf8_general_ci` collation), and run these two SQL dump files in given order:

`[phkondo_directory]/app/Config/Schema/phkondo.sql`

`[phkondo_directory]/app/Config/Schema/phkondodata.sql`

For database data translation edit `[phkondo_directory]/app/Config/Schema/phkondodata.sql` before install

Edit `[phkondo_directory]/app/Config/database.php.default`, change the details for your database connection and save as `database.php`.

Config your database database connection settings at $default. 