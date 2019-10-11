1. Install the BCCMS


2. Go to your website folder /admin in your browser to log in to CMS.
There is currently no other modules than CMS installed by default.
For example http://localhost/myproject/admin/


3. Create new module folder in CMS /modules folder.
For example c://xampp/htdocs/myproject/modules/myproject/


4. Create a new template file in your module

For example c://xampp/htdocs/myproject/modules/myproject/templates/myfirst.tpl.php

Contents: "Hello World!"


5. Add your new panel to module visible panels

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


6. Add your new module. 

- In CMS open CMS -> Settings -> Modules

- Select "myproject" from dropdown and click "Add"

- Click "Save" in upper right corner of the page.


7. Add your new panel to the page. 

- Again in CMS open Pages -> Homepage -> Edit -> "Add page panel"

- Select your new panel in "Panel type" dropdown and click "Save"

- Click "Show" to enable the panel in front end (answer "Yes" that you are sure)


8. Now, when you open http://localhost/myproject/ , contents of your page template are there!
