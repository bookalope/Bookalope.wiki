Starting a new Bookflow is easy on this first page, and here’s how that works.

<img src="img/upload.jpg" width="50%" alt=""/>

Click the **Browse…** button to open a file browser, and select the book file that you’d like to upload to Bookalope. When you’ve selected the file, its file name will show in the text field to the right of the **Browse…** button.

Next, click the **Upload file and Continue** button. Your browser will now upload the selected file to the Bookalope server and you’ll see the _Processing…_ page. You can just linger on that page until Bookalope moves you to the [Review](review) step, or you can return to your list of Books or Bookflows and continue working on something else.

## Automatic content cleanup

When Bookalope processes your upload, it not only extracts and structures the content from your document, it also automatically cleans up heaps of different issues commonly found in manuscripts:

 - **Collapse spaces**: Any two or more spaces, tabs, or other [whitespace characters](https://en.wikipedia.org/wiki/Whitespace_character) are replaced with a simple space.
 - **Fix typewriter quotation marks**: From an aesthetic and typographical point of view, straight typewriter [quotation marks and apostrophes](https://en.wikipedia.org/wiki/Quotation_mark) (i.e. `"` and `'`) should be replaced with their curly equivalents (i.e. `“ ”` and `‘ ’`), unless these marks denote units of measurement.
 - **Clean up and fix hyphens**: The [hyphen](https://en.wikipedia.org/wiki/Hyphen) character is used in different contexts to denote different features: to break words across lines, to indicate an abrupt change of thought, to express a range, or to represent a mathematical minus. Typographically, however, these different features should be expressed using different variations of the hyphen: e.g. a breaking hyphen, an em-dash or en-dash, or an actual minus sign. Bookalope cleans up suspicious uses of the standard hyphen whenever possible, and replaces them with their proper typographical equivalents.
 - **Maintain existing page breaks**: If you’re importing your book from a paged file format (e.g. a Word document) then the extracted content contains the page breaks from that original document.

In general Bookalope errs on the conservative side, which means that ambiguous issues are not cleaned up automatically but marked up for review on the next page.

## Supported file formats

Bookalope has a file size limit of 256MB per file, which should be enough for most books. Please contact us if your original book files are larger than that!

The list of file formats that you can currently upload to Bookalope is quite long. The most common formats that we see are Microsoft Word ([DOC or DOCX](https://en.wikipedia.org/wiki/Microsoft_Word#File_formats)) and ebooks in [EPUB2 or EPUB3](https://en.wikipedia.org/wiki/EPUB) format; less common are OpenDocument ([ODT](https://en.wikipedia.org/wiki/OpenDocument#Specifications)), rich text format ([RTF](https://en.wikipedia.org/wiki/Rich_Text_Format)), or [Apple Pages](https://en.wikipedia.org/wiki/Pages_(word_processor)). For a complete list of supported input file formats, you can query the Bookalope server directly using the dedicated [cloud API endpoint](https://github.com/bookalope/Bookalope/blob/master/API.md#get-formats).

Please note that Bookalope _does not_ support uploading [Adobe PDF](https://en.wikipedia.org/wiki/PDF) or Adobe InDesign files [INDD or IDML](https://en.wikipedia.org/wiki/Adobe_InDesign). If you’d like to upload an InDesign document then please use our [Bookalope extension for InDesign](https://github.com/bookalope/InDesign-CEP) to push a document directly from InDesign to the Bookalope server. Please contact us if you need to import a currently unsupported file format!
