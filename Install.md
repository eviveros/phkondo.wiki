##Pre-requisites

To install pHKondo, a web server is required, Apache with “`mod_rewrite` or similar” and must have PHP 5.3 (or better) and MySQL 5.1 (or better) installed.

If you are unsure whether your server meets these requirements, please check with your host or webmaster before proceeding with the installation.

You will need one MySQL database with (`utf8_general_ci` collation) , a valid user, password and hostname handy during installation.

MySQL user must have FULL privileges on the database. If you are unsure whether you have these details or if the user has sufficient permissions, please consult your host or database admin before proceeding.


# Manual install
Upload the content to your server, Extract the archive.

Goto your pHKondo folder

run: 

`git submodule init`

`git submodule update`


or manualy install and configure the CakePHP 2.6 framework at lib/cakephp.

more info about at [CakePHP ](http://book.cakephp.org/2.0/en/index.html)

 


# Git install 
( pHKondo and submodule cakephp )

`git clone --recursive https://github.com/pHAlkaline/phkondo.git`

or

`git clone https://github.com/pHAlkaline/phkondo.git`

go to phkondo directory 

`git submodule init`

`git submodule update`


# Set Database
Create a new MySQL database (`utf8_general_ci` collation), and run these two SQL dump files in given order:

`app/Config/Schema/phkondo.sql`

`app/Config/Schema/phkondodata.sql`

For database data translation edit `app/Config/Schema/phkondodata.sql` before install

Edit `app/Config/database.php.install`, change the details for your database connection and save as `database.php`


# Other and important

Change permitions to app/tmp folder and subfolders including files so tht phkondo are enable to Read and Write.