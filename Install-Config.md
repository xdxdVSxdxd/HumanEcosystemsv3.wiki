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

## Setting up your first user

When you navigate to Human Ecosystems, you will see that there is an authentication system in place (username and password). For this, right after the installation you'll be stuck in the Login screen.

Do this:

1. open the file __src/Controller/UsersController.php__ in a text editor
2. find the "beforeFilter" function
3. in its body, add the following line of code:

    $this->Auth->allow(['add']);

4. this temporarily enables you to access the "Add User" screen without authentication
5. browse to this screen with your browser (for example: __http://localhost/HEv3/users/add__)
6. enter your login and password and add your first user
7. after pressing the button and waiting for the result:
8. remove the line of code you just added in the UsersController file, inhibiting access once again
9. now you're set, and you can login with the user you just created and add additional ones through the interface

