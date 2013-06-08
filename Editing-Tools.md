## What WYSIWYG tools exist for markdown today? 
* Editorially is a new product mainly for collaborative writing. Hides the markdown a little bit. You can enter it or use a toolbar.
* Markdown Mail for iOS
* Multimarkdown
* WYM Editor
* MOU
* Epic Editor (JavaScript oriented)
* Markdown Pad (Windows)
* 35+ Markdown apps for the mac: http://stefgonzaga.com/2012/11/markdown-mac/

## What does a markdown editor need for science publishing?
* Citations
* Figure metadata
* Tables are messy
* Math is not such an issue if you wrap LaTex or MathJax
* Pandoc (command line tool to convert markdown to HTML, XML, PDF, etc.) could be hooked in for outputs and rendering 
* It may need a local instance to solve the psychological security of writing locally vs. writing in the cloud
  * In this case the idea of packaging the paper's files comes into play (figures, etc.) using something like knitr