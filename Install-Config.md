# Installation and Configuration

## Installation

Human Ecosystems is based on the [CakePhp](http://cakephp.org/) framework, using versions >3.0.
This requires that you have PHP version 5.5 or later.

To install:

1. copy the HEv3 folder to your webserver's HTML folder.
2. create a database on MySql and take note of the database's host, login and password
3. browse to the config/app*.php files (all the 'app' files) and edit them under the 'Datasources' tag to include the correct parameters for the database, noted in step 2
4. open up a client for your database (for example [PhpMyAdmin](https://www.phpmyadmin.net/)) and import the "Schema.sql" found in the "DatabaseSchemes" folder in HEv3
5. remove the DatabaseSchemes folder (you do not want people to access the scheme of your database from remote)
6. you're set: browse to your webserver to the HEv3 folder (depending how you configured the server and where you placed the folder) and you should be going
7. smile :)