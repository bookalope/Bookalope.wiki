# Content

[Introduction](#introduction)  
&emsp;[Content and presentation](#content-and-presentation)  
&emsp;[Page overview](#page-overview)  
[Import options](#import-options)  
[Your document](#your-document)  
&emsp;[Key Shortcuts](#key-shortcuts)  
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

The Structure page is the most complex of all the Bookflow pages, and it’s where the heavy lifting happens — both for Bookalope and for the user. Once you’ve worked your way through this page, the rest becomes a breeze. But don’t panic! Just because many options are available on this page doesn’t mean that there is a lot of work to do for you.

At the core of working with Bookalope is the [separation of content and presentation](introduction#content-and-presentation) of your book. After you’ve uploaded your book, Bookalope’s AI analyses the content of your book and how that content is styled, and based on that it “labels” the structure of your book. It’s now your job to review those structure labels and to make adjustments if necessary.

### Page overview

The Structure page can appear to be a large and long page, depending on the size of your document. That’s because this one page renders your _entire_ book from start to finish!

<img src="img/structure.jpg" width="50%" alt=""/>

As you can see, there are two sections on this page: [Additional import options](#import-options) and [Your document](#your-document). Read on to discover how these two sections help you get your document into perfect shape!

# Import options

The import options instruct Bookalope to perform additional content clean-up alongside the structuring, although the clean-up itself takes a more conservative approach. That means that Bookalope will modify your content only if it’s _absolutely_ certain that it’s safe to do so; if an automatic change is ambiguous then Bookalope will mark up the issue for review on the [Content](content) page.

<img src="img/structure-import-options.jpg" width="75%" alt=""/>

Currently, Bookalope supports three different import options to automatically clean up your book:

 - **Collapse spaces**: Any two or more spaces, tabs, or other [whitespace characters](https://en.wikipedia.org/wiki/Whitespace_character) are replaced with a simple space.
 - **Fix typewriter quotation marks**: From an aesthetic and typographical point of view, straight typewriter [quotation marks and apostrophes](https://en.wikipedia.org/wiki/Quotation_mark) (i.e. `"` and `'`) should be replaced with their curly equivalents (i.e. `“ ”` and `‘ ’`), unless these marks denote units of measurement.
 - **Clean up and fix hyphens**: The [hyphen](https://en.wikipedia.org/wiki/Hyphen) character is used in different contexts to denote different features: to break words across lines, to indicate an abrupt change of thought, to express a range, or to represent a mathematical minus. Typographically, however, these different features should be expressed using different variations of the hyphen: e.g. a breaking hyphen, an em-dash or en-dash, or an actual minus sign. Using this option tells Bookalope to clean up suspicious uses of the standard hyphen whenever possible, and to replace these with their proper typographical equivalents.
 - **Remove existing page breaks**: If you’ve imported your book from a paged file format (e.g. a Word document) then it contains the page breaks from that original document. If you decide that you’d rather not carry that page break information forward through your book conversion, then you can check this option to remove all page breaks.

Tick (or otherwise leave bank) the checkboxes to confirm that you want Bookalope to clean up your book during import.

# Your document

The _Your document_ section occupies most of the Structure page, and is the most important part of the entire Bookflow. It renders your document and shows you in great detail the structure that Bookalope has determined. It also allows you to tweak and enrich the extracted structure easily.

But first, let’s review some useful keyboard shortcuts that make working through your document much easier.

### Key shortcuts

To navigate this page with more ease, you can press <kbd>T</kbd> to jump to the top of the page, and <kbd>B</kbd> to jump to the bottom of the page.

### Document views

A _Document view_ allows you to filter out content that’s not immediately relevant for what you’re working on. For example, to review all images you can either scroll through your entire document and try to find the images, or you can switch into the **Image view** and filter out everything else.

<img src="img/structure-views.gif" width="50%" alt=""/>

The Structure page offers five different views, each of which can be entered using a dedicated key:

- **Normal View**: No filter is applied in this view and all elements in your document are visible. Use the <kbd>A</kbd> key to enter this view.
- **Images View**: This view shows all images of your document, including their captions (if they’ve been labeled accordingly). Use the <kbd>I</kbd> key to enter this view.
- **Selected Elements View**: [Bulk-selecting elements](#bulk-selecting-elements) can be very useful when working with paragraphs of the same type that are scattered across your document. This view filters everything but the currently selected elements. Use the <kbd>S</kbd> key to enter this view.
- **Empty Paragraphs View**: By default, Bookalope ignores empty paragraphs which may not be intended. So, this view shows you all empty paragraphs (if any) and filters the rest. Use the <kbd>E</kbd> key to enter this view.
- **Headings View**: The larger structure of a document is important for generating the TOC and for accessibility. This view shows only heading elements and filters out everything else. Use the <kbd>H</kbd> key to enter this view.

Note that pressing the same key twice toggles the same view on and off: it switches between a view and the entire document (the Normal View).

### Bulk-selecting elements

Every paragraph, page break, and image in your document has a checkbox next to it which you can check and uncheck. The purpose of the checkbox is to create a selection of multiple elements based on different properties. Any change to a selected element then cascades to all elements in that selection.

<img src="img/structure-checkbox.jpg" width="75%" alt=""/>

There are three ways of creating a selection:

- **Manual selection**: By default, selecting one element will deselect the current selection. Hold the <kbd>Command ⌘</kbd> key on Mac (or <kbd>Ctrl</kbd> key on Windows) to _add_ more elements to the current selection.
- **Selecting based on styling**: Every paragraph in your document has a set of style properties (e.g. font and size, weight, color, margins, and more) which serves as the basis for structural classification. Hold down the <kbd>Alt</kbd> key when clicking a single paragraph and Bookalope will select all paragraphs with the exact same style properties. Like with the manual selection, by also holding down the <kbd>Command ⌘</kbd> key on Mac (or <kbd>Ctrl</kbd> key on Windows) you’ll _add_ to the current selection rather than replacing it.
- **Range of consecutive elements**: If you select a paragraph and then hold down <kbd>Shift</kbd> while selecting a second one, Bookalope selects all paragraphs in between those two, effectively selecting a range. Here, too, hold down the <kbd>Command ⌘</kbd> key on Mac (or <kbd>Ctrl</kbd> key on Windows) to _add_ to the current selection rather than replacing it.

Please note that selecting bulk items works on paragraphs and images separately.

### Dragging elements

Between the label of an element and the rendered document is a gray “drag handle”.

<img src="img/structure-drag-handle.jpg" width="75%" alt=""/>

You’ve probably noticed a similar handle on the [Books and Bookshelves](books-and-bookshelves) page. If you click on this handle you can drag the entire element up or down, rearranging your paragraphs, page breaks, images, and tables in whichever way necessary. However, you can only drag a maximum of five elements at any one time, which, in practice, has been enough.

### Labeling Elements

When you upload your document, Bookalope’s custom-designed [AI](https://en.wikipedia.org/wiki/Artificial_intelligence) extracts its content and detailed information about the styling of the content. Bookalope then attempts to classify the content based on its styling; for example, it attempts to determine which paragraphs are the headings of what level, what page breaks are useful, what text portions might be emphasized text, and so forth.

One thing you should note as you work your way through your document it that Bookalope saves all your changes automatically, so you can close your browser at any time and pick up your work later!

Bookalope shows the result of that classification as a label to the left of every element in your document. You can adjust that label if necessary, and you can add more detailed information to it.

<img src="img/structure-labels.jpg" alt="" width="75%" />

You can see a structured rendering of your original document. In our example here, we have the heading **A Blog Collection**, followed by an empty paragraph and a page break. To the left of each paragraph you have its current label: the correct label **Chapter Title** for the paragraph, the **Ignore** label for the empty paragraph (because we won’t need it anymore), and the **New chapter** label for the page break. We’ll detail these labels later.

Right next to every label is a checkbox for bulk-selecting elements. We talked about that [above](#bulk-selecting-elements).

And right next to the checkbox for bulk-selection is a button which opens up a dropdown menu for more options. That button may be ghosted and isn’t clickable if no further options are available for a particular label.

#### Paragraphs

Bookalope’s AI puts great effort into assigning correct labels to the paragraphs of your document. These labels express headings (therefore creating the larger structure of your document) or they represent other text elements like abstracts, quotes, poems, and so forth. Click on the label select box, and you’ll see a complete list of supported paragraph labels:

<img src="img/structure-par-labels.jpg" alt="" width="25%" />

You’ll notice that the labels are grouped:

- **Headings**: The Headings labels are reserved for those paragraphs that are a heading for a new section of your book; from _Part_ through _Chapter_, down to a _Sub-subsection_. The _Subtitle_ label allows you to label a paragraphs below a heading as a subtitle of that heading. Please note that _Part_ and _Chapter_ headings open a new page! Also note that multiple consecutive heading paragraphs are merged into one single heading, and their paragraph breaks are transformed into line breaks.
- **Paragraphs**: The majority of paragraphs in your document are simple, narrative paragraphs with the _Paragraph_ label. But some stand apart from the normal narrative structurally and visually. By using any of the following labels you can instruct Bookalope to style these according to their label, and also to generate appropriate accessibility markup if necessary. Let’s take a look at those other paragraph labels:
  - _Paragraph_: This is just a normal paragraph anywhere in your text.
  - _First Paragraph_: Use this label if you want to treat a random paragraph as if it followed first after a heading. Normal paragraphs following a heading are the same as the _First Paragraph_, but occasionally you might like to treat a random paragraph as a first one.
  - _Dedication_: A paragraph that’s a dedication, often used on a dedication page in a book. If you mark your chapter as _Dedication_ then you won’t need to use this paragraph.
  - _Letter_: Sometimes narrative contains a letter or note, and you can use this label to indicate that.
  - _Quote_: A quotation from another source.
  - _Poem_: A verse or line of a poem.
  - _Quote Author_ and _Poem Author_: Use this label if your paragraph follows a _Quote_ or _Poem_ and if it contains the author or reference for it.
  - _Verbatim_: If your narrative contains code or other text that needs to stand out using a [fixed font](https://en.wikipedia.org/wiki/Monospaced_font), then this label can come in handy.
  - _Abstract_: A summary or abstract that should follow a heading. You can use this when you work with an academic publication which often contains an abstract at the beginning of chapters.
  - _Exercise_: An experimental label for future use. It’s intended for paragraphs that contain an exercise or a set of instructions to the reader, and in the future perhaps may also contain [interactive GUI elements](https://en.wikipedia.org/wiki/Graphical_user_interface).
  - _Address_: A paragraph that contains a real-world address.
  - _Caption_: Use this label in conjunction with an [image](#images) or [table](#tables) to mark up the caption of an image or table.
- **List Items**: Sometimes a paragraph is the item of a bulleted or numbered list, and these are the labels for such list items. If you label a paragraph as a list item and if the paragraph starts with a number or a bullet character of sorts, then Bookalope will automatically attempt to remove them (because it won’t be needed anymore). The _TOC Item_ label is somewhat special here; we discuss the Table of Contents in more detail [here](how-to/#toc).
- **Insets**: On occasion it is useful to set apart a paragraph from the main text, and that’s what an _Inset_ does. You can choose a paragraph alignment within the inset as well.
- **Other**: Finally, some paragraph labels don’t really fit into any of the above categories.
  - A _Note_ is a paragraph linked to from somewhere else in the text and Bookalope will usually label note paragraphs for you. Often you can find those paragraphs after importing an ebook (for more details see our [_Footnotes and Endnotes_ recipe](recipes#footnotes-and-endnotes)).
  - A _Separator_ paragraph is a narrative break which you may need to make explicit. Some such breaks are expressed using an empty paragraph, or a [typographical ornament](https://en.wikipedia.org/wiki/Dingbat) or a [dinkus](https://en.wikipedia.org/wiki/Asterism_(typography)#Dinkus) glyph like an asterism `⁂` or three asterisks `* * *`.
  - If you want to ignore and remove a paragraph from you document, simply use the _Ignore_ label ; note that Bookalope will set all empty paragraphs to _Ignore_ by default!

As a general rule, Bookalope is strict about placing labels, and it will ignore labels that it deems irrelevant in a given context. For example, the _Subtitle_ label only makes sense if it follows a heading, whereas the _Caption_ label only makes sense for paragraphs that precede or follow an image or table.

We often want to add more detailed information for a paragraph (and for accessibility’s sake we should). To do so, click the button to the right of the checkbox to open a dropdown box specific to a paragraph label.

<img src="img/structure-chapter-dropdown.jpg" alt="" width="75%" />

With the paragraph labeled a _Chapter Title_, we can now further specify the kind of the chapter that this title opens, e.g. a _Halftitle_ or _Copyright_ chapter, an _Epilogue_, and so forth. Additionally, you can check the **Remove from Table of Contents** option if you don’t want to list that heading in your book’s TOC; or you can check the **Hide chapter title** option if you don’t want the heading shown in the chapter at all.

Notice the text at the bottom of the dropdown: Bookalope shows you a summary of the paragraph properties that it has extracted. It can sometimes be useful to know these properties, and to compare them with other paragraphs.

_Section_, _Subsection_, and _Sub-subsections_ have a similar dropdown:

<img src="img/structure-section-dropdown.jpg" alt="" width="75%" />

Here too you can remove the heading from the book’s TOC or hide it in the book. In addition, check the **Insert chapter break before** option if you’d like to open a new chapter right before this header; if you do, you can select the chapter kind in the same way you did for _Chapter_ headings.

If your paragraph is a list item, whether for a bullet list or a numbered list, you can modify the list item’s indentation level:

<img src="img/structure-list-dropdown.jpg" alt="" width="75%" />

That’s particulalry useful if you’re working with plain paragraphs whose text content mimics a list item. Bookalope is good about recognizing such paragraphs and labeling them correctly. More importantly, once you’ve confirmed that the paragraph is indeed a list item then Bookalope automatically removes the bullet or number, thus creating a properly structured list.

Even simpler is the dropdown for a normal _Paragraph_:

<img src="img/structure-par-dropdown.jpg" alt="" width="75%" />

Similarly to the different section headings you can check the **Insert chapter break before** option in order to open a new chapter right before this paragraph. Selecting the checkbox adds more fields to enter further information about the newly inserted chapter break:

<img src="img/structure-par-dropdown-more.jpg" alt="" width="75%" />

#### Paragraph inline elements

So far we’ve talked about managing the paragraph itself, but we haven’t discussed its content. You may have noticed already that some paragraph text is blue, some text has a light-blue background color, or the text is printed in italic or bold font.

<img src="img/structure-par-inline.jpg" alt="" width="75%" />

If you move your mouse pointer over the paragraph content, Bookalope will show you details for text portions whose style deviates from the paragraph’s style. These styling deviations may have structural significance, or they may be relics from editing or unintended remnants of pasting text from another source.

Notice the bold letter “**i**” next to every text portion with a style deviation. It’s short for “information” and if you hover your mouse over it then Bookalope will show more information about that particular text portion.

As with paragraphs, you can review how Bookalope has interpreted these style changes and you can make adjustments if necessary. For example, if a text portion uses italicized text and the paragraph’s styling does not then Bookalope will label that text portion as _Emphasized text_. Other labels are _Normal text_ or _Strong text_, and _Small-caps text_.

Similarly to style changes, Bookalope shows line breaks as red [pilcrows](https://en.wikipedia.org/wiki/Pilcrow) which you can either _Keep_, _Ignore_, or turn into a _New paragraph_ break:

<img src="img/structure-par-inline-br.jpg" alt="" width="75%" />

If you turn a line break into a _New paragraph_ then that new paragraph will receive the same label as the original one.

If a paragraph contains multiple inline elements, then you can also bulk-change these inline elements all at once! If you press the <kbd>Alt</kbd> key while making a selection for a single style change (or line break) then that change will cascade to _all_ style changes (or line breaks) in the same paragraph. **Important**: due to how browsers implement their select elements, please press the <kbd>Alt</kbd> key _before_ you click the select and release it _after_ you’ve made your selection.

Internal and external links are shown as blue text, whereas notes are shown with a blue outline and a light-blue background.

#### Page breaks

If Bookalope detects an explicit page break in your original document, then it preserves that page break and displays it here. Remember that a _Chapter Title_ always opens a new page, and therefore a page break before a _Chapter Title_ is redundant and is automatically classified to be ignored and later removed.

However, sometimes it’s necessary to keep a page break in which case Bookalope allows you to translate that page break into a heading:

<img src="img/structure-break-labels.jpg" alt="" width="25%" />

For every heading you can enter a title text as well as manage whether that title ought to be listed in the TOC or whether it should be hidden from the reader. These options are the same as for the paragraph headings [above](#paragraphs):

<img src="img/structure-break-dropdown.jpg" alt="" width="75%" />

If you’ve selected a _Chapter Title_ then you can also select the **Chapter kind** to tell Bookalope more about the kind of chapter that the new _Chapter Title_ will open here.

In addition to such explicit page breaks, documents like Word flow their content automatically across pages which results in _implicit_ page breaks. Bookalope recognizes these implicit page breaks and displays them as part of the text:

<img src="img/structure-pagebreak.jpg" alt="" width="75%" />

You will be able to work with page breaks on the [Content](content) page.

#### Images

With respect to ebook accessibility, images need extra attention and you can manage all the required details with Bookalope. So, you can assign different labels to an image just like you’ve labeled paragraphs and page breaks.

<img src="img/structure-image-labels.jpg" alt="" width="25%" />

Let’s take a closer look at these different labels:

- **Image**: This label is for normal images that show up as images in your book (with or without captions).
- **Decorator**: By marking an image as a _Decorator_ you tell Bookalope to treat this image as a visual embellishment that has no further meaning in the context of your book. Thus, Bookalope won’t require an alternative text for that image anymore.
- **Separator**: Similarly to a _Separator_ paragraph, some images are used to illustrate a narrative break. A [fleuron](https://en.wikipedia.org/wiki/Fleuron_(typography)) or other ornaments are commonly used, and this option allows you to mark the image as a separator.
- **Replace with…**: These options allow you to remove an image completely and replace it with a textual element. Using the dropdown box, you can specify more details for that new textual element; however, it’s important to note that you can edit the new text with more flexibility on the [Content](content) page:
  - _Heading_: Replace the image with a heading; this is particularly useful if an image is used as a chapter heading and should be replaced with actual text to improve accessibility of the exported file.
  - _Paragraph_: Replace the image with a paragraph. Like above, you can assign a label (e.g. “Poem”) to the new paragraph.
  - _Table_: If you want to replace an image with a table, editing the table becomes a little finicky because you can only specify the dimensions of the table here, and edit the content on the next page. However, all table options listed [below](#tables) are available, too.
- **Ignore**: Ignores and removes the image entirely.

As with paragraphs and page breaks, images also have a dropdown box that you can use to add information and to tweak the image itself.

<img src="img/structure-image-dropdown.jpg" alt="" width="75%" />

You can adjust an image’s horizontal **Alignment** and its **Scale** (i.e. “small”, “medium”, or “large” image) easily with the two select buttons. You can also enter a caption text here, and, most importantly for exporting an accessible book, you should enter an alternative text for the image. That alternative text should be a meaningful description of your image; reading apps will present that alternative text to readers who cannot see the image itself.

Note that Bookalope will alert you to missing alternative text by using a red border around the dropdown button and the text input field!

If you need to replace an image with a new one, then simply click on that image. Clicking on an image opens a file selector which allows you to choose a new image, either in JPG, PNG, or GIF format, and upload that new image to Bookalope.

#### Tables

Like images, you can keep tables as they are or you can set them to be ignored and removed, depending on the label you select.

<img src="img/structure-table-dropdown.jpg" alt="" width="75%" />

Using the **First row is the table’s header** and the **First column is the table’s header** checkboxes, you can also specify how Bookalope should treat a table’s first row and column.

Some tables, however, contain only text that may be better managed as a paragraph or an item list. In that case, you can _flatten_ the rows of such a table table: Bookalope will join all paragraphs of a row into a single paragraph and separate them using a line break. Flattening all rows of a table in that way allows you to replace that entire table with a more manageable—and more accessible!—content structure.

And, like with images, you can enter a caption text or you can mark a paragraph as caption for the table.

### Failed import

Bookalope might fail to import an object that it encounters in a document. This can be, for example, a more complex nested text box in a Word file, or an unsupported image file format. If that happens, Bookalope will alert you to the problem by inserting a warning image instead:

<img src="img/structure-import-failed.jpg" alt="" width="75%" />

Note that this placeholder image is set to be ignored.

# Done

It’s a lot to take in, but this Structure page is the most involved you’ll ever get with your document using Bookalope. Once you’ve worked your way through this page you’re almost done!

At the bottom of the page, click the **Confirm structure and Continue** button to commit any changes and to tell the Bookalope server to clean up and structure your document, and to move on to the [Content](content) page.
