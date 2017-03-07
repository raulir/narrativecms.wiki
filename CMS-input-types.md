All cms input types have following properties:

"type" - mandatory
Type of the input. Text, textarea, image etc.

"name" - mandatory
Name of the input. Input appears on the panel template as a variable with this name. Must be all lowercase and can contain only alphanumerics and underscores (numbers can't be the first letter of the name).

"label" - mandatory
Text to display next to the input in the CMS.

"help"
Help text to display in CMS. [ and ] for bold, { and } for italic and | for linebreaks.


Input types and their specific properties:

text
"default" - default value

textarea
"default" - default value
"lines" - mandatory - textarea height in cms line-heights
"width" - value "wide" creates double column wide input
"html" - changes input to html editor, contains string of capital letters which features in wysiwyg editor are available:
H - header
L - list
A - link
B - bold
P - converts linebreaks to p-tags, default they are converted to br-tags

image
"category" - image library category for image, suggested ones are: "content", "icon", "diagram", "logo"

select
"values" - list of values
"default" - selected value, must be present in values

link


file

panels

fk

repeater

repeater_select

