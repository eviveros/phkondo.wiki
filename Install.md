### No technical knowledge?

For those who have no technical knowledge, Contact [pHAlkaline](http://phalkaline.eu), services and all the necessary knowledge to put this software at your service.

### Requirements
  * HTTP Server. For example: Apache. mod_rewrite is preferred, but by no means required.
  * PHP 5.3 or higher.
  * PHP Ext mcrypt.
  * PHP Framework cakephp 2.7.*
  * MySQL 5.1 or higher.
  * All built-in drivers require PDO. You should make sure you have the correct PDO extensions installed.

If you are unsure whether your server meets these requirements, please check with your host or webmaster before proceeding with the installation.

## Downloaded .zip from GitHub or from pHKondo site 

download https://github.com/cakephp/cakephp/archive/2.7.2.zip and save it at `[phkondo_directory]/vendor/cakephp/` in directory with the same name 'cakephp' not 'cakephp-2.7.2'

it may be necessary to create `vendor/cakephp` directory

`[phkondo_directory]/vendor/cakephp/cakephp` ( it must have 2 cakephp .. dont worry ) not `[phkondo_directory]/vendor/cakephp/cakephp-2.7.2`

Goto -> Set Database


## With Composer

You can install pHKondo using [Composer](https://getcomposer.org/)

Download Composer or update: 
`composer self-update`

Run:

`php composer.phar create-project -s stable phalkaline/phkondo [phkondo_directory]`

If Composer is installed globally, run:

`composer create-project -s stable phalkaline/phkondo [phkondo_directory]`

Goto -> Set Database

## With Git and Composer 

Run:

`git clone https://github.com/pHAlkaline/phkondo.git`

`cd [phkondo directory] `

`composer update`

Goto -> Set Database

## With Git

Run:

`git clone https://github.com/pHAlkaline/phkondo.git`

`cd [phkondo directory] `

`git clone -b 2.7.2 http://github.com/cakephp/cakephp.git vendor/cakephp/cakephp`

Goto -> Set Database 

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


