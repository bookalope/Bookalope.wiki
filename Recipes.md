# Content

[Introduction](#introduction)  
[Managing the Table of Contents](#managing-the-table-of-contents)  
&emsp;[Table of Contents and ebook navigation](#table-of-contents-and-ebook-navigation)  
[Book cover image](#book-cover-image)  

# Introduction

On this page we’ve collected recipes of how to solve certain problems and how to manage common tasks when converting books using the Bookalope tools. Please [contact us](https://bookalope.net/contact.html) if you want to suggest a topic!

# Managing the Table of Contents

Like many other document editors Bookalope manages the Table of Contents (TOC) for you: it assembles the TOC from the headings in your document. However, you need to tell Bookalope where _exactly_ it should place that generated TOC.

Remember that the paragraph labels on the [Structure](structure/#paragraphs) page contained one particular label: the **TOC item**. That paragraph label is the key to telling Bookalope where to place a TOC. If in your book you label a number of consecutive paragraphs as **TOC item**, then Bookalope will know that these paragraphs are, in fact, a TOC.

<img src="img/recipes-toc-structure.jpg" alt="" width="75%" />

So, when you confirm the Structure on the page, Bookalope removes all **TOC item** paragraphs and puts a placeholder in their stead. On the [Content](content) page you will then see that placeholder:

<img src="img/recipes-toc-content.jpg" alt="" width="75%" />

Also note that we have marked the paragraph _Table of Contents_ as chapter title and set its kind to “toc”, therewith telling Bookalope that the chapter it opens contains a TOC.

And so, if Bookalope encounters a chapter that’s marked as “toc” but which does not contain a TOC, then Bookalope will insert one. Furthermore, if you export your document as an ebook and if your book does not contain a “toc” chapter then Bookalope will insert one (that’s because the ebook accessibility standard requires it).

### Table of Contents and ebook navigation

In addition to the TOC that’s visible to the user as part of the book, ebooks contain additional, internal navigation information. That navigation information is also constructed from the book’s headings information, but it contains _all_ headings — whether they’re visible in the book’s TOC or not.

That means that while you can control whether a heading shows in the book’s TOC or on the page itself (see also [here](structure#paragraphs)), you _can not_ control the ebook’s internal navigation information. To ensure proper accessibility to all of your ebook’s content, Bookalope manages the internal navigation completely transparently for you!

# Book cover image

As book designers we really do judge a book by its cover. Having an appealing book cover image is important, which is why Bookalope takes  extra care of this step.

If you [upload](upload) a file format which contains an explicit book cover image (e.g. an ebook) then Bookalope extracts that image and manages it automatically as the book’s cover image. If you upload [metadata](bookalope-web-application/#metadata) that contains cover image information then Bookalope handles that as well.

You can manage the book cover image of every Bookflow through its metadata page:

<img src="img/recipes-cover.jpg" alt="" width="75%" />

Here, you can browse for a local file to update the existing cover image, or you can click the **Picture** icon to have Bookalope [generate a cover image](https://github.com/mgiraldo/tenprintcover-py) for you (the text _Generate cover image_ will be displayed). However, if you don’t want a book cover image at all for your book, click the **Trashcan** icon.

By default, Bookalope takes care of the cover image’s alternative text. If you enter a text here, though, Bookalope will use your text instead.
