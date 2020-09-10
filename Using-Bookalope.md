# Content

[Introduction](#introduction)  
[Getting started](#getting-started)  
[Using Bookalope](#using-bookalope)  
&emsp;[Bookflows](#bookflows)  
&emsp;[The tools](#the-tools)  
&emsp;[Recipes](recipes)  

# Introduction

Bookalope as a set of book production tools can be used in different ways. Here, we get you started with your new account and how to manage your personal information, and then we’ll dive into using the Bookalope tools in different ways: as a web app, through an extension for Adobe InDesign, and programmatically by invoking the cloud API.

# Getting started

This section is all about creating and managing your new account, and about organizing your books.

 - [Account Setup](account-setup)<br>Where we talk about creating a new account with Bookalope.
 - [Profile Management](profile-management)<br>Is all about viewing and modifying your account, billing information, and purchasing a conversion plan.
 - [Books and Bookshelves](books-and-bookshelves)<br>Details how we manage our books and organize them into shelves.

# Using Bookalope

### Bookflows

With Bookalope, everything revolves around a _Bookflow_, a conversion of a single file from start to finish. Because the same book sometimes goes through multiple iterations of editing or because over time you’d like to publish a new edition, Bookalope helps you to consolidate these multiple conversions, the Bookflows, into a single [Book](https://github.com/jenstroeger/Bookalope/wiki/books-and-bookshelves#manage-a-book-and-its-bookflows).

A Bookflow consists of several, and we’ll dive into each in great detail later. In short, though, the steps are as follows:

 1. **Upload**: Here you upload your book.
 2. **Structure**: Once uploaded, Bookalope lets you review the structure of your book and you can make adjustments if needed.
 3. **Content**: With the structure in place, you can review and optionally fix issues that Bookalope has discovered in your content.
 4. **Download**: Download your book in whichever file format you need.

You can move forward and backward through these steps at will, although once you’ve uploaded a file you can’t go back to the **Upload** step. If you’d like to convert another file, then simply create a new Bookflow.

In addition to the above steps where you can interact with a Bookflow, there are two more steps that are important to know:

 - **Processing**: This means that Bookalope is currently processing your Bookflow which means that it’s moving from one step to another. Depending on the step and the complexity of your book, processing can take just a moment or several minutes.
 - **Failed**: On some very rare occasions, a Bookflow may fail to process. If that happens, the server automatically notifies our developers who will look into the problem. Feel free to contact us if this happens, and we’ll work with you to resolve the problem.

### The tools

And now that we know about Bookflows, let’s dive into the different ways of using the Bookalope tools:

 - [Web application](web-application)<br>Using the web app is an easy, intuitive, and interactive way to work through a book conversion from start to finish.
 - [Extension for Adobe InDesign](https://github.com/jenstroeger/Bookalope-CEP)<br>Use the extension if you want quick access to a conversion without leaving InDesign. Of course, you can always interact with your conversion through the web app, too.
 - [Cloud API](https://github.com/jenstroeger/Bookalope)<br>Documentation for our open-source cloud API and wrappers in different programming languages is available on Github too. If you want to integrate the Bookalope tools into your existing production workflow, that that’s the place to go.

And now, without further ado, enjoy our Bookalope tools!

### Recipes

We’ve collected [Recipes](recipes) on how to solve certain problems or manage common tasks with using the Bookalope tools.
