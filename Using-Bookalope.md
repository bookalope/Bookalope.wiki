# Content

[Introduction](#introduction)  
[Getting started](#getting-started)  
[Using Bookalope](#using-bookalope)  
&emsp;[Bookflows](#bookflows)  
&emsp;[The tools](#the-tools)  
&emsp;[Recipes](recipes)  

# Introduction

As a set of book production tools, Bookalope can be used in different ways. Here, we get your new account started and show you how to manage your personal information. We’ll then dive into using Bookalope’s tools in different ways: as a web app, through an extension for Adobe InDesign, and programmatically by invoking the cloud API.

# Getting started

This section covers creating and managing your new account, and organizing your books.

 - [Account Setup](account-setup)<br>Where we talk about creating a new account with Bookalope.
 - [Profile Management](profile-management)<br>Is all about viewing and modifying your account, billing information, and purchasing a conversion plan.
 - [Books and Bookshelves](books-and-bookshelves)<br>Details how we manage our books and organize them into shelves.

# Using Bookalope

### Bookflows

With Bookalope, everything revolves around a _Bookflow_: the conversion of a single file from start to finish. As the same book can sometimes go through multiple iterations of editing, or over time you decide to publish a new edition, Bookalope helps you to consolidate these multiple conversions (the Bookflows) into a single [Book](https://github.com/jenstroeger/Bookalope/wiki/books-and-bookshelves#manage-a-book-and-its-bookflows).

A Bookflow consists of several steps that closely reflect Bookalope’s core principle of [working with content _separately_ from the content’s presentation](introduction#content-and-presentation). We’ll explore these steps in detail later; in short, they are as follows:

 1. **Upload**: Here, you upload your book.
 2. **Structure**: Once uploaded, Bookalope lets you review the structure of your book and you can make adjustments if needed.
 3. **Content**: With the structure in place, you can now review and optionally fix issues that Bookalope discovered in your content.
 4. **Convert**: Download your book in whichever file format you need.

You can move forward and backward through these steps at will, although once you’ve uploaded a file you can’t go back to the **Upload** step. If you’d like to convert another file, simply create a new Bookflow.

In addition to these steps above which let you interact with a Bookflow, two more steps are important to know:

 - **Processing**: This indicates that Bookalope is currently processing your Bookflow which means that it’s moving from one step to another. Depending on the step and the complexity of your book, processing can take just a moment or several minutes.
 - **Failed**: On rare occasions, a Bookflow may fail to process. If that happens, the server automatically notifies our developers who will look into the problem. Feel free to contact us if this happens: we’ll work with you to resolve the problem.

### The tools

Now that we know about Bookflows, let’s dive into the different ways of using the Bookalope tools to navigate our Bookflows:

 - [Web application](web-application)<br>Using the web application is an easy, intuitive, and interactive way to work through a book conversion from start to finish.
 - [Extension for Adobe InDesign](https://github.com/jenstroeger/Bookalope-CEP)<br>Use the extension if you want quick access to a conversion without leaving InDesign. Of course, you can always interact with your conversion through the web application, too.
 - [Cloud API](https://github.com/jenstroeger/Bookalope)<br>Documentation for our open-source cloud API and wrappers in different programming languages is available on Github too. If you want to integrate the Bookalope tools into your existing production workflow, this is the place to go.

And now, without further ado, enjoy our Bookalope tools!

### Recipes

We’ve collected [Recipes](recipes) for solving certain problems or managing common tasks with using the Bookalope tools.
