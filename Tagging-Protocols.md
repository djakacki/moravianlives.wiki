~~~ 14 August 2018 ~~~
Moravian Lives TEI header
* Includes names of lead investigators, all collaborators, research assistants, advisers including years of activity and institutions.
* In `<sourceDesc>` section the repository, name and life dates of the memoir subject, and facsimile image URLs are included.

Text wrapper
* `<text type>` default is "memoir"
* `<body xml:lang>` is "en", "de", "sv", etc.
* First level `<div>` is "memoir; second level is page
* Each page is wrapped in a `<div>` tag.
* Each paragraph is wrapped in a `<p>` tag.
* When there are two pages shown in a facsimile, the left and right pages are separated by a `<pb />` (page break) tag.
* Catchwords are indicated by <note type="catchword"> (it is not currently structured so that a paragraph can continue from page to page ... working on this.
* Each page starts with a <head> section that includes the Page number and the Repository ID for that page, so that:
`<head>Page # <seg ana="[Repo#]" />`
`</head>`