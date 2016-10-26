# Welcome to the Wiki!

This is where we'll post a short reference for code syntax.

# Basic HTML Syntax

## !DOCTYPE

`<!DOCTYPE html>`

This tag should be put at the top of the file. This specifies to the browser what version of HTML to use.

## HTML Tag

`<html></html>`

This tag is used to define HTML. Only put HTML in the `<html>` tag, not `<script>` or `<style>` tags.


## Script

`<script></script>`

Important attributes: `src=""`, defines what file to get the code from.

This tag defines a script embedded in the webpage. The default language is Javascript.

## Style

`<style></style>`

This tag defines a stylesheet embedded in the webpage. The default style language is Cascading Style Sheets (CSS).

## Head

`<head></head>`

In this tag you put metadata, scripts references, stylesheets, and more. Most of the code inside this won't be seen by the user.

## Body

`<body></body>`

In this tag you put elements that you want to be seen by the user. 

## Headers 1-6

`<h1></h1>`

In this tag you put header text. You can use headers 1-6 (ie. `<h1></h1>` to `<h6></h6>`), with header 6 being the smallest.

## Button

`<button></button>`

Required Attributes: `type=""`, Defines the type of button. We'll use `type="button"` for what we're doing.

Important Attributes: `onclick=""`, Defines what to do when the button is clicked. In it you put Javascript code.

A button, that if defined, will do something when clicked.

# Best Practices

-Never put `<script>` or `<style>` tags in the `<body>` tag. `<style>`tags cannot be in the `<html>` tag, either.

-Use the `<link>` tag to reference external stylesheets. We'll talk about this more later.

-`<body>` and `<head>` tags always belong inside the `<html>` tag, with the `<head>` tag first.

- Always put `<style>`, `<link>`, and `<html>` tags before `<script>` tags, for faster loading times.
