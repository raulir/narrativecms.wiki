### Needs:

1. PHP >= 7.1
2. MySQL compatible database (MariaDB)
3. Apache compatible webserver or IIS

### Using install script:

1. Have a LAMP web server installed
For example XAMPP - https://www.apachefriends.org/

2. Clone, copy or download whole project to your website subfolder or root folder.

Under Windows and XAMPP go to c://xampp/htdocs and create a new folder there (eg myproject).

Then extract the zip file from GitHub into there, so that CMS index.php file with others is directly in this folder.
For example c://xampp/htdocs/myproject/index.php

2. Point your web browser to the localhost and follow the wizard
For example http://localhost/myproject/

3. Got to your website folder /admin in your browser to log in to CMS.
There is currently no other modules installed by default.
For example http://localhost/myproject/admin/

4. Create new module folder in CMS /modules folder.
For example c://xampp/htdocs/myproject/modules/myproject/

- Create a new template file in your module

For example c://xampp/htdocs/myproject/modules/myproject/templates/myfirst.tpl.php

Contents: "Hello World!"

- Add your new panel to module visible panels

Create file c://xampp/htdocs/myproject/modules/myproject/config.json

Contents:

    {
      "panels":[
        {
           "id":"myfirst",
           "name":"My first panel"
        }
      ]
    }

- In CMS open CMS -> Settings -> Modules

Select "myproject" from dropdown and click "Add"

Click "Save" in upper right corner of the page.

- Again in CMS open Pages -> Homepage -> Edit -> "Add page panel"

- Select your new panel in "Panel type" dropdown and click "Save"

- Click "Show" to enable the panel in front end (answer "Yes" that you are sure)

- Now, when you open http://localhost/myproject/ , contents of your page template are there!


### Setup considerations:

Configuration files are in "config" directory:

Config file name has to be "hostname.json" (or "hostname.php" for more flexible settings). If your project is visible in http://www.mysite.com/, rename config file to "www.mysite.com.json"

Base url has to be "folder" in your url, including "/" in the end (if your url is http://localhost/myproject/ or http://www.mysite.com/myproject/, this has to be "/myproject/")

Base path has to be your website location in server filesystem (eg "/var/www/html/www.mysite.com/")

Check .htaccess file and remove redirection to www start when needed.

CMS login is at your website location + "admin/" (eg http://www.mysite.com/admin/)