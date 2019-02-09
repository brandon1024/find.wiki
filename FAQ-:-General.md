## Contents
- Q: [What is a regular expression?](https://github.com/brandon1024/find/wiki/FAQ-:-General#q-what-is-a-regular-expression)
- Q: [How can I install the extension?](https://github.com/brandon1024/find/wiki/FAQ-:-General#q-how-can-i-install-the-extension)
- Q: [The extension keeps closing whenever I use the page scrollbars or click anything on the page.](https://github.com/brandon1024/find/wiki/FAQ-:-General#q-the-extension-keeps-closing-whenever-i-use-the-page-scrollbars-or-click-anything-on-the-page)
- Q: [I see a specific word on the page, but searching does not highlight it.](https://github.com/brandon1024/find/wiki/FAQ-:-General#q-i-see-a-specific-word-on-the-page-but-searching-does-not-highlight-it)
- Q: [The extension does not seem to work when viewing a PDF.](https://github.com/brandon1024/find/wiki/FAQ-:-General#q-the-extension-does-not-seem-to-work-when-viewing-a-pdf)
- Q: [I like being able to use `CTRL-F` to search something. Are there shortcuts for find+?](https://github.com/brandon1024/find/wiki/FAQ-:-General#q-i-like-being-able-to-use-ctrl-f-to-search-something-are-there-shortcuts-for-find)
- Q: [Does find+ modify the website source code in any way?](https://github.com/brandon1024/find/wiki/FAQ-:-General#q-does-find-modify-the-website-source-code-in-any-way)
- Q: [Is find+ compatible with browsers other than Google Chrome and Mozilla Firefox?](https://github.com/brandon1024/find/wiki/FAQ-:-General#q-is-find-compatible-with-browsers-other-than-google-chrome-and-mozilla-firefox)
- Q: [A red exclamation icon is appearing in the search field. What does this mean?](https://github.com/brandon1024/find/wiki/FAQ-%3A-General#q-a-red-exclamation-icon-is-appearing-in-the-search-field-what-does-this-mean)
- Q: [The extension icon is not showing up in Incognito Mode.](https://github.com/brandon1024/find/wiki/FAQ-%3A-General/#q-the-extension-icon-is-not-showing-up-in-incognito-mode)
- Q: [Is find+ safe to use in incognito mode?](https://github.com/brandon1024/find/wiki/FAQ-:-General#q-is-find-safe-to-use-in-incognito-mode)
- Q: [The extension doesn't seem to work in offline files.](https://github.com/brandon1024/find/wiki/FAQ-%3A-General/#q-the-extension-doesnt-seem-to-work-in-offline-files)
- Q: [Highlights aren't removed from the web page when the extension closes.](https://github.com/brandon1024/find/wiki/FAQ-%3A-General/#q-highlights-arent-removed-from-the-web-page-when-the-extension-closes)
- Q: [Is the extension able to search a page that contains text inside an iFrame?](https://github.com/brandon1024/find/wiki/FAQ-%3A-General/#q-is-the-extension-able-to-search-a-page-that-contains-text-inside-an-iframe)
- Q: [I'm interested in contributing to find+. Where do I start?](https://github.com/brandon1024/find/wiki/FAQ-:-General#q-im-interested-in-contributing-to-find-where-do-i-start)

## Q: What is a regular expression?
A regular expression (often called regex, regexp or simply, pattern) is a sequence of special characters and symbols often used to search and replace certain _patterns_ in text. It allows you to be very specific or very general about what you are looking for in a piece of text. Regular expressions are formed using a combination of a set of special metacharacters and regular characters. Characters used in a regular expression are interpreted differently depending on their context.

For instance, the regular expression `hello?` does not look for the exact substring `hello?` in a given string. The question mark symbol is a metacharacter used to describe an optional character. Thus, our example instead looks for a pattern, matching the characters `hell` optionally followed by the character `o`.

For an exhaustive list of all metacharacters supported by the find+ extension, refer to the [MDN Javascript Regular Expressions article](https://developer.mozilla.org/en/docs/Web/JavaScript/Guide/Regular_Expressions).

## Q: How can I install the extension?
The **{find+}** extension is available through the Chrome Web Store and through the Firefox Add-ons Store.

<img src="https://raw.githubusercontent.com/brandon1024/find/readme-update/.github/chrome-icon.png" width="16"/> Download the extension here: [find+ | Regex Find-in-Page Tool](https://chrome.google.com/webstore/detail/find%2B/fddffkdncgkkdjobemgbpojjeffmmofb).

<img src="https://raw.githubusercontent.com/brandon1024/find/readme-update/.github/firefox-icon.png" width="16"/> Download the extension here: [{find+} – Get this Extension for 🦊 Firefox](https://addons.mozilla.org/en-US/firefox/addon/brandon1024-find/).

<sup>Note: Although the extension is supported in Firefox, the extension was originally designed for Chrome. As such, the user interface in Firefox is not as polished and refined. For the best user experience, use this extension in Chrome.</sup>

## Q: The extension keeps closing whenever I use the page scrollbars or click anything on the page.
This is unfortunately a limitation across all chrome extensions. Clicking or selecting anything outside of the extension popup will close the extension. This is a user interface decision made by the Chrome developers. You can read more on this topic [here](https://developer.chrome.com/extensions/faq#faq-persist-popups) or [this Stack Overflow thread](http://stackoverflow.com/a/4148839).

There is currently an [issue open](https://github.com/brandon1024/find/issues/198) to restructure the extension to use an <iframe> embedded in the host page. This would allow the extension to stay open while interacting with the page.

In the meantime, a potential workaround is to right click in the extension popup, and select `inspect`. This will bring up the developer tools in a separate window, but will keep the extension open when selecting elements on a web page. As long as the developer tools window remains open, you are free to select text on the page.

Do note that closing the developer tools window will also cause the extension popup to close.

## Q: I see a specific word on the page, but searching does not highlight it.
A couple of things may be happening here. Are you sure the text you entered into the search field in the extension is a correctly formatted regular expression? Try testing the regular expression using [this tool](http://regexr.com/). If formatted incorrectly, the search may look for very different patterns in the webpage than what you are looking for. The regex may also cause an error, preventing the search from happening at all.

It is also possible that there is an iframe in the page. See [this FAQ](https://github.com/brandon1024/find/wiki/FAQ-%3A-General/#q-is-the-extension-able-to-search-a-page-that-contains-text-inside-an-iframe).

Another possibility is that the webpage is formatted in a way that we did not expect. If this is the case, we encourage you to [log an issue](https://github.com/brandon1024/find/issues) to help us find and fix this. Be sure to check out our [guidelines](https://github.com/brandon1024/find/blob/master/CONTRIBUTING.md#reporting-an-issue) on creating issues before you start.

## Q: The extension does not seem to work when viewing a PDF.
Unfortunately, find+ is not able to search a PDF. The PDF viewer in Google Chrome is quite sophisticated; unlike webpages and XML documents, PDF documents are not represented in HTML and are therefore cannot be parsed in the same way. We do not anticipate this becoming a feature in the future, so we recommend using the native `CTRL-F` instead.

## Q: I like being able to use `CTRL-F` to search something. Are there shortcuts for find+?
To open the extension popup using a keyboard shortcut, you must first assign a keyboard shortcut to the extension through the Chrome settings. You can do this by following these steps:
1. Navigate to the `Extensions` settings page in Chrome. Do this easily by typing `chrome://extensions/` in the URL navigation bar.
2. In the top left click on the ☰  menu icon, then click `Keyboard shortcuts`. This will make appear a dialog where you can modify the shortcuts for your installed extensions.
3. Locate the shortcut settings for find+. Click the input field located to the right of the label `Activate the extension`.
4. Press the combination of keys you would like to use to open the extension. Once complete, press `OK`.

Here's what we recommend for displaying the extension popup.

| Windows Shortcut  | macOS Shortcut    | Notes                                                                  |
| :---------------- | :---------------- | :--------------------------------------------------------------------- |
| CTRL-SHIFT-F      | CTRL-SHIFT-F      | Recommended: This shortcut will not have any conflicts with Chrome     |
| CTRL-F            | COMMAND-F         | This shortcut will override the native find-in-page tool               |

Several keyboard shortcuts exist directly in the extension for performing different actions. These shortcuts are built directly into the extension and are not managed through Chrome. As a result, these settings cannot be remapped. Below is a list of the current keyboard shortcuts.

| Windows Shortcut  | macOS Shortcut    | Action                                                                 |
| :---------------- | :---------------- | :--------------------------------------------------------------------- |
| ENTER             | ENTER             | Advance to the next occurrence of the regular expression in the page   |
| SHIFT-ENTER       | SHIFT-ENTER       | Return to the previous occurrence of the regular expression in the page|
| CTRL-SHIFT-ENTER  | CTRL-SHIFT-ENTER  | Follow the first highlighted link in the current occurrence focus      |
| CTRL-ALT-C        | CTRL-OPTION-C     | Copy to the clipboard the currently highlighted text on the page.      |
| CTRL-ALT-A        | CTRL-OPTION-A     | Copy to the clipboard the all highlighted text on the page.            |
| CTRL-ALT-O        | CTRL-OPTION-O     | Expand or Collapse Options Pane                                        |
| CTRL-ALT-R        | CTRL-OPTION-R     | Expand or Collapse Replace Text Pane                                   |
| CTRL-ALT-H        | CTRL-OPTION-H     | Expand or Collapse History Pane                                        |
| CTRL-ENTER or ESC | CTRL-ENTER or ESC | Close the extension popup                                              |

## Q: Does find+ modify the website source code in any way?
In short, yes. Our extension does in fact modify the source code of the webpage. We must do so in order to group text and highlight certain characters on the page. However, once the extension closes, we make an effort to ensure our markup is removed and restore the webpage to its original state. This is done by keeping a list of identifiers to each markup element we add, and unwrapping those elements on exit.

It is possible under certain circumstances for some of our markup to remain in the webpage. This might occur in dynamic webpages, where our markup is modified by the website preventing us to reference it when closing the extension. In this case, reloading the webpage will restore it.

Our modifications to the webpage source code are limited to only adding inline `span` elements to wrap pieces of text. In no situation is code injected into the webpage that could potentially modify the structure of the webpage, change styles, or programmatically click links or buttons.

## Q: Is find+ compatible with browsers other than Google Chrome and Mozilla Firefox?
At the moment, no. However, support for other browsers is coming. We hope to be able to support Opera, and possibly Safari in the future.

## Q: A red exclamation icon is appearing in the search field. What does this mean?
A red triangle exclamation icon appears in the search field could mean one of two things:
- the regular expression you entered is malformed, i.e. it cannot be parsed into a Regexp object, or
- there was an internal error.

To get more information, you can hover over the icon to get more information.

## Q: The extension icon is not showing up in Incognito Mode.
If the extension doesn't seem to be available in Incognito mode, follow these steps:
- 1. Navigate to `chrome://extensions`
- 2. Click `Details` under the {find+} extension.
- 3. Enable `Allow in Incognito`

## Q: Is find+ safe to use in incognito mode?
Yes, find+ is completely safe and does not compromise your security when used in incognito mode. Although the browser does display the warning below when the `Allow in incognito` box is selected, find+ does not track your browsing history. 

```
Warning: Google Chrome cannot prevent extensions from recording your browsing history. To disable this extension in incognito mode, unselect this option.
```

However, the extension does store history and options in your browser's local storage. By default, the extension will not store anything in the browser local storage while in incognito mode. This can be disabled through the options pane if you wish to save your history and settings even while incognito.

To enable this feature, open the extension and press `CTRL-ALT-O` or `CTRL-OPTION-O` in macOS, and enable the `Persistent Storage (incognito)` option.

## Q: The extension doesn't seem to work in offline files.
If the extension won't highlight keywords in an offline HTML or text document, follow these steps:
- 1. Navigate to `chrome://extensions`
- 2. Click `Details` under the {find+} extension.
- 3. Enable `Allow access to file URLs`.

The extension should now work as expected. If this doesn't fix the issue, try to reinstall the extension. If the issue persists, [log an issue](https://github.com/brandon1024/find/issues/new).

## Q: Highlights aren't removed from the web page when the extension closes.
If the highlights aren't removed from the web page when the extension closes, you might have the `Persistent Highlights` option enabled. To disable this feature, open the extension and press `CTRL-ALT-O` or `CTRL-OPTION-O` in macOS, and disable the `Persistent Highlights` option.

If the issue persists, reload the web page and try again.

## Q: Is the extension able to search a page that contains text inside an iFrame?
Unfortunately this is a limitation of find+. The extension is not able to search through text that appears inside an iFrame due to the [same-origin policy](https://developer.mozilla.org/en-US/docs/Web/Security/Same-origin_policy).

There is currently [an issue open](https://github.com/brandon1024/find/issues/155) that is to allow the extension to traverse <iframe>'s if they exist on the same origin.

## Q: I'm interested in contributing to find+. Where do I start?
Interested in contributing to **{find+}**? See [CONTRIBUTING](https://github.com/brandon1024/find/blob/develop/.github/CONTRIBUTING.md).

Ready for extension development? These steps will help you get started.

Before you begin, you will need to fork your own copy of the find+ repository and clone the repository to your local machine. You can do this by clicking the green `Clone or Download` button in GitHub. Copy the SSH clone link to your clipboard and clone the repository to a location on your local machine by running the following command in the terminal:

```
cd <directory you want to clone to>
git clone <clone link from clipboard>
```
<sup>Note: If you are using a Windows machine, you may need to install git [here](https://git-for-windows.github.io/).</sup>

New features and improvements should be based off the `master` branch. All other branches are under active development, which may not be stable.

To install the extension in Chrome to test your changes, navigate to `chrome://extensions`. Enabling Developer Mode will show a button to `Load Unpacked`, which you can use to navigate to the parent folder of the extension.

Before testing your changes in Firefox, you will first need to delete the Chrome manifest file `manifest.json`, and rename the firefox manifest file from `manifest_firefox.json` to `manifest.json`. Then, to install the extension in Firefox to test your changes, navigate to `about:debugging#addons`. Click `Load Temporary Add-on...` and select the `manifest.json` file.

You can also use the build tool to package the extension for you. To package the extension:
```
./build.sh -m <path to manifest> -v <new version number> -o <build location>
```

Example:
```
./build.sh -m manifest.json -v 1.4.4 -o .build
```