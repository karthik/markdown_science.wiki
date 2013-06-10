# Math

## Formulas in Markdown

- a syntax for formulas is out of scope of the markdown syntax
- there are good tools available for adding math capabilities on top of markdown
  - server side: e.g. Pandoc and LaTeX
  - client side: MathJax, jqMath
- still, challenges remain in composing these tools effectively, especially in the web browser
- specifically: recognizing formulas in markdown markup is non-trivial. simple rules like "formulas are everything between $...$" break in practice.
- next steps: develop standard libraries for recognizing formulas inside markdown markup, to make it easier to compose markdown processors with other tools

## Further Topics 

- Theorem / Proof blocks would be nice.
    - in notebooks like IPython, these would have to extend across multiple cells
- Be able to label equations.
    - Be able to specify anchors.
- Markdown should be able to recognize variables defined in a preamble.
    - both LaTeX and MathJax have features that support this to some extent
