# Content

[Introduction](#introduction)  
&emsp;[Page overview](#page-overview)  
[Options](#options)  
[Your document](#your-document)  
&emsp;[Key Shortcuts](#key-shortcuts)  
&emsp;[Dragging chapters](#dragging-chapters)  
&emsp;[Document overview](#document-overview)  
&emsp;[Highlighted content](#highlighted-content)  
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

### Document overview

If you click on the chapter heading or the `+` icon on the far right of the collapsed title, Bookalope opens the entire chapter for you to review:

<img src="img/content-overview.jpg" width="75%" alt=""/>

Now that your content has been structured and cleaned up, Bookalope will show you that structure using grey outlines around sections and paragraph contexts. This helps you orient yourself better within the cleaned-up and structured content of your book. And while Bookalope has chosen a default styling to present that content in a web browser, the styling you see here is not the final styling for your book!

### Highlighted content

You will notice that Bookalope has highlighted various text portions using different background colors:

- Orange are issues that Bookalope found when it checked the content of your books. Depending on the options you selected [above](#options), this includes spelling errors (i.e. a word wasn’t found in the dictionary) and a number of typographical details.<br><img src="img/content-inline-issue.jpg" width="75%" alt=""/>
- Page numbers are highlighted in a dimmed red.<br><img src="img/content-inline-pagebreak.jpg" width="75%" alt=""/>
- Text notes are highlighted with a light blue background. These notes are either footnotes or endnotes, depending on the options you chose when you export your book on the [Convert](convert) page; for now, these are just simple textual notes.<br><img src="img/content-inline-notes.jpg" width="75%" alt=""/>
- If you’ve selected one or more secondary language(s) then text in a secondary language is highlighted in a subtle purple. If Bookalope wasn’t able to assign a language to any particular word then such a conflict becomes an orange issue; that can happen if a word like “color” is valid in e.g. English and Italian, or “also” is valid in German and English.<br><img src="img/content-inline-language.jpg" width="75%" alt=""/>
- Finally, a [link or URL](https://en.wikipedia.org/wiki/URL) shows as blue text and it underlines as you hover your mouse over it, much like you’d expect it on a real website.<br><img src="img/content-inline-link.jpg" width="75%" alt=""/>

So, this is how Bookalope presents the larger structure of your book and the inner structure of paragraphs. If you hover your mouse over any of these highlighted elements — issues, links, text in a secondary language — then Bookalope shows a tooltip with more information.

### Editing content

Bookalope wasn’t designed to be a fully featured text editor, but we do want to fix the occasional issue and often times we want to make smaller tweaks and adjustments to the text content of our book.

For that purpose, Bookalope offers a simple paragraph editor. Just click on any heading or paragraph to start editing:

<img src="img/content-edit.jpg" width="75%" alt=""/>

You can move the cursor around within the paragraph, and edit content at will. Whenever you click outside of the edited paragraph or skip to the next one (see below) then Bookalope writes your edits to the server. This takes only a moment, though.

As you move the cursor into inner paragraph elements like emphasized text, notes, and others you will notice a _Cursor Toolbox_ popping up right above your cursor. Currently, that toolbox contains only a single button: an **Eraser** that removes the element’s markup (e.g. the “emphasized”) from the text.

A few more things you can do:

- Hit <kbd>Enter</kbd> anywhere in a paragraph to split the paragraph into two. If you hit <kbd>Enter</kbd> at the beginning/end of the current paragraph then Bookalope inserts a new and empty paragraph before/after the current one. Note that the new paragraph inherits the features of the current one, i.e. if you split a list item you will insert a new list item; if you split a simple paragraph you will insert another simple paragraph; and so on. Note also that you _can’t_ split headings!
- Hit <kbd>Shift</kbd> + <kbd>Enter</kbd> to insert a line break.
- To merge two neighboring paragraphs, you can move the cursor to the very start of a paragraph and hit the <kbd>Backspace</kbd> key to merge it with its previous neighbor, or move the cursor to the very end of a paragraph and hit the <kbd>Delete</kbd> key to merge the next neighbor with the current paragraph.
- You can move from one editable paragraph to the next by using the cursor <kbd>Down</kbd> and <kbd>Up</kbd> keys.

Using text selections, however, we can do _much_ more with our paragraph text! Try it out: double-click on a word or select a text portion with your mouse or press the <kbd>Shift</kbd> key while moving the text cursor to create a text selection. The _Selection Toolbox_ pops open and it contains a bunch of very useful buttons:

<img src="img/content-edit-selection-toolbox.jpg" width="75%" alt=""/>

The purpose of these buttons is to _add_ markup into the text (essentially giving you something to remove using the **Eraser** button from the _Cursor Toolbox_). From left to right, the buttons do the following:

- Add a **Strong Emphasis** to the selected text; and
- Add a normal **Emphasis** to the selected text.
- Turn the selected text into a **Note** which, when converting your book, can be exported as a footnote or an endnote.
- Add **Language** markup to the selected text. This option is only available if you’ve selected one or more secondary languages for this Bookflow. (Take a look at our [_Managing multiple languages_ recipe](recipes#managing-multiple-languages) for more details.)

There is one button that shows only if you’ve selected _numbers only_, and that button marks up that selected number as a **Page Break** relating to the print book’s page:

<img src="img/content-edit-selection-toolbox-pagebreak.jpg" width="75%" alt=""/>

Alas, the toolbox shows only for selections that can be wrapped safely into markup. For example, if you were to select text that partially covers a link then no toolbox shows because Bookalope won’t allow you to break apart the link’s markup.

Furthermore, buttons within the toolbox depend on the selected text. For example, if you’ve selected text inside of a note then the **Note** button won’t be available.

# Done

When you’re done with your document and happy with its content, you can click the **Update issues and Continue** button at the bottom of the page and Bookalope will take you to the [Convert](convert) page.

If you’d like to stay on the page, but apply all fixes to your document and recheck it again, simply click the **Update issues** button.

In some cases, you may notice that the structure isn’t what you intended it to be. Just click the **Review structure** button and Bookalope will take you back to the [Structure](structure) page.
