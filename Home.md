[[/images/find+.png]]

Welcome to the **{find+}** wiki! Here you will find a complete specification of the extension, including the user interface components, release history, and internal API. If you have a question, it can be answered here. Just click a page to begin your journey!

## What is {find+}?
**{find+}** is a browser extension for Google Chrome with the goal of effectively replacing the _find-in-page_ [`CTRL-F`] functionality. The main purpose of the extension is to allow users the ability to search a web page using [regular expressions](https://github.com/brandon1024/find/wiki/FAQ-:-General#q-what-is-a-regular-expression).

One of our primary goals are to design the extension to look, feel, and behave much like the _find-in-page_ tool built into Chrome, while remaining robust and feature rich.

## What can it do?
At a broad level, our extension is designed to search and highlight text appearing in a browser document. This includes HTML web pages, XML documents, and plain text files.

Let's assume you're a software developer working for NASA. The codebase you are working on is massive and has thousands of unit tests. You make some changes, write some tests, and push to the remote repository. After 30 minutes, you discover that some of the tests failed in the continuous integration build. Hmm. It must have broken somewhere in the `Synchrotron` component, but you aren't sure, so you write a regular expression to find in the build history where the tests broke:
```
((FAIL)|(ERROR)).*[Ss]ynchrotron.*#test:
```
With this, you are able to seek through each synchrotron test that either failed or errored. Neat!

## How does it work?
When a web page is loaded and the extension popup is shown, the extension automatically parses through the web page source markup and builds a representation of all the text visible on the page. When you enter text in the popup search field, this representation is used to build what we call an occurrence map, representing all groups of text in the page that contain the pattern specified. The occurrence map also holds references to nodes (pieces of text) in the web page source so that it can then use sophisticated highlighter algorithm to wrap the occurrences of the pattern in the web page.

When the extension closes, the web page source markup is restored by removing all the markup the extension injected.

## Why?
There are a number of chrome extensions currently available in the chrome extension store that advertise the ability of searching a web page using a regular expression. We have found that these tools either work partially, or simply do not work at all. This project is our attempt to fix that. Our goal is simple: a robust tool that users can count on.

## Who are we?
| &nbsp;<sub>Brandon1024</sub>&nbsp; | <sub>About Me</sub> |
|-------------|:--------------------|
| [<img src="https://avatars3.githubusercontent.com/u/22732449?v=3&s=460" width="128"/>](https://github.com/brandon1024) | My name is Brandon Richardson. I am a software engineering student studying at the University of New Brunswick in Fredericton.<br/>From the time I starting coding in high school, I have developed an admiration for challenges and reward of developing robust and secure software. As someone passionate with mathematics, modeling and solving complicated problems with a blob of code really fascinates me. I have taken an interest in software architecture design, information security, and software performance.<br/><br/><sup>`Preferred languages and tools: Java, Javascript, Ruby (on Rails), C, PostgreSQL`</sup>|

| &nbsp;<sub>MichaelWalz11</sub>&nbsp; | <sub>About Me</sub> |
|---------------|:--------------------|
| [<img src="https://avatars2.githubusercontent.com/u/27076448?v=3&s=460" width="128"/>](https://github.com/MikeWalz11) | |

## Where are the pop-tarts?
Wouldn't you like to know? <img src="http://www.hrwiki.org/w/images/1/18/Poptart.PNG" width="20"/>