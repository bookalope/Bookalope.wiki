# Content

 [Introduction](#introduction)  
&emsp;[Content and presentation](#content-and-presentation)  
&emsp;[Page overview](#page-overview)  
[Import options](#import-options)  
[Your document](#your-document)  
&emsp;[Document Views](#document-views)  
&emsp;[Bulk-selecting elements](#bulk-selecting-elements)  
&emsp;[Dragging elements](#dragging-elements)  
&emsp;[Labeling elements](#labeling-elements)  
&emsp;&emsp;[Paragraphs](#paragraphs)  
&emsp;&emsp;[Paragraph inline elements](#paragraph-inline-elements)  
&emsp;&emsp;[Page breaks](#page-breaks)  
&emsp;&emsp;[Images](#images)  
&emsp;&emsp;[Tables](#tables)  
&emsp;[Failed import](#failed-import)  
[Done](#done)

# Introduction

The Structure page is the most complex one of all the Bookflow pages, and this is where the heavy lifting happens — both for Bookalope and for the user. Once you’ve worked your way through this page, the rest becomes a breeze. But fret not! While there are many options available doesn’t mean that there is much work for you to do. First, though, let’s talk about the purpose of this particular page.

### Content and presentation

In our workshop at the [2020 Digital Publishing Summit](https://www.edrlab.org/events/digital-publishing-summit-2020/) we dove deep into the importance of separating content from its presentation; you can watch the full video [here](https://www.youtube.com/watch?v=iriRUaaLmRA). Working efficiently with Bookalope means to work with the content of your book _separate_ from how that content will then be presented using various export file formats. For example, generating an accessible, reflowable, and responsive ebook requires different presentation rules of your book’s content than generating a print-ready book for a fixed page size and font settings.

Traditionally, it’s the book designer’s job to take a book and design a print representation of the book’s content given the specifications of a publishing house. She’ll express the structure of the content using different fonts and sizes, design headings and main text and spacing and how text flows across pages and around images. We’re very used to looking at the designed content of a book.

When you upload your book to Bookalope, then chances are that the structure of your book is already styled in some way. Maybe it’s not perfect, maybe it’s inconsistent, maybe it’s just a sketchwork that helped you focus on writing the content. It doesn’t really matter. What matters is that Bookalope takes your file and it’ll attempt to extract the structure of your book based on the styling present in the file. In a sense, Bookalope will attempt to undo the design process. And the result of Bookalope’s structure classification is what you see on this page.

It’s now our job to review the extracted structure and to make adjustments if necessary.

### Page overview

The Structure page can appear to be a large and long page, depending on the size of your document. That’s because it renders your _entire_ book from start to finish on this one page!

<img src="img/structure.jpg" width="50%" alt=""/>

As you can see, there are two sections on this page: [Additional import options](#import-options) and [Your document](#your-document). So, read on to discover how these two sections help you get your document into perfect shape!

# Import options

The import options instruct Bookalope to perform additional content clean-up alongside the structuring, although the clean-up itself takes a rather conservative approach. Conservative here means that Bookalope will modify your content only if it’s _absolutely_ certain that it’s safe to do so; if a an automatic change is ambiguous then Bookalope will mark up the issue for review on the [Content](content) page.

<img src="img/structure-import-options.jpg" width="75%" alt=""/>

Currently, Bookalope supports three different import options to automatically clean up your book:

 - **Collapse spaces**: Any two or more spaces, tabs, or other [whitespace characters](https://en.wikipedia.org/wiki/Whitespace_character) are replaced with a simple space.
 - **Fix typewriter quotation marks**: From an aesthetical and typographical point of view, straight typewriter [quotation marks and apostrophes](https://en.wikipedia.org/wiki/Quotation_mark) (i.e. `"` and `'`) should be replaced with their curly equivalents (i.e. `“ ”` and `‘ ’`), unless, of course these marks denote units of measurement.
 - **Clean up and fix hyphens**: The [hyphen](https://en.wikipedia.org/wiki/Hyphen) character is used in different contexts to denote different features: to break words across lines, to indicate an abrupt change of thought, to express a range, a mathematical minus. Typographically, however, these different features should be expressed using different variations of the hyphen, e.g. a breaking hyphen, an em-dash or en-dash, an actual minus sign. Using this option tells Bookalope to do its best to clean up suspicious uses of the standard hyphen, and to replace it with a proper typographical equivalent.

Tick (or not) the checkboxes if you want Bookalope to clean up your book during import (or not).

# Your document

The _Your document_ section is occupies most of the Structure page, and is the most important one of the entire Bookflow. It renders your document and shows you in great detail the structure that Bookalope has determined, and it allows you to tweak and enrich the extracted structure easily.

But first, let’s talk about a few very useful keyboard shortcuts that will make working through your document much easier.

### Document views

A _Document view_ allows you to filter out content that’s not immediately relevant for what you’re working on. For example, to review all images you can either scroll through your entire document and try to find the images, or you can switch into the **Image view** and filter out everything else.

<img src="img/structure-views.gif" width="50%" alt=""/>

The Structue page offers five different views, each of which can be entered using a dedicated key:

- **Normal View**: no filter is applied in this view and all elements in your document are visible. Use the `A` key to enter this view.
- **Images View**: this view shows all images of your document, including their captions (if they’ve been labeled accordingly). Use the `I` key to enter this view.
- **Selected Elements View**: [bulk-selecting elements](#bulk-selecting-elements) can be very useful when working with paragraphs of the same type that are scattered across your document. This view filters everything but the currently selected elements. Use the `S` key to enter this view.
- **Empty Paragraphs View**: by default, Bookalope ignores empty paragraphs which may not be intended. So, this view shows you all empty paragraphs (if any) and filters the rest. Use the `E` key to enter this view.
- **Headings View**: the larger structure of a document is important for generating the TOC and for accessibility. Therefore this view shows only heading elements and filters out everything else. Use the `H` key to enter this view.

Note that pressing the same key twice toggles the same view on and off, i.e. it switches between a view and the entire document (the Normal View).

### Bulk-selecting elements

Every paragraph and page break in your document has a checkbox next to it, which you can check and uncheck. The purpose of the checkbox is to create a selection of multiple elements based on different properties. Any change to a selected element then cascades to all elements in that selection.

<img src="img/structure-checkbox.jpg" width="75%" alt=""/>

There are three ways of creating a selection:

- **Manual selection**: By default, selecting one element will deselect the current selection. Hold the `Command` key (`Windows` key) to _add_ more elements to the current selection.
- **Selecting based on styling**: Every paragraph in your document has a set of style properties (e.g. font and size, weight, color, margins, etc.) which serve as the basis for structural classification. Holding down the `Alt` key when clicking a single pargraph and Bookalope will select all paragraph with the exact same style properties. As with the manual selection, by also holding down the `Command` key you’ll _add_ to the current selection rather than replacing it.
- **Range of consecutive elements**: If you’ve selected a paragraph, and then hold down `Shift` to select a second one, Bookalope also selects all paragraphs in between those two, effectively selecting a range. Here too, hold down the `Command` key to _add_ to the current selection rather than replacing it.

### Dragging elements

Between the label of an element and the rendered document is a gray “drag handle”.

<img src="img/structure-drag-handle.jpg" width="75%" alt=""/>

You’ve probably noticed a similar handle on the [Books and Bookshelves](books-and-bookshelves) page. If you click on it, you can drag the entire element up or down, thus rearranging your paragraphs, page breaks, images, and tables in whichever way necessary. Note, though, that you can drag an element at most five elements up or down which, in practice, has been enough.

### Labeling Elements

When you upload your document, Bookalope’s custom-designed [AI](https://en.wikipedia.org/wiki/Artificial_intelligence) extracts its content and detailed information about the styling of the content. Bookalope then attempts to classify the content based on its styling; for example it attempts to determine which paragraphs are headings of what level, what page breaks are useful, what text portions might be emphasized text, and so forth.

**Note**: one thing you should know as you work your way through your document: Bookalope will save all your changes automatically, so you can close your browser at any time and pick up you work later!

Bookalope shows the result of that classification as a label left to every element in your document. You can adjust the label if necessary, and you can add more detailed information to it.

<img src="img/structure-labels.jpg" alt="" width="75%" />

You can see a structured rendering of your original document, in our example here we have the heading **A Blog Collection**, followed by an empty paragraph, followed by a page break. To the left of each paragraph you have its current label: the correct label **Chapter Title** for the paragraph, the **Ignore** label for the empty paragraph because we won’t need that anymore, and the **New chapter** label for the page break. We’ll detail these labels later.

Right next to every label is a checkbox for bulk-selecting elements. We talked about that [above](#bulk-selecting-elements).

And right next to the checkbox for bulk-selection is a button which opens up a dropdown menu for more options. That button may be ghosted and isn’t clickable if no further options are available for a particular label.

#### Paragraphs

Bookalope’s AI makes a great effort to assign correct labels to the paragraphs of your document. These labels express headings (and therefore create the larger structure of your document) or other text elements like abstracts, quotes, poems, and so forth. Click on the label select box, and you’ll see a complete list of supported paragraph labels:

<img src="img/structure-par-labels.jpg" alt="" width="25%" />

You’ll notice that the labels are grouped:

- **Headings**: the Headings labels are reserved for those paragraphs that are a heading for a new section of your book, from _Part_ through _Chapter_, down to a _Sub-subsection_. The _Subtitle_ label allows you to label a paragraphs below a heading as subtitle of that heading. Please note that _Part_ and _Chapter_ headings open a new page! Note also that multiple consecutive heading paragraphs are merged into one single heading, and their paragraph breaks are transformed into line breaks.
- **List Items**: sometimes a paragraph is the item of a bulleted or numbered list, and these are the labels to for such list items. The _TOC Item_ label is somewhat special, and we’re talking in more detail about Table of Contents [here](how-to/#toc).
- **Paragraphs**: the majority of paragraphs in your document are simple, narrative paragraphs with the _Paragraph_ label. But some stand apart from the normal narrative structurally and visually, and using any of the following labels you can instruct Bookalope to style them according to their label and also to generate appropriate accessibility markup if necessary. So let’s take a look at those other paragraph labels:
  - _Paragraph_: this is just a normal paragraph anywhere in your text.
  - _First Paragraph_: use this label if you want to treat a random paragraph as if it followed first after a heading. Normal paragraphs following a heading are the same as the _First Paragraph_, but occasionally you’d like to treat a random paragraph as a first one.
  - _Dedication_: a paragraph that’s a dedication, often used on a dedication page in a book. If you mark your chapter as _Dedication_ then you won’t need to use this paragraph.
  - _Letter_: sometimes narrative contains a letter or note, and you can use this label for that.
  - _Quote_: a quotation from another source.
  - _Poem_: a verse or line of a poem.
  - _Quote Author_ and _Poem Author_: use this label if your paragraph follows a _Quote_ or _Poem_ and if it contains the author or reference for it.
  - _Verbatim_: if your narrative contains code or other text that needs to stand out using a [fixed font](https://en.wikipedia.org/wiki/Monospaced_font), then this label can come in handy.
  - _Abstract_: a summary or abstract that should follow a heading. You can use this when you work with academic publications which often times contain an abstract at the beginning of chapters.
  - _Exercise_: an experimental label for future use. It’s intended for paragraphs that contain an exercise or a set of instructions to the reader, and in the future perhaps may also contain [interactive GUI elements](https://en.wikipedia.org/wiki/Graphical_user_interface).
  - _Address_: a paragraph that contains a real-world address.
  - _Caption_: use this label in conjunction with an [image](#images) or [table](#tables) to mark up the caption of an image or table.
- **Insets**: on occasion it is useful to set apart a paragraph from the main text, and that’s what an _Inset_ does. You can choose a paragraph alignment within the inset as well.
- **Other**: a _Separator_ paragraph is a narrative break and we need to make that explicit. Some such breaks are expressed using an empty paragraph, or a [dinkus](https://en.wikipedia.org/wiki/Asterism_(typography)#Dinkus) glyph like an asterism `⁂` or three asterisks `* * *`. If you want to ignore and remove a paragraph from you document, simply use the _Ignore_ label ; note that Bookalope will set all empty paragraphs to _Ignore_ by default!

As a general rule, Bookalope is strict about placing labels, and it will ignore labels that it deems irrelevant in a given context. For example, the _Subtitle_ label makes only sense if it follows a heading, or the _Caption_ label makes only sense for paragraphs that precede or follow an image or table.

Often times we want—and for accessibility’s sake we should—to add more detailed information for a paragraph. To do so, click the button to the right of the checkbox to open a dropdown box specific for a paragraph label.

<img src="img/structure-chapter-dropdown.jpg" alt="" width="75%" />

With the paragraph labeled a _Chapter Title_, we can now further specify the kind of the chapter that this title opens, e.g. a _Halftitle_ or _Copyright_ chapter, an _Epilogue_ and so forth. Additionally, you can check the **Remove from Table of Contents** option if you don’t want to list that heading in your book’s TOC; or you can check the **Hide chapter title** option if don’t want the heading shown in the chapter at all.

Notice the text at the bottom of the dropdown! Bookalope shows you a summary of the paragraph properties that it has extracted. It can sometimes be useful to know these properties, and to compare them with other paragraphs.

_Section_, _Subsection_, and _Sub-subsections_ have a similar dropdown:

<img src="img/structure-section-dropdown.jpg" alt="" width="75%" />

Here too you can remove the heading from the book’s TOC or hide it in the book. In addition, check the **Insert chapter break before** option if you’d like to open a new chapter right before this header; if you do, you can select the chapter kind in the same way you did for _Chapter_ headings.

If your paragraph is a list item, whether for a bullet list or a numbered list, then you can modify the list item’s indentation level:

<img src="img/structure-list-dropdown.jpg" alt="" width="75%" />

That’s particulalry useful if you’re working with plain paragraphs whose text content mimics a list item. Bookalope is good about recognizing such paragraphs and labeling them correctly. More importantly, once you’ve confirmed that the paragraph is indeed a list item Bookalope automatically removes the bullet or number, thus creating a properly structured list.

Even simpler is the dropdown for a normal _Paragraph_:

<img src="img/structure-par-dropdown.jpg" alt="" width="75%" />

Similar to the different section headings you can check the **Insert chapter break before** option in order to open a new chapter right before this paragraph.

#### Paragraph inline elements

So far we’ve talked about managing the paragraph itself, but we haven’t talked about its content. You probably have noticed already that some paragraph text is blue, some text has a light-blue background color, or text is printed in italic or bold font.

<img src="img/structure-par-inline.jpg" alt="" width="75%" />

If you move your mouse pointer over the paragraph content, Bookalope will show you details for text portion whose style deviates from the paragraph’s style. These styling deviations may have structural significance, or they may be relics from editing or unintended remnants from pasting text from another source.

Notice the bold letter “i” next to every text portion with a style deviations. It’s short for “information” and if you hover your mouse over it then Bookalope will show more information about that particular text portion.

Like with paragraphs, we can review how Bookalope has interpreted these style changes and we can make adjustments if necessary. For example, if a text portion uses italicized text and the paragraph’s styling does not then Bookalope will label that text portion as _Emphasized text_. Other labels are _Normal text_ or _Strong text_, as well as _Small-caps text_.

Similar to style changes, Bookalope shows line breaks as red [pilcrows](https://en.wikipedia.org/wiki/Pilcrow) which you can either _Keep_, _Ignore_, or turn into a _New paragraph_ break:

<img src="img/structure-par-inline-br.jpg" alt="" width="75%" />

If a paragraph contains multiple inline elements, then you can also bulk-change these inline elements all at once! If you press the `Alt` key while making a selection for a single style change (or line break) then that change will cascade to _all_ style changes (or line breaks) in the same paragraph. **Important**: due to how browsers implement their select elements, please press the `Alt` key _before_ you click the select and release it _after_ you’ve made your selection.

Internal and external links are shown as blue text, whereas notes are shown with a blue outline and a light-blue background.

#### Page breaks

If Bookalope detects a page break in your original document, then it preserves that break and displays it here. Remember that a _Chapter Title_ always opens a new page, so a page break before a _Chapter Title_ is redundant and automatically classified to be ignored (and thus, removed).

However, sometimes it’s necessary to keep a page break in which case Bookalope will translate that page break into a new _Chapter Title_:

<img src="img/structure-break-dropdown.jpg" alt="" width="75%" />

Select the **Chapter kind** to tell Bookalope more about the kind of chapter that the new _Chapter Title_ will open here. Optionally you can enter a title for the new chapter as well as manage whether that title ought to be listed in the TOC or whether it should be hidden. These options are the same as for the paragraph headings [above](#paragraphs).

#### Images

With respect to ebook accessibility, images need a little extra attention and you can manage all the required details with Bookalope. And so, you can assign different labels to an image just like you’ve labeled paragraphs and page breaks.

<img src="img/structure-image-labels.jpg" alt="" width="25%" />

Let’s take a closer look at these different labels:

- **Image**: this label is for normal images that show as images in your book, with or without caption.
- **Decorator**: by marking an image as _Decorator_ you tell Bookalope to treat this image as a visual embellishment that has no further meaning in the context of your book. Thus, Bookalope won’t require an alternative text for that image anymore.
- **Separator**: similar to a _Separator_ paragraph, some images are used to illustrate a narrative break. A [fleuron](https://en.wikipedia.org/wiki/Fleuron_(typography)) or other ornaments are commonly used, and this option allows you to mark the image as such a separator.
- **Replace with text**: allows you to remove an image completely and replace it with just text. This is particularly useful if an image is used as a chapter heading, or in similar cases.
- **Ignore**: ignores and removes the image entirely.

Just like with paragraphs and page breaks, images too have a dropdown box that you can use to add information and to tweak the image itself.

<img src="img/structure-image-dropdown.jpg" alt="" width="75%" />

You can adjust an image’s horizontal **Alignment** and its **Scale** (i.e. “small”, “medium”, or “large” image) easily with the two selects buttons. You can also enter a caption text here and, most importantly for exporting an accessible book, you can enter an alternative text for the image. That alternative text should be a meaningful description of that image; reading apps will present that alternative text to readers who cannot see the image itself.

Note that Bookalope will alert you to missing alternative text by using a red border around the dropdown button and the text input field!

#### Tables

Like images, you can keep tables as-is or you can set them to be ignored and removed, depending on the label you select.

<img src="img/structure-table-dropdown.jpg" alt="" width="75%" />

Using the **First row is the table’s header** and the **First column is the table’s header** you can also specify how Bookalope should treat a table’s first row and column. Additionally, you can enter a caption text here or you can mark a paragraph as caption for the table.

### Failed import

It may happen that Bookalope fails to import an object that it encounters in a document. That can be, for example, a more complex nested text boxes in a Word file, or an unsupported image file format. If that happens, Bookalope will alert you to the problem by inserting a warning image instead:

<img src="img/structure-import-failed.jpg" alt="" width="75%" />

Note that this placeholder image is set to be ignored.

# Done

It’s a lot to take in, but this Structure page is the most involved you’ll ever get with your document using Bookalope. Once you’ve worked your way through this page you’re almost done!

At the bottom of the page click the **Confirm structure and Continue** button to commit any changes and to tell the Bookalope server to go ahead and clean up and structure your document, and to move on to the [Content](content) page.
