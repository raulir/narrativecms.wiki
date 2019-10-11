1. Install BCCMS and follow the Quickstart to set up your module and first panel template

2. For variables create a folder "definitions" under your module folder.

3. Create definition file for the panel. This has to be json file with the same name as panel.
Eg c://xampp/htdocs/myproject/modules/myproject/definitions/myfirst.json

4. Let's add a text variable to the template, so you can say "Hello!" to the other things.
For this the file should contain:

`{`
	`"version":"2",`
	`"item":[ `
`		{`
			`"type":"text",`
			`"name":"thing",`
			`"label":"Thing",`
			`"default":"World" `
`		}`
	`]`
`}`

