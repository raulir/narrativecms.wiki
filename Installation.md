### Needs:

1. PHP >= 7.1
2. MySQL compatible database (MariaDB)
3. Apache compatible webserver or IIS

### Using install script:

1. Copy or download install.php (in _install/install.php) to your website root folder.
2. Follow the wizard
3. Got to your website folder /admin in your browser to log in to CMS.

### Setup considerations:

Configuration files are in "config" directory:

Config file name has to be "hostname.json" (or "hostname.php" for more flexible settings). If your project is visible in http://www.mysite.com/, rename config file to "www.mysite.com.json"

Base url has to be "folder" in your url, including "/" in the end (if your url is http://localhost/myproject/ or http://www.mysite.com/myproject/, this has to be "/myproject/")

Base path has to be your website location in server filesystem (eg "/var/www/html/www.mysite.com/")

Check .htaccess file and remove redirection to www start when needed.

CMS login is at your website location + "admin/" (eg http://www.mysite.com/admin/)