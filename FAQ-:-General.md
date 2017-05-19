## Contents
- Q: [What is a regular expression?](https://github.com/brandon1024/find/wiki/FAQ-:-General#q-what-is-a-regular-expression)
- Q: [I see a specific word on the page, but searching does not highlight it.](https://github.com/brandon1024/find/wiki/FAQ-:-General#q-i-see-a-specific-word-on-the-page-but-searching-does-not-highlight-it)
- Q: [I like being able to use `CTRL-F` to search something. Are there shortcuts for find+?](https://github.com/brandon1024/find/wiki/FAQ-:-General#q-i-like-being-able-to-use-ctrl-f-to-search-something-are-there-shortcuts-for-find)
- Q: [Does find+ modify the website source code in any way?](https://github.com/brandon1024/find/wiki/FAQ-:-General#q-does-find-modify-the-website-source-code-in-any-way)

## Q: What is a regular expression?
A regular expression (often called regex, regexp or simply, pattern) is a sequence of special characters and symbols often used to search and replace certain _patterns_ in text. It allows you to be very specific or very general about what you are looking for in a piece of text. Regular expressions are formed using a combination of a set of special metacharacters and regular characters. Characters used in a regular expression are interpreted differently depending on their context.

For instance, the regular expression `hello?` does not look for the exact substring `hello?` in a given string. The question mark symbol is a metacharacter used to describe an optional character. Thus, our example instead looks for a pattern, matching the characters `hell` optionally followed by the character `o`.

For an exhaustive list of all metacharacters supported by the find+ extension, refer to the [MDN Javascript Regular Expressions article](https://developer.mozilla.org/en/docs/Web/JavaScript/Guide/Regular_Expressions).

## Q: I see a specific word on the page, but searching does not highlight it.
Two things may be happening here. Are you sure the text you entered into the search field in the extension is a correctly formatted regular expression? Try testing the regular expression using [this tool](http://regexr.com/). If formatted incorrectly, the search may look for very different patterns in the webpage than what you are looking for. The regex may also cause an error, preventing the search from happening at all.

Another possibility is that the webpage is formatted in a way that we did not expect. If this is the case, we encourage you to [log an issue](https://github.com/brandon1024/find/issues) to help us find and fix this. Be sure to check out our [guidelines](https://github.com/brandon1024/find/blob/master/CONTRIBUTING.md#reporting-an-issue) on creating issues before you start.

## Q: I like being able to use `CTRL-F` to search something. Are there shortcuts for find+?
Yes, find+ has a number of useful keyboard shortcuts. Below is a list of all supported keyboard shortcuts:

| Keyboard Shortcut | Action                                                                  |
| :----------------- | :--------------------------------------------------------------------- |
| CTRL-SHIFT-F      | Open the extension popup and select text in the search-field            |
| ENTER             | Advance to the next occurrence of the regular expression in the page    |
| SHIFT-ENTER       | Return to the previous occurrence of the regular expression in the page |
| CTRL-ENTER        | Close the extension popup                                               |

If you would like to use `CTRL-F` instead to replace the native find-in-page tool entirely, you may also change the keyboard shortcut used to open the extension by following these steps:
1. Navigate to the `Extensions` settings page in Chrome. Do this easily by typing `chrome://extensions/` in the URL navigation bar.
2. In the bottom right of the extensions list, click `Keyboard shortcuts`. This will make appear a dialog where you can modify the shortcuts for your installed extensions.
3. Locate the shortcut settings for find+. Click the input field located to the right of the label `Activate the extension`.
4. Press the combination of keys you would like to use to open the extension. Once complete, press `OK`.

## Q: Does find+ modify the website source code in any way?
In short, yes. Our extension does in fact modify the source code of the webpage. We must do so in order to group text and highlight certain characters on the page. However, once the extension closes, all of our markup is removed and the webpage is restored to its original state. This is done by keeping a list of identifiers to each markup element we add, and unwrapping those elements on exit.

It is possible under certain circumstances for some of our markup to remain in the webpage. This might occur in dynamic webpages, where our markup is modified by the website preventing us to reference it when closing the extension. In this case, reloading the webpage will restore it.

Our modifications to the webpage's source code are limited to only adding inline `span` elements to wrap pieces of text. In no situation is code injected into the webpage that could potentially modify the structure of the webpage, change styles, or programmatically click links or buttons.