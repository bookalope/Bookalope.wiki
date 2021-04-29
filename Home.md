# Content

[Welcome](#welcome)  
[Overview](#overview)  
[Content and presentation](#content-and-presentation)  
[How Bookalope works](#how-bookalope-works)  
&emsp;[Import](#import)  
&emsp;[Content checks](#content-check)  
&emsp;[Convert](#convert)  
&emsp;[Test book version](#test-book-version)  
&emsp;[There’s more](#theres-more)  
[Great features](#great-features)  
[Notes](#notes)  
&emsp;[Publishing buzzwords](#publishing-buzzwords)  
&emsp;[What if…](#what-if)  

# Welcome

Hello, and welcome to Bookalope! This manual will guide you through the basics of using Bookalope for your ebook conversion and print book design projects, and it points you to the more technical documentation of integrating the Bookalope tools into your existing publishing workflow.

Originally developed by software veteran [Jens Tröger](https://www.linkedin.com/in/jenstroeger/), Bookalope is a set of powerful tools geared to help you in all stages of your book design and book production process. It uses a custom-designed [AI](https://en.wikipedia.org/wiki/Artificial_intelligence) to ensure your content is clean, well structured, and precise. Bookalope not only gives you the tools to create a unique book, it also ensures that your book meets all industry standards. In short, it fast-tracks and streamlines your book production workflow so you can focus on the _creating beautiful books_ while the Bookalope tools take care of all technical details and tediousness.

# Overview

You can jump right into our manual from here and make your way down through the different topics, or you can use the navigation menu to the right (or at the bottom) for an overview.

- [A complete example](complete-example)<br>To give you a sense of how the Bookalope tools work, here’s a complete example of a book conversion from uploading your manuscript or broken ebook to downloading a valid and accessible ebook or any other export file format that Bookalope supports.
- [Using Bookalope](using-bookalope)<br>This is where the magic happens, where we dive into all of Bookalope’s details.
- [Recipes](recipes)<br>We’ve collected a number of recipes that show you exactly how to manage and work with various aspects of creating a book: creating a Table of Content, dealing with your book’s cover, and several more. A treasure trove of How-To’s.
- [Pricing](https://bookalope.net/pricing.html)<br>Different users have different pricing needs, and we strive to accommodate yours with our different pricing tiers. This page gives you more information about these three tiers.
- [Frequently Asked Questions](https://bookalope.net/support.html#faq)<br>Want to know more about Bookalope? Then read our answers to your top questions.
- [Glossary](glossary)<br>You can find detailed explanations of Bookalope’s terminology in our ever-growing glossary.
- [Contact Info](https://bookalope.net/contact.html)<br>If you have questions, suggestions, or concerns then let us know!

First, though, let’s talk about a fundamental feature at the core of Bookalope—the _strict separation of content from its presentation_.

# Content and presentation

In our workshop at the [2020 Digital Publishing Summit](https://www.edrlab.org/events/digital-publishing-summit-2020/) we dove deep into the importance of separating the content of a book from its presentation; you can watch the full video [here](https://www.youtube.com/watch?v=iriRUaaLmRA). Working efficiently with Bookalope means working primarily with the content of your book—as _separate_ from the content’s later presentation using various export file formats. For example, generating an accessible, reflowable, and responsive ebook requires different presentation rules for your book’s content than generating a print-ready book for a fixed page size and font choice.

Traditionally, it’s the book designer’s job to take a book and design a print representation for the book’s content following the specifications of a publishing house. She’ll express the structure of the book’s content using different fonts and sizes, design headings, main text, spacing, and controlling how text flows across pages and around images. As a result, we’ve become very familiar with noticing the _visually designed_ content of a book.

When you upload your book to Bookalope, chances are that the structure of your book is already styled in some way. Maybe it’s not perfect, maybe it’s inconsistent, maybe it’s just a sketch that helped you focus on writing your book’s content. It doesn’t really matter. What matters is that Bookalope takes your file and extracts the structure of your book based on the styling present in the file. In a sense, Bookalope attempts to undo the design process.

By separating the structured content of your book from its initial presentation, Bookalope enables us to focus on content first. It also ensures that, when exporting a book as ebook or print book, the content is accessible, clean, and consistently styled across the entire book. While this approach may sound odd at first, it actually enables you to create accessible, functional, and beautiful books efficiently and with just a few clicks!

# How Bookalope works

Analyzing and converting a book manuscript with Bookalope consists of three steps, and we’ll walk through them in detail later. But it’s good to get a sense for them now already:

### Import

**Separate your book’s content from its original styling, and structure it.**<br>Upload your manuscript. Bookalope’s AI then analyzes the book’s styling and structure and runs your book through an initial cleanup. You review the structure, enrich it with more information (optional), and select more clean-up options to further improve your book.

### Content checks

**Finalize and perfect your book’s content.**<br>Bookalope also checks your content for all sorts of spelling, typographical, and punctuation issues which you’re free to fix or ignore. If needed you can still make some edits to your book’s content, to give it that last perfect polish.

### Convert

**Add visual styling to your book’s content, and export.**<br>And you’re all set! You can now download your book in your preferred format, e.g. valid and accessible ebook formats, accessible PDF for print, structured InDesign as a foundation for your professional book design, or several other XML formats to fit your existing XML production flow.

### Test book version

By default and without charge, you can use all Bookalope tools at no charge and you can download a free _test version_ of your book, too. That test version is a complete conversion of your book with only one caveat: Bookalope has shuffled the letters of random words and random words within a paragraph. While this ensures an almost exact result as the _full version_ of your book, the _test version_ is only useful for inspecting the final converted book that Bookalope produces.

### There’s more

In addition to our powerful manuscript analysis and conversion tools, Bookalope offers you an intuitive and easy web interface to manage your books and book conversions, and the metadata for all your books. On top of that, it ensures you get secure and reliable billing using [Stripe](https://stripe.com/).

# Great features

We built Bookalope to make designing and converting books as easy, efficient, and fun as possible. So, here’s a list of some of Bookalope’s great features:

- **Built-in accessibility**. Often referred to as _born accessible_, working with Bookalope has everything you need to make sure that your ebooks (and even your print-ready PDFs) are accessible to impaired readers. You won’t have to worry about any of the technical details required to build accessible books—it’s built into our tools by design!
- **Built-in ebook validation**. By default, _every_ ebook that Bookalope produces runs through [EPUBCheck](https://github.com/w3c/epubcheck) and [DAISY’s Ace](https://github.com/daisy/ace/), and while we’re developing our software we always check our tests with [Flightdeck](https://www.ebookflightdeck.com/). So, you can rest assured that your ebooks meet the highest quality standards.
- **Metadata support**. Describing your book, providing additional information is important for its distribution and discoverability. Bookalope supports reading [ONIX3](https://www.editeur.org/83/Overview/) metadata and soon [MARC](https://www.loc.gov/marc/), and it ensures that the metadata of exported books is as detailed and precise as possible.
- **Automatic content generation**. You’re probably familiar with the title and copyright pages in books, and additional publisher or author information. Bookalope can automatically generate such content from your supplied metadata, and it can even inject missing pages or promotional materials.
- **External link tracking for ebooks**. Online marketing campaigns often use so-called _Urchin Tracking Module parameters_ (or [UTM parameters](https://en.wikipedia.org/wiki/UTM_parameters)) that are appended to a URL to gather data about where a visitor of a website comes from. Bookalope allows you to automatically add such tracking parameters to all external links in your ebook. That’s particularly useful if your ebook contains a publisher’s social media links or other resources, and if you’d like to learn how your readers use the external links in your ebook.
- **Check and redirect broken links**. Your book might reference external resources on the internet, some of which may have been deleted or moved, thus making them stale links in your book. Bookalope checks for these stale links and automatically replaces them, if possible, with links to an archived resource from the [Wayback Machine](http://web.archive.org/).
- **Book cover image generation**. If you don’t want to supply a cover image for your book then Bookalope can generate one for you. We developed the [cover image generator](https://github.com/mgiraldo/tenprintcover-py) based on and in collaboration with the [_Generative ebook covers_ project](https://www.nypl.org/blog/2014/09/03/generative-ebook-covers) by the NY Public Library.
- **Multi-language support**. Books are written in any language, and in addition to their primary language they may contain any number of other languages. Making sure that all books are accessible to all readers—no matter their languages and reading abilities—is an important goal of Bookalope’s.
- **Flexible content editor**. In addition to a usefully picky [content checker](content#options) Bookalope also features a paragraph [editor](content#editing-content) which allows you to not only make last-minute changes to your text, but also to manage easily and intuitively most of the semantic markup of your document.

# Notes

And lastly, we wanted to share a few general thoughts and notes about Bookalope.

### Publishing buzzwords

We live in a world of buzzwords, all vying for our attention. Some of the buzzwords used in publishing are _born accessible_, _linear_ or _single-source workflows_, _digital-first publishing_, or _XML workflows_.

At Bookalope we just want to create beautiful books. But if you’d ask about our workflow approach then we’d tell you that by design Bookalope implements all of these buzzwords. If you want to learn more about how they all work out in practice then please [watch our presentation](https://www.youtube.com/watch?v=iriRUaaLmRA) at the [2020 Digital Publishing Summit](https://www.edrlab.org/events/digital-publishing-summit-2020/).

### What if…

And finally, let’s give you a few ideas of what intelligent publishing tools _could_ do for you. For example, what would you change if the tools you’re using in your production workflow or how you design and create books could:

- fix and update your existing backlog of old, even invalid ebooks automatically?
- optimize ebook markup?
- import Word files and invalid ebooks directly into Adobe InDesign as structured and clean documents?
- build accessible, [Level AA](https://www.w3.org/WAI/WCAG21/quickref/) rated ebooks with just a few mouse-clicks and without writing a single line of code?

For a more detailed and technical exploration of this, we invite you to read our blog [Books are software, too](https://medium.com/@jens.troeger/books-are-software-too-ca28c944a61d).
