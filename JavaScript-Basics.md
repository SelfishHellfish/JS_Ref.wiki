### Inline HTML and HTML Import
JavaScript is executed in the browser. It is found between `<script>` tags in an html file. Best practice is to place scripts at the end of the html `<body>`. This ensures that the entire webpage loads prior to script execution, preventing page loading 'hang-ups' and ensuring that any tags the script refers to exist on the webpage. The `<noscript>` tags may be optionally used to enclose a message that will be output when a user attempts to load a webpage with JS disabled.  
  
For organization purposes, it is best practice to outsource JS script files and import them into the html document. Do so by including the `src="file.js"` attribute in the `<script>` tag. The script tag always occurs in pairs. If the scr attribute is specified, any JS code between the `<script>` tags is ignored. Multiple JS script imports are common, each with its own `<script>` tag pair. Libraries should be imported before personal scripts. 

