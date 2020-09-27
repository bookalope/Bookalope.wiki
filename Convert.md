# Content

[Introduction](#introduction)
&emsp;[Test version and full version](#test-version-and-full-version)
&emsp;[Page overview](#page-overview)
[Managing plans](#managing-plans)
[Converting your book](#converting-your-book)
&emsp;[Conversion options](#conversion-options)
&emsp;[Download](#download)
[Done](#done)

# Introduction

You’ve made it to the final page of your document conversion! There’s not much left to do now other than selecting the file format that you’d like to download and have Bookalope build your final files.

### Test version and full version

By default, you can use all of the Bookalope tools for free and you can download a _test version_ of your book for free, too. That test version is a complete conversion of your book with one caveat: Bookalope has shuffled the letters of random words and random words within a paragraph. While this ensures an almost exact result as the _full version_ of your book, the _test version_ is only useful for inspecting the final converted book that Bookalope produces.

In order to purchase the full version of your converted book, you need to assign a [Plan](profile-management/#plans) to this Bookflow. You can do that either on the [Books overview page](books-and-bookshelves/#books) or you can follow the instructions at the top of this page.

### Page overview

Bookalope offers multiple output formats to choose from, and for each a number of options. By default, the various file format sections are collapsed.

<img src="img/convert.jpg" width="50%" alt=""/>

Just like on the other pages, you have a small `+` icon next to the format name which you can use to open and collapse any of the file format sections.

# Managing plans

We’ve discussed the [_test version_ and the _full version_](#test-version-and-full-version) of your book above, and clarified that you’ll have to assign a plan to this Bookflow if you’d like to download the full version. We’ve also talked about billing and plans in our [Profile section](profile-management), so for now, we’re assuming that you’re familiar with these, too.

Depending on your billing and plan setup, Bookalope will show you different banners at the top of this page that guide you through purchasing a plan and assigning it to this Bookflow. If you haven’t set up billing yet, then you’ll see the following note:

<img src="img/convert-no-billing.jpg" width="75%" alt=""/>

You can follow the link in the banner which will take you to your [Profile](profile-management) page. If you’ve already set up your billing information but haven’t purchased a plan yet, you’ll see the following note:

<img src="img/convert-no-plan.jpg" width="75%" alt=""/>

Here, too, just follow the link in the banner. Once you’ve purchased a plan, you need to assign it to this Bookflow:

<img src="img/convert-assign-plan.jpg" width="75%" alt=""/>

Once again, click the link in the banner. This will pop open a window where you can select a plan and assign it to this Bookflow:

<img src="img/convert-with-plan.jpg" width="75%" alt=""/>

You can always change the plan that you’ve assigned to a Bookflow by following the link in the banner:

<img src="img/convert-change-plan.jpg" width="75%" alt=""/>

# Converting your book

Bookalope supports a number of different export file formats, notably ebooks, Adobe InDesign, and print-ready PDF. It also supports a variety of XML flavors that integrate into existing workflows; if you’d like to add one that works better for your particular setup, [contact us](https://bookalope.net/contact.html) to discuss this customization further.

Whatever format is covered by your plan, converting your document always follows the same steps. Click the `+` icon or file format that you’d like to use to pop open the appropriate conversion section that always looks like this:

<img src="img/convert-file-format.jpg" width="75%" alt=""/>

On the left side, you will find a select box where you can choose a visual design for your book. Because Bookalope has cleaned up and structured your document already, applying styles yields a well-designed and consistent looking book. If you export an ebook then Bookalope makes sure that it meets the highest industry standards by running [EPUBCheck](https://github.com/w3c/epubcheck) and [DAISY’s Ace](https://github.com/daisy/ace/).

### Conversion options

Depending on the plan that you’ve assigned to this Bookflow and depending on the file format you chose, Bookalope offers various conversion options.

**Generate missing content from metadata**. Traditionally, books have a cover page, a half-title and a title page, a copyright page, a TOC, and so forth. Given the correct [metadata](web-application#metadata) for your book, Bookalope can generate such content automatically from the metadata. Even better, if you have publisher specific marketing content or would like to add a customized menu into your e/book, then you can do so using this option. Please [contact us](https://bookalope.net/contact.html) to set up this feature and the customized content for your account.

**Exporting notes**. Bookalope manages text notes for you, and upon exporting your book you can choose whether you’d like those notes transformed into footnotes or endnotes. Footnotes are automatically enumerated across the whole book, whereas endnotes restart enumerating with every chapter. Furthermore, Bookalope will look for an “Endnote” chapter to consolidate your notes, and if no such chapter exists in your book it will create one for you.

**Generate placable InDesign Story only**. If you export an InDesign document, you have a choice between converting your document into a styled and designed document, or an unstyled but structured Story file that you can place into your own InDesign documents.

### Download

After you’ve selected the conversion options, click the **Convert full version** button. It’ll change into a disabled **Converting…** button first while Bookalope is busy building your book:

<img src="img/convert-converting.jpg" width="75%" alt=""/>

Once it’s done, Bookalope will make the file available for you to download:

<img src="img/convert-download.jpg" width="75%" alt=""/>

You can download your converted book now. We sometimes add new features to the Bookalope server in which case you’d probably want to delete your current file and convert it again, and that’s what the **Delete** button is for.

# Done

At the bottom of the page is a **Review content** button which will take you back to the [Content](content) page, and from there you can go further back to the [Structure](structure) page. This allows you to move forth and back through your book conversion steps and continuously make adjustments to it—until the final book looks perfect to you.

And that’s it! Congratulations, you’ve successfully converted your book 🎉
