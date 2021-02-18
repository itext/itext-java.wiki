iText 7 Open Source Suite consists of iText 7 Core PDF Engine as well as the following add-ons: pdfHTML, pdfOCR, pdfSweep. It provides rich API for PDF manipulation, from very low-level creation and parsing operations to high-level OCR and format conversion features.

Examples for high-level APIs that build upon more low-level code is conversion from HTML and SVG formats into PDF.
While iText 7 is capable of dealing with a significant portion of HTML/CSS and SVG specification, there is always room for improvement and new features to support.

The high-level idea of this project is to make the capabilities of the Suite to convert HTML and SVG into PDF richer.
The proposals can either focus on a more narrowed feature, or could be a combination of features.
Some examples of features that could be included into a proposal (please note that some of them are smaller and some of them are bigger; the list is also not exhaustive and we would welcome items out of this list for consideration):
- Support for `<mask>` SVG tag
- Support for CSS `column-count` property
- Support for leaders in CSS (`leader` function in `content` property)
- Support generic font-family declarations in CSS (e.g. `serif`, `sans-serif`, `monospace`, `cursive`, `fantasy` etc), and improve font selection algorithm to handle those cases

The library has both Java and C# versions. The development is expected to be done in Java as we have an automated process to perform porting from Java to C#, which you will also have a chance to peek into.

Feel free to reach out to us at gsoc@itextpdf.com to discuss potential ideas, your submissions or ask any GSOC-related questions!
