# Content

[Introduction](#introduction)  
&emsp;[Page overview](#page-overview)  
[Options](#options)  
[Your document](#your-document)  
&emsp;[Key Shortcuts](#key-shortcuts)  
&emsp;[Dragging chapters](#dragging-chapters)  
&emsp;[Fixing issues](#fixing-issues)  
&emsp;[Editing content](#editing-content)  
[Done](#done)  

# Introduction

After Bookalope has cleaned up and structured your document, it checks the entire text for spelling errors and other typographical and punctuation issues. The Content page allows you to define which issues specifically you’d like Bookalope to check, and you can browse your entire document, review problems, and fix them if you like.

This page is entirely optional and you may choose to skip to the [Convert](convert) page directly.

### Page overview

To give you a comfortable overview of your document, Bookalope has collapsed all chapters of your book to show their headings only.

<img src="img/content.jpg" width="50%" alt=""/>

Like the [Structure](structure) page, you have two sections here: [Options for content checking](#options) and [Your document](#your-document). We’ll be covering both sections in detail now.

# Options

With this section, you can choose what kind of issues you’d like Bookalope to check. By default, most of these options are deselected because some checks can take a few moments for large documents, and so we decided to make them opt-in (rather than slow down your progress through the document).

<img src="img/content-options.jpg" width="75%" alt=""/>

At the top, you can select a set of rules that Bookalope uses for your document:

- **Don’t check**: In this case, Bookalope won’t perform any content checks on your document.
- **Simple defaults**: These rules will check for multiple spaces and for spaces around punctuations, typewriter quotation marks that should be curly quotation marks, and for suspicious uses of an [ellipsis](https://en.wikipedia.org/wiki/Ellipsis).
- **Chicago Manual of Style**: In addition to the **Simple defaults** this ruleset also checks for words in all-capitals (which may be candidates for small-caps), swapped quotation marks and sentence punctuation, and suspicious uses of various hyphens and dashes. It also checks more elaborately for issues around spaces combined with other punctuation marks.

We understand that these rulesets are far from complete and may not align with the typographical rules across all countries. If you need custom rules or if you’d like to expand these existing rulesets, you can [contact us](https://bookalope.net/contact.html).

Underneath the ruleset selection, you will find more options that you can choose from:

- **Check spelling**: Provided you have selected one or more languages in your [Bookflow’s metadata](web-application#bookflow-metadata) you can have Bookalope spell-check your document. This option is disabled if you haven’t selected a language.
- **Classify other languages**: Provided you have selected one or more “other” languages in your [Bookflow’s metadata](web-application#bookflow-metadata) you can have Bookalope classify the content of your book by the languages you selected. This is an advanced accessibility feature for ebook export, and it is disabled if no other languages are selected. After you apply this option to your document, Bookalope finds words that belong to any one of the selected other languages, and marks them. If a word belongs to more than one other language, Bookalope will show you that word as an issue which you can fix.
- **Check URLs**: Stay tuned for this one…

Once you’ve selected the options for content checking, click the **Apply options** button and Bookalope will run your document through the checks you’ve selected. When done, it’ll update the document view below.

# Your document

In this section Bookalope presents the structured document to you, with all chapters collapsed to their headers. As you hover your mouse over any of the chapter headings, you’ll also see the chapter kind information.

### Key shortcuts

To navigate this page with more ease, you can press <kbd>T</kbd> to jump to the top of the page and <kbd>B</kbd> to jump to the bottom of the page; and use <kbd>E</kbd> to expand all collapsed Chapters and <kbd>C</kbd> to collapse all currently expanded Chapters.

### Dragging chapters

Every chapter on this page has a “drag handle” that you can use to rearrange the chapter order:

<img src="img/content-drag-handle.jpg" width="75%" alt=""/>

Reordering chapters is particularly useful if your book contains parts, and you’d like to move chapters around: e.g. backmatter chapters like the _Epilogue_ out of the main narrative part.

### Fixing issues

If you click on the chapter heading or the `+` icon on the far right of the collapsed title, Bookalope opens the entire chapter for you to review including all the highlighted issues  it has found.

<img src="img/content-issues.jpg" width="75%" alt=""/>

Now that your content has been structured and cleaned up, Bookalope will show you that structure using grey outlines around sections and paragraph contexts.

Bookalope also highlights the issues it has found in orange. If you click on any of them a popup window opens with more details about the selected issue. The popup window also presents you with various fixes to the issue, which you can either apply by clicking the **Fix** button, or you can ignore the issue intentionally by clicking **Ignore**. Note that ignoring a language classification issue simply ignores that word and continues to treat it as part of the book’s primary language.

### Editing content

You may decide that you’d like to edit the text of a paragraph slightly, rearrange it, or modify it in some other way. To do so, simply double-click on a paragraph:

<img src="img/content-edit.jpg" width="75%" alt=""/>

You can now edit the paragraph’s content. Hit **Enter** to commit the changes to the server, or hit **Escape** or click outside of the paragraph to abort the edit and to restore the original content of the paragraph.

# Done

When you’re done with your document and happy with its content, you can click the **Update issues and Continue** button at the bottom of the page and Bookalope will take you to the [Convert](convert) page.

If you’d like to stay on the page, but apply all fixes to your document and recheck it again, simply click the **Update issues** button.

In some cases, you may notice that the structure isn’t what you intended it to be. Just click the **Review structure** button and Bookalope will take you back to the [Structure](structure) page.
