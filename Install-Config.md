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


## Important notes

You may encounter some problems during the installation. These are usually due to the following issues being present in your system or setup:

1. folder permissions and privileges
    - make sure that the folders are attributed to the webserver user group; for example on Apache on a Linux system this is usually the "www-data" user group and, in this case, you could do a "chgrp -R www-data HEv3" on your installation folder
    - make sure that the tmp folder is writable for the group, so that caching can be enabled and sessions can be correctly written to the disk; you can do this, for example, by issuing commands such as "chmod g+w tmp"
    - ensure that mod_rewrite is enabled on apache; on Debian, for example, this can be done via root with the "a2enmod rewrite" command
    - install Composer, the PHP dependency manager; on Debian you can do it by issuing the following command via the root user: "curl -sS https://getcomposer.org/installer | php -- --install-dir=/usr/local/bin --filename=composer"
    - make sure that the Codebird library (for Twitter) and the Rayim library (for Instagram) are installed, by moving to your "HEv3" folder using your system user (not root) and issuing the commands "composer require jublonet/codebird-php" and "composer require raiym/instagram-php-scraper"
    - install the intl library for php (apt-get install php5-intl)

These tricks should solve most of your problems in installing Human Ecosystems.

To set your file and folder permissions, change the current folder to the HEv3 folder and then execute the following commands:

    HTTPDUSER=`ps aux | grep -E '[a]pache|[h]ttpd|[_]www|[w]ww-data|[n]ginx' | grep -v root | head -1 | cut -d\  -f1`  
    setfacl -R -m u:${HTTPDUSER}:rwx tmp   
    setfacl -R -d -m u:${HTTPDUSER}:rwx tmp  
    setfacl -R -m u:${HTTPDUSER}:rwx logs
    setfacl -R -d -m u:${HTTPDUSER}:rwx logs

(You may have to install the _acl_ package with an apt-get install acl)

## .htaccess files

The .htaccess files in your __HEv3__ and __webroot__ folders should read:

__in HEV3/__

    <IfModule mod_rewrite.c>
        RewriteEngine on
        RewriteBase /[path to HEv3]/HEv3/
            RewriteRule    ^$    webroot/    [L]
            RewriteRule    (.*) webroot/$1    [L]
    </IfModule>

__in HEv3/webroot/__

    <IfModule mod_rewrite.c>
        RewriteEngine On
        RewriteBase /[path to HEv3]/HEv3/
            RewriteCond %{REQUEST_FILENAME} !-f
            RewriteRule ^ index.php [L]
    </IfModule>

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

## Starting the harvesting engine automatically

To have Human Ecosystems automatically collecting content from social networks, you have to make sure that the following web page gets called periodically:

`http://[YOUR DOMAIN/IP AND PATH UP TO WHERE THE FOLLOWING FOLDER IS]/HEv3/researches/process`

you can do this using __crontab__ if you're in a Unix/Linux system, or by using a web crontab tool, for example services like [EasyCron](https://www.easycron.com/)

For example, if you're on Linux, do this:

1. open a shell
2. type the command "crontab -e"
3. you will find yourself in edit mode for your machine/user crontab job list
4. append a line like the following one to the file, and save

`*/7 * * * * /usr/bin/wget  -O /dev/null -q http://[YOUR DOMAIN/IP AND PATH UP TO WHERE THE FOLLOWING FOLDER IS]/HEv3/researches/process >/dev/null 2>&1`

This would update your Human Ecosystems installation each 7 minutes. If you want a more frequent update, use a number other than 7 at the beginning of the line.

For more info about how to use crontab [look here](https://en.wikipedia.org/wiki/Cron)


## Using Harvesting from Facebook

To use harvesting functionalities from Facebook you have to have Python installed on your machine, because we use Python software to connect to Facebook's Open Graph using FB's APIs.

You can configure __FB Pages__ and __FB groups__ researches from the administration interface, by adding as a parameter a comma separated list of IDs for Facebook pages and groups, respectively. For Pages, the ID is on the URL when you open the page (it can be a page name with a string, or it is a number after the '-' if when you browse the page the URL shows a number after the page name). For Groups, to find the ID you have to view the source code of the web page for the group (use your browser to do so) and look for 'entity_id' in the webpage's source code: the number after te equal sign is the ID for the group.

To harvest data from these pages and groups, you must use the command line (or configure a crontab which calls a command line).

You must:

- change directory to the main HEv3 directory (where the __webroot__ folder is)
- execute 'bin/cake facebook pages' to harvest data from facebook pages (it will take one research at the time and process it, so execute it multiple times if you have multiple researches)
- execute 'bin/cake facebook groups' to harvest data from facebook groups (it will take one research at the time and process it, so execute it multiple times if you have multiple researches)

Remember: you must change to that directory, because the software needs correct relative paths to be in place, so if you create a shell script remember to have it change to that folder.

__Important Note__: The software completely downloads all of the page/group. For this reason, it could be a lengthy process (even minutes or hours for a page like CNN, with millions of comments). On top of that, since it downloads it all, frequent updates are not needed, in general: you can limit to one update a week/month, or even perform it only once from the command line. The software will not go in conflict, as if you downloaded a content which is already on the database it will not duplicate it, but maybe update the data if there is something to be updated, for example updated shares or likes).