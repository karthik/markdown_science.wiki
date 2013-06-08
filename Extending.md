* IPython notebook: no way to reference variables from code in the text (i.e. embed their actual values)
  * dexy does something like this
  * `knitr` (for `R`) does this
  * probably can't extend to get this to work in a generic setting, but could define a generic syntax?

* Templating
  * where is the information coming from?
  * where does the processing happen?
  * static (dexy, jinja) vs. dynamic (IPython notebook, knitr) use cases

* Issues regarding delimeters and parsing
  * What information can you put in a single file format?
  * What are good characters to use that don't interfere with markdown?
  * Tradeoff between flexibility/ease of use and ability to be precise
  * Don't want to get too complicated

* Composable tools/plugins
  * Python Markdown has extension guidelines

* Want online resources for collaborating about Markdown
  * documentation regarding different flavors of Markdown (where are they the same, how do they differ)
  * Ana: can set something like this up in dexy
