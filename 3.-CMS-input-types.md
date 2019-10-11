# Universal properties

## "type"*
Type of the input. Listed below.

## "name"*
Name of the input. Input appears on the panel template as a variable with this name. Must be all lowercase and can contain only alphanumerics and underscores (numbers can't be the first letter of the name).

Good: "text", "heading", "image", "testing_text", "a123"

Bad: "testing text", "Text", "123"

## "label"*
Text to display next to the input in the CMS.

## "help"
Help text to display in CMS.

[ and ] for bold, { and } for italic and | for linebreaks.


# CMS input types and their specific properties:

## text
"default" - default value

"search" - search weight 0-3

"mandatory" - "1", when field must have non-empty value

## textarea
"default" - default value

"lines"* - textarea height in cms line-heights

"width" - value "wide" creates double column wide input

"html" - changes input to html editor, contains string of capital letters which features in wysiwyg editor are available:

H - header

L - list

A - link

B - bold

I - italic

Q - quote

P - converts linebreaks to p-tags, default they are converted to br-tags

M - media - image upload button

"search" - search weight 0-3

"mandatory" - "1", when field must have non-empty value

"styles" - if M html option is selected, it is possible to add img styling css options:

`"styles":[
    {
        "name": "Left",
        "style": {
            "float": "left"
        }
    },
    {
        "name": "Right",
        "style": {
            "float": "right"
        }
    }
]`

## date
"default" - default value, value "today" is today's date

"mandatory" - "1", when field must have non-empty value

returns string "YYYY-MM-DD"

## image
"category" - image library category for image, suggested ones are: "content", "icon", "diagram", "logo"

"mandatory" - "1", when field must have non-empty value

"meta" - "image", this image will be added to page meta (aka SEO, og, social) images

"size" - "small", creates smaller input without static image preview

## select
"values"* - list of values

"default" - selected value, must be present in values

"mandatory" - "1", when field must have non-empty value

"add_empty" - "1", when empty string value to be added as first item

## multi
"values"* - list of values

## link
"targets" - comma separated list of what kind of targets are available:

none - user can leave link empty

manual - user can enter link manually

page - user can select from defined pages

lists - user can select from all lists with "link_target" enabled and items in them

[list_name] - for example "article" - allows select from article pages

defaults to "none,manual,page,lists"

## file
"accept" - comma separated list of extensions what can uploaded, eg ".mp4"

"mandatory" - "1", when field must have non-empty value

## cms_page_panels
"panels"* - comma separated list of panels accepted, these panels must be defined in config.json too

## fk

"list" - list from where to take (eg "mymodule/mylist")

"mandatory" - "1", when field must have non-empty value

"add_empty" - "1", when empty string value to be added as first item

Alternate to "list", deprecated:

"target"* - has to be "block", "name"* - has to be "[target_panel]_id", "label_field" - what field name to show in select, default is heading

## repeater
"fields"* - array of input definitions

## repeater_select
"target"* - repeater name targeted

"field"* - field of which value to use (type of text or textarea)

"add_empty" - "1", when empty string value to be added as first item

"mandatory" - "1", when field must have non-empty value

## subtitle
Doesn't need "name" property

## groups
Can only be used as repeater child input. Creates tabs, which can show/hide other inputs inside the same block.

Has similar properties to select.

Other fields in the repeater can have "groups" property with array of values, when to show the field.

# Default value can be defined as:
"date:Y/m/d" - for automatic date