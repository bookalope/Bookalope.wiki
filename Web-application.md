# Content

[Introduction](#introduction)  
[Bookflow steps](#bookflow-steps)  
[Metadata](#metadata)  
&emsp;[Book metadata](#book-metadata)  
&emsp;[Bookflow metadata](#bookflow-metadata)  

# Introduction

Bookalope’s web application is not the only way to interact with the Bookalope tools, but it’s definitely the easiest and most intuitive way. It’s also an interactive way of working directly with your document: editing and organizing its content, as well as reviewing and fixing issues.

You’ve already used the web application to [create your account](account-setup), to [manage your user profile](profile-management), and to create and organize your [books and bookshelves](books-and-bookshelves). In the same way you can use the web application to convert your book.

When we introduced the concept of [Bookflows](using-bookalope#bookflows) we mentioned that a Bookflow can be in one of several steps. The web application walks you through these steps one after another, guiding you through your book conversion. You can see the list of Bookflows for any one of your books by clicking on the book’s title on [your main page](books-and-bookshelves#introduction) (the first page after you’ve logged in).

<img src="img/book-enter-bookflow.jpg" width="50%" alt=""/>

You can see here that there’s currently only one Bookflow available for the book. We’ve [already discussed](books-and-bookshelves#manage-a-book-and-its-bookflows) the action icons at the right, so, there’s only one thing left to do on this page: entering the Bookflow at its current step. To do so, just click the name of the Bookflow.

# Bookflow steps

When you convert a book, Bookalope’s web application guides you through the following steps:

 1. [Upload](upload): On this page you select the file that you’d like to convert, and you upload it to the Bookalope server.
 2. [Structure](structure): On this page you can review the structure of your book, make adjustments if necessary, and add more information that further improves the quality of your exported file.
 3. [Content](content): On this page you can review, and optionally fix, issues that Bookalope may have found in your book.
 4. [Convert](donvert): On this page you select the file format you’d like to download, control or tweak the output, then convert and download your finished book.

Click on any of the steps in the list to learn more!

# Metadata

Every book has metadata that identifies it, e.g. the book’s title and author, and its [ISBN](https://en.wikipedia.org/wiki/ISBN_Number) number. You can use Bookalope to manage some of your book’s metadata, or you can upload external metadata files in [ONIX3](https://www.editeur.org/11/Books/) format (we’re currently also considering [MARC](https://www.loc.gov/marc/), but we haven’t started on an actual implementation just yet — watch out for announcements!).

Bookalope organizes metadata for every Bookflow. In addition, you can upload external metadata files for a book and that metadata then cascades to all of the book’s Bookflows. Let’s take a closer look.

### Book metadata

Navigate to your Bookalope home page where all of your [books and bookshelves](books-and-bookshelves) are listed. Find the **Edit** action icon at the far right of every book, and click that icon.

<img src="img/book-metadata.jpg" width="50%" alt=""/>

On the book’s metadata page you can now change the book’s name (not to be confused with its title) or you can upload an ONIX3 file. Please note that the ONIX3 file must have only one single product description and it must use descriptive tags. When you upload a valid ONIX3 file then its metadata will cascade to all of this book’s Bookflows.

<img src="img/book-edit-metadata.jpg" width="50%" alt=""/>

Click the **Update Book** button to commit the changes to the server, or follow the **Back to My Books** link to abort changing the book’s metadata.

### Bookflow metadata

The detailed metadata information is stored with individual Bookflows. That allows you to change the metadata per conversion if you’re using more than one versions of the same book.

Navigate to the book’s Bookflow overview, and to the right of every Bookflow name you will find an **Edit** action icon.

<img src="img/bookflow-metadata.jpg" width="50%" alt=""/>

Clicking that icon takes you to the page where you can edit the metadata for the selected Bookflow. There are three sections on that page; let’s take a closer look at each of them.

<img src="img/bookflow-edit-metadata.jpg" width="50%" alt=""/>

**Cover image**. In this section you manage your book’s cover image. For more details please take a look at our [_Book cover image_ recipe](recipes/#book-cover-image).

**Metadata**. This section contains the central information about your book: its title, author, languages used in your book, and so forth. If you’ve uploaded an ONIX3 file you will find that the information has already been filled in from the uploaded file. Note the _Language_ dropdown where you select the primary language of your book; in addition to that primary language, your book’s text may contain other languages and you can select them with the list in the _Other languages_ box. These other languages are important if you’d like to classify the content of your book by the languages used, see the [_Managing multiple languages_ recipe](recipes#managing-multiple-languages) or the [Content page](content#options) for more details. If you’d like us to add more languages, [contact us](https://bookalope.net/contact.html).

**Accessibility information**. This section contains additional metadata that’s only useful for accessible ebooks. If your book is structured well and you supply appropriate alternative text for your images, then Bookalope is able to produce an accessible ebook. However, in some cases you might like to customize the default metadata. That’s what you can do here.

**Urchin Tracking Module (UTM) parameters**. If your ebook contains links to external websites, for example your company’s homepage or social media pages, then Bookalope allows you to track readers’ clicks on those links using standard [UTM parameters](https://en.wikipedia.org/wiki/UTM_parameters) that integrate seamlessly with your existing marketing campaign tracking. While the _Source_ parameter is always set to “ebook,” you can fill in the _Medium_ and _Campaign_ parameters that identify the ebook from which a user navigates to the external website. Please note that this is a feature available only to [Enterprise Plans](profile-management#plans).

When you’re done and have filled in all the fields, click the **Update Bookflow** button to commit your changes to the server, or follow the **Back to all Bookflows** link to abort them.
