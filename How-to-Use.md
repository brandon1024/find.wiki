## NOTICE: THIS PAGE IS INCOMPLETE.

## Preface
The purpose of this wiki article is to provide a full description of the extension which will help new users become familiar with all the functions and features the extension is able to offer.

## Contents:
- [User Interface](https://github.com/brandon1024/find/wiki/How-to-Use/user-interface)
- [Options](https://github.com/brandon1024/find/wiki/How-to-Use/options)
- [Capabilities](https://github.com/brandon1024/find/wiki/How-to-Use/capabilities)
- [Limitations](https://github.com/brandon1024/find/wiki/How-to-Use/limitations)

## User Interface
The find+ extension was designed such that the user interface is intuitive and simple to use. It was modeled to look identical to the native find-in-page tool, making it easy to replace the native tool entirely.

The standard interface features a search input field, information section, and three buttons.

### Performing a search
To perform a search, simply input a valid regular expression literal in the search bar. The extension will highlight occurrences on the page with each change to the input field. You should NOT input the JavaScript RegExp object literal notation (e.g. use `ab+c` instead of `/ab+c/g`).

When you reopen the extension, the search field will automatically be populated with your last search query.

### Seeking to next or previous occurrence
You may use the up and down control buttons to seek to the next or previous occurrence of the regex. This will move the orange highlight to the next occurrence in yellow, and automatically scroll to it. You may also use the built-in keyboard shortcuts: `ENTER` to seek to next occurrence and `SHIFT-ENTER` to seek to the previous occurrence.

These options are only available if the search field contains text and the text is a valid regular expression literal according to the ECMAScript 2015 (6th Edition, ECMA-262) specification.

### Closing the extension
To close the extension:
- Click the `X` button in the extension popup
- Click the find+ extension popup icon (browser action icon)
- Click anywhere on the web page
- Press `CTRL-ENTER` or `ESC`

### Information section
<img src="https://raw.githubusercontent.com/brandon1024/find/master/resources/exclamation.svg" width="128" height="128" align="right"/>
<img src="https://raw.githubusercontent.com/brandon1024/find/master/resources/question-circle.svg" width="128" height="128" align="right"/>

The information section is located between the search field and the control buttons. Here, the current occurrence index and the total number of occurrences are shown.

You may also see the following icons. They are used to provide additional information. Hovering over the icon will display a tooltip message. The red exlamation icon indicates some sort of error, while the question mark icon indicates a general notice.

## Options

## Capabilities

## Limitations