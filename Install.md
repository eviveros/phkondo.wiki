##Pre-requisites

To install pHKondo, a web server is required, Apache with “`mod_rewrite` or similar” and must have PHP 5.3 (or better) and MySQL 5.1 (or better) installed.

If you are unsure whether your server meets these requirements, please check with your host or webmaster before proceeding with the installation.

You will need one MySQL database with (`utf8_general_ci` collation) , a valid user, password and hostname handy during installation.
 


# Set Database
Create a new MySQL database (`utf8_general_ci` collation), and run these two SQL dump files in given order:

`app/Config/Schema/phkondo.sql`

`app/Config/Schema/phkondodata.sql`

For database data translation edit `app/Config/Schema/phkondodata.sql` before install

Edit `app/Config/database.php.install`, change the details for your database connection and save as `database.php`

# Use Composer

You must install pHKondo using [Composer](https://getcomposer.org/)

Download Composer or update: 
`composer self-update`

Run:
`php composer.phar create-project -s dev phalkaline/phkondo [phkondo_directory]`

If Composer is installed globally, run:

`composer create-project -s dev phalkaline/phkondo [phkondo_directory]`

Change permitions in [phkondo_directory]/app/tmp folder and subfolders including files , enable Read and Write.

Copy file [phkondo_directory]/app/Config/database.php.default to [phkondo_directory]/app/Config/database.php.

Edit [phkondo_directory]/app/Config/database.php and config your database settings at $default. 