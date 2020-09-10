# Content

[Introduction](#introduction)  
[Bookflow steps](#bookflow-steps)  
[Metadata](#metadata)  
&emsp;[Book metadata](#book-metadata)  
&emsp;[Bookflow metadata](#bookflow-metadata)  

# Introduction

Bookalope’s web application is not the only way to interact with the Bookalope tools, but it’s the easiest and intuitive way of doing so. It’s also an interactive way of working directly with your document, editing and organizing its content, and reviewing and fixing issues.

You’ve already used the web application to [create your account](account-setup) and to [manage your user profile](profile-management), and to create and organize your [books and bookshelves](books-and-bookshelves). In that same manner you can use the web application to convert your book.

When we introduced the concept of [Bookflows](using-bookalope#bookflows) we mentioned that a Bookflow can be in one of several steps. The web application walks you through these steps one after another, thus guiding you through your book conversion. You can see a list of Bookflows for any one of your books by clicking on the book’s title on [your main page](books-and-bookshelves#introduction) (the first page after you’ve logged in).

<img src="img/book-enter-bookflow.jpg" width="50%" alt=""/>

You see here that there’s currently only one Bookflow available for the book. We’ve [already discussed](books-and-bookshelves#manage-a-book-and-its-bookflows) the action icons at the right, so, there’s only one thing left to do on this page: entering the Bookflow at its current step. To do so, just click the name of the Bookflow!

# Bookflow steps

When you convert a book, Bookalope and its web application guide you through a number of steps:

 1. [Files](upload): on this page you select the file that you’d like to convert, and you upload it to the Bookalope server.
 2. [Structure](structure): on this page you can review the structure of your book, make adjustments if necessary, and add more information that further improves the quality of your exported file.
 3. [Content](content): on this page you can review, and optionally fix, issues that Bookalope may have found in your book.
 4. [Convert](donvert): on this page you select the file format you’d like to download, you can control and tweak the output, and convert and download your book.

Click on any of the steps in the list, to learn more!

# Metadata

Every book has metadata that’s used to identify that book, e.g. the book’s title and author as well as its [ISBN](https://en.wikipedia.org/wiki/ISBN_Number) number. You can use Bookalope to manage some of your book’s metadata or you can upload external metadata files in [ONIX3](https://www.editeur.org/11/Books/) format (we’re currently also considering [MARC](https://www.loc.gov/marc/), but we haven’t started on an actual implementation just yet).

Bookalope organizes metadata for every Bookflow. In addition to that, you can upload external metadata files for a book and that metadata then cascades to all of the book’s Bookflows. Let’s take a closer look.

### Book metadata

Navigate to your Bookalope home page where all of your [books and bookshelves](books-and-bookshelves) are listed. Find the **Edit** action icon at the far right of every book, and click that icon.

<img src="img/book-metadata.jpg" width="50%" alt=""/>

On the book’s metadata you can now change the book’s name (not to be confused with it’s title) or you can upload an ONIX3 file. Please note that the ONIX3 file must have only one single product description and it must use descriptive tags. When you upload a valid ONIX3 file then its metadata will cascade to all of this book’s Bookflows.

<img src="img/book-edit-metadata.jpg" width="50%" alt=""/>

Click the **Update Book** button to commit the changes to the server, or follow the **Back to My Books** link to abort.

### Bookflow metadata

The detailed metadata information is stored with individual Bookflows. That’s to allow you to change the metadata per conversion if you’re using more than one versions of the same book.

Navigate to the book’s Bookflow overview, and to the right of every Bookflow name you find an **Edit** action icon.

<img src="img/bookflow-metadata.jpg" width="50%" alt=""/>

Clicking that icon takes you to the page where you can edit the metadata for the selected Bookflow. There are three sections on that page, so let’s take a closer look at each of them.

<img src="img/bookflow-edit-metadata.jpg" width="50%" alt=""/>

**Cover image**. In this section you manage you’re books cover image. For more detail on this, please take a look at our [_Book cover image_ recipe](recipes/#book-cover-image).

**Metadata**. Well, that section contains the actual and interesting information about your book, like its title, author, primary language, and so forth. If you’ve uploaded an ONIX3 file then you find that the information has already been filled in.

**Accessibility information**. This section contains additional metadata that’s only useful for accessible ebooks. Bookalope _always_ produces accessible ebooks; however, in some cases we’d like to customize the default metadata. That’s what you can do here.

When you’re done and have filled in all the fields, click the **Update Bookflow** button to commit your changes to the server, or follow the **Back to all Bookflows** link to abort.
