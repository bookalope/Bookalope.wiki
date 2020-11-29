Hello! Welcome to Bookalope. This manual will guide you through the basics of using Bookalope for your ebook conversion, print book design projects, and it points you to the more technical documentation of integrating the Bookalope tools into your existing publishing workflow.

Let’s jump right in and walk through [a complete example of a book conversion](complete-example)! That’ll give you a sense for how the Bookalope tools work, although we’ll only scratch the surface during this brief tutorial.

After that, you probably want to dive deeper. You can start at the [Introduction](introduction) with a quick run-down on what Bookalope is and how it works, or skip ahead to [Using Bookalope](using-bookalope) if you’ve got that part covered. The [Glossary](glossary) is your go-to section for key terms and definitions if you’re feeling a bit stuck, and don’t forget to check out the [Youtube channel](https://www.youtube.com/channel/UCCxR_k6G06qEAj3IjZ9AcoQ) for visual backup! If you’re unsure about something then just head down to [Frequently Asked Questions](https://bookalope.net/support.html#faq) so you can get back on track again. And finally, if you need a little more information or want to send your feedback, scroll to [Contact Info](https://bookalope.net/contact.html) for email and social media links.

# Table of Contents

You can jump into our manual here and make your way down through the different topics, or use the navigation menu to the right (or at the bottom) for a complete overview.

 - [A complete example](complete-example)<br>To give you a sense of how the Bookalope tools work, here’s a complete example of a book conversion.
 - [Introduction](introduction)<br>An overview of and introduction to Bookalope.
 - [Using Bookalope](using-bookalope)<br>This is where the magic happens, and we’ll dive into all the details here.
 - [Pricing](https://bookalope.net/pricing.html)<br>Different users have different pricing needs. We strive to accommodate yours with our three different pricing tiers. This page gives you more information about these three tiers.
 - [Frequently Asked Questions](https://bookalope.net/support.html#faq)<br>Want to know more about Bookalope? Then read our answers to your top questions.
 - [Glossary](glossary)<br>You can find detailed explanations of Bookalope’s terminology in our glossary.
 - [Contact Info](https://bookalope.net/contact.html)<br>If you have questions, suggestions, or concerns then let us know!

# Great features

We built Bookalope to make working with book conversions and design as easy, efficient, and fun as possible. So, here’s a list of some of Bookalope’s great features:

- **Built-in accessibility**. Often referred to as _born accessible_, working with Bookalope has everything you need to make sure that your ebooks (and even your print-ready PDFs) are accessible to impaired readers. You won’t have to worry about any of the technical details required to build accessible books—it’s built into our tools by design!
- **Built-in ebook validation**. By default, _every_ ebook that Bookalope produces runs through [EPUBCheck](https://github.com/w3c/epubcheck) and [DAISY’s Ace](https://github.com/daisy/ace/), and while we’re developing our software we always check our tests with [Flightdeck](https://www.ebookflightdeck.com/). So, you can rest assured that your ebooks meet the highest quality standards.
- **Metadata support**. Describing your book, providing additional information is important for its distribution and discoverability. Bookalope supports reading [ONIX3](https://www.editeur.org/83/Overview/) metadata, and soon [MARC](https://www.loc.gov/marc/), too. And from that metadata Bookalope can automatically generate a any number of content pages you may want to add to your book.
- **Automatic content generation**. You’re probably familiar with the title and copyright pages in books, and additional publisher or author information. Bookalope can generate this content from your supplied metadata, and it can even automatically inject missing pages or promotional materials.
- **Check and redirect broken links**. Your book might reference external resources on the internet, some of which may have been deleted or moved thus making them stale links in your book. Bookalope checks for these stale links and automatically replaces them, if possible, with links to an archived resource from the [Wayback Machine](http://web.archive.org/).
- **Book cover image generation**. If you don’t want to supply a cover image for your book then Bookalope can generate one for you. We developed the [cover image generator](https://github.com/mgiraldo/tenprintcover-py) based on and in collaboration with the [_Generative ebook covers_ project](https://www.nypl.org/blog/2014/09/03/generative-ebook-covers) by the NY Public Library.
- **Multi-language support**. Books are written in any language, and in addition to their primary language they may contain any number of other languages. Making sure that all books are accessible to all readers—no matter their languages—is an important goal of Bookalope’s.
- **Flexible content editor**. In addition to a usefully picky [content checker](content#options) Bookalope also features a paragraph [editor](content#editing-content) which allows you to not only make last-minute changes to your text, but also to manage easily and intuitively most of the semantic markup of your document.
