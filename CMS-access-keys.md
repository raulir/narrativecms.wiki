Limiting CMS access can be useful for giving limited rights to content managers. For example people who write articles, could only have access to special "article" list pages.

CMS admin users and their access rights can be managed through "CMS" -> "Users".

There should be always a superuser defined in config file.

In module config.json define object "access"
`````````
"access":[
    {
        "access":"mymodule_*",
        "name":"Mymodule ALL"
    },
    {
        "access":"mymodule_featurea",
        "name":"Mymodule Feature A"
    },
    {
        "access":"mymodule_featureb",
        "name":"Mymodule Feature B"
    }
]
`````````
In each item:

"access" is the access key (right or rights group) administrator can add to give to user. Asterisk (*) means any ending.

"name" is the label for user management screen


In module config.json is possible to limit CMS menu items.
`````````
"cms_menu":[
    {
        "id":"mymodule",
        "name":"My Module Feature A",
        "access":"mymodule_featurea",
        "url":"mymodule/featurea/"
    },
    {
        "id":"mymodule",
        "name":"My Module Feature B",
        "access":"mymodule_featureb",
        "url":"mymodule/featureb/"
    }
]
`````````
Now it is possible to give different users different access rights to these menu items.

It is possible to check existing access keys in controllers too.