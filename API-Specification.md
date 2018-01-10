## Preface
The following document is a complete overview of the find+ internal API.

## Contents
- [Scripts](https://github.com/brandon1024/find/wiki/API-Specification#scripts)
- [Actions](https://github.com/brandon1024/find/wiki/API-Specification#actions)
- [Models](https://github.com/brandon1024/find/wiki/API-Specification#models)
- [Rules](https://github.com/brandon1024/find/wiki/API-Specification#rules)

## Scripts
```
`popup.js` <--> `backend.js` <-o-> `content.js`
                               |
                               o-->`highlighter.js`
```

**popup.js**: This is essentially the `controller` of our extension. It acts as the single body that deals with handling button click events, input change events, displaying the index in the popup, etc. No business logic should exist here. It exists only to pass and receive data from the background script.

**backend.js**: This is the background script of our extension. It handles all the communication between the `popup.js` and `content.js`. The background script is responsible for receiving user input cues from the popup script, and dispatching various actions. A significant job performed by the background script is to search the DOM model object for occurrences of the specified regular expression to build an occurrence map (used by the highlighter).

**content.js**: This is the content script that runs in the context of the web page (and not the extension). It is used to construct a model of the webpage's document object model, to be used by the background script for searching, and then by the highlighter for highlighting.

**highlighter.js**: The purpose of the highlighter is to highlight specific occurrences of the regular expression in the web page.

## Actions
##### An _action_ is some event--a type of interaction with the user. The following is a list of all actions.
| <sup>Sender</sup> | <sup>Recipient</sup> | <sup>Action Keyword</sup> | <sup>Payload</sup> | <sup>Description</sup> |
| :--- | :--- | :--- | :--- | :--- |
| <sup>popup.js</sup> | <sup>backend.js</sup> | <sup>update</sup> | <sup>{action: 'update', regex: 'regular expression'}</sup> | <sup>The update action issues a notice to the background script that the regular expression has been updated by the user. This occurs on any keystroke in the search field.</sup> |
| <sup>popup.js</sup> | <sup>backend.js</sup> | <sup>next</sup> | <sup>{action: 'next'}</sup> | <sup>The next action notifies the background script to seek the focused occurrence highlight forward.</sup> |
| <sup>popup.js</sup> | <sup>backend.js</sup> | <sup>previous</sup> | <sup>{action: 'previous'}</sup> | <sup>The next action notifies the background script to seek the focused occurrence highlight backward.</sup> |
| <sup>backend.js</sup> | <sup>popup.js</sup> | <sup>index_update</sup> | <sup>{action: 'index_update', index: viewableIndex, total: regexOccurrenceMap.length}</sup> | <sup>The index_update action notifies the extension popup script that the highlighter focus was changed. This is used by the popup script to update the extension occurrence index.</sup> |
| <sup>backend.js</sup> | <sup>popup.js</sup> | <sup>empty_regex</sup> | <sup>{action: 'empty_regex'}</sup> | <sup>The empty_regex action notifies the extension popup script that an empty string was received as regex. This is used to reset the UI elements in the extension popup.</sup> |
| <sup>backend.js | <sup>popup.js</sup> | <sup>invalid_regex</sup> | <sup>{action: "invalid_regex", error: e.message}</sup> | <sup>Similar to the empty_regex action, this action notifies the extension popup script that the regular expression entered by the user was invalid and threw an error. This is used to reset the UI elements in the extension popup.</sup> |
| <sup>backend.js | <sup>content.js</sup> | <sup>init</sup> | <sup>{action: 'init'}</sup> | <sup>The init action notifies the content script to construct a DOM model object and send back to the background script.</sup> |
| <sup>backend.js | <sup>content.js</sup> | <sup>update</sup> | <sup>{action: 'update'}</sup> | <sup>The update action has no effect on the content script. A simple success: true flag is returned to the background script.</sup> |
| <sup>backend.js</sup> | <sup>content.js</sup> | <sup>restore</sup> | <sup>{action: 'restore', uuids: uuids}</sup>                                                              | <sup>The restore action is used to remove injected markup from the webpage to restore it to its previous state. The uuid field is an array of uuids pointing to elements created with the DOM model object.</sup> |
| <sup>backend.js</sup> | <sup>highlighter.js</sup> | <sup>highlight_update</sup>   | <sup>{action: 'highlight_update', occurrenceMap: regexOccurrenceMap, index: index, regex: regex}</sup>    | <sup>The highlight_update action is used to notify the highlighter script that the regular expression has been changed by the user. All highlights are removed from the page, and the  new highlights are created.</sup> |
| <sup>backend.js</sup> | <sup>highlighter.js</sup> | <sup>highlight_seek</sup> | <sup>{action: 'highlight_seek', occurrenceMap: regexOccurrenceMap, index: index, regex: regex}</sup> | <sup>The highlight_seek action is used to move the highlight focus to a given occurrence in the page.</sup> |
| <sup>backend.js</sup> | <sup>highlighter.js</sup> | <sup>highlight_restore</sup> | <sup>{action: 'highlight_restore'}</sup> | <sup>The highlight_restore action is used to remove all highlighting markup from the page.</sup> |

## Models
Implementing a robust solution to highlighting occurrences of a regex in a page is not a simple task. Web pages have vastly varying DOMs, and thus have vastly varying content structures. There are several factors that come into play when dealing with text on a page. How are text boundaries defined? How are whitespaces handled? How is text grouped together? How do we highlight text that is split over multiple elements?

There are no simple answers to these questions. Parsing the DOM into something useful will require a rather complex set of algorithms.

Lets tackle each aspect one at a time.

### Text Grouping
The positioning of text that appears in a web page is determined by its ancestor elements. There are two determining types of elements that dictate how text is grouped together. These types are: _inline_ and _block_ elements.

Text nodes that exist in an inline element will appear inline with the elements that are siblings to it. For example:
```
text node
<span>inline element1</span><a>inline element 2</a>
text node<b>inline element3</b>
```
will render to
```
text node inline element1inline element 2 text nodeinline element3
```

Text nodes that exist in a block element will appear as a block. All nodes that are children to the block element will be grouped together. Nested block elements effectively split the elements into more groups.

```
<div>
      text node
     <span>inline element1</span>text node
     <div>
            subgroup
     </div>
</div>
```
will render to
```
text node inline element1text node
subgroup
```

The following is a list of all inline elements. Block elements are all elements that do not appear in this list:

|  |  |  |  |  |  |
| :---: | :---: | :---: | :---: | :---: | :---: |
| a | b | big | i | small | tt |
| abbr | acronym | cite | code | dfn | em |
| kbd | strong | samp | time | var | bdo |
| br | img | map | object | q | script |
| span | sub | sup | button | input | label |
| select | textarea |  |  |  |  |

### Building Representation of DOM
As mentioned in the scripts section, the background script is essentially the main script where all the logic behind the application lives. However, the background script does not run in the context of the web page. This poses a problem. How is the background script going to parse through the DOM to find text to match the regex against? 

The solution is to build a model of the DOM in the content script, and send it to the background script through the Message API. The purpose of the model object is to build a list of text groups that a regex can be matched against, but also include some identifiers to the actual nodes in the DOM that will be used when highlighting.  Thus, the content script's only tasks are to group text nodes, inject UUIDs into the DOM that point to those nodes, format the text in the text nodes according to the whitespace rules (see below), and then send the information back to the background script.

This is what the object will look like:
For this HTML:
```
<html>
     <!-- Should ignore comments -->
     <p>This is some text in a paragragh</p>
     <p>Some text<span>with nested elements</span></p>
     <div>
          <p>With formatting</p>
          <table>
               <tr>
                    <td>some text in a table!</td>
                    <td>some more text in a table!</td>
               </tr>
          </table>
          <a href="">a link</a>
     </div>
</html>
```
The model object will have this format:
```
{ 0: { group: [ {groupIndex: 0, text: "This is some text in a paragraph", elementUUID: "..." } ] },
  1: { group: [ {groupIndex: 0, text: "Some text", elementUUID: "..." }, {groupIndex: 1, text: "with nested elements", elementUUID: "..." } ] },
  2: { group: [ {groupIndex: 0, text: "with formatting", elementUUID: "..." } ] },
  3: { group: [ {groupIndex: 0, text: "some text in a table!", elementUUID: "..." } ] },
  4: { group: [ {groupIndex: 0, text: "some more text in a table!", elementUUID: "..." } ] },
  5: { group: [ {groupIndex: 0, text: "a link", elementUUID: "..." } ] } }
```

### Building Occurrence Map
Once the DOM model object is received from the content script, we need to try to match the regular expression against it. The DOM model object is still a bit raw, meaning it still requires further processing until this is possible. Our goal is to create an object that represents all occurrences of the regex in the DOM.

To do this, we will create a new object, called an occurrence map, that will have all the information needed by the highlighter. Using the DOM model object, in each text group, all text nodes are combined into a single string, and the regex is matched against it. If the match returns true, an entry in the occurrence map is created. If a regex matches multiple times in the string, the `count` field is used to represent how many occurrences of the regex. The entry also has a list of all the UUIDs in that text group.

Using our previous example and the model object constructed from it, and assuming we are looking for the pattern `text`, the occurrence map object should have the following format:
```
{ 0: { text: "This is some text in a paragraph", uuids: ["..."], count: 1},
  1: { text: "Some text with nested elements", uuids: ["...", "..."], count: 1},
  2: { text: "some text in a table!", uuids: ["..."], count: 1},
  3: { text: "some more text in a table!", uuids: ["..."], count: 1},
  occurrenceIndexMap: { 0: { groupIndex: 0, subIndex: 0 }, 1: { groupIndex: 1, subIndex: 0 }, 2: { groupIndex: 2, subIndex: 0 }, 3: { groupIndex: 3, subIndex: 0 }, }, length: 4, groups: 4 }
```

So, text nodes in a text group are collapsed into a single string. The UUIDs associated to those text nodes are put into an array. The regex is matched against it, and the match count is kept. Every matched text group has an entry in the occurrence map. The `occurrenceMapIndex` field maps the global occurrence indices to individual groups (useful when there are multiple matches in a single text group). There should be as many entries in `occurrenceIndexMap` as the number that appears in the popup as the total number of occurrences. The `length` field is the total number of occurrences. The `groups` field is the number of text groups matched (useful when iterating over the occurrence groups).

### Highlight Text Spread Over Multiple Elements
Suppose we have the following:
```
<div>
     some text
     <span style="blah">that has style</span>
</div>
```

To highlight `some text that`, we need to wrap the next nodes (or portions of text nodes) with our markup. So the above example with `some text that` highlighted will appear as follows:

```
<div>
     <span style="highlight">some text</span>
     <span style="blah"><span style="highlight">that</span> has style</span>
</div>
```

When highlighting matches of a regular expression, we will need to do the following:
- Create two static identifiers. One will be for yellow highlights, one will be for orange highlights.
- Inject CSS into the web page, with two class styles. One style for the yellow highlight class, and the other for the orange highlight class.
- Build a set of objects that will be used to match the regex against text spread over multiple nodes using text group UUIDs. This constitutes the `occurrenceMap` and any other data needed such as the regex literal or highlight options.
- Following the rules of whitespaces (see below), attempt to match the regex to the text nodes.
- For every match, wrap the matched text in a `<span>` element. Assign to the class attribute the static identifier for yellow highlights, and also an occurrence identifier. This identifier will have the format `find-ext-occr#`. This will be used to easily find occurrences later on.
- To highlight a specific occurrence in a darker color, use the identifier class to find the current index and remove the orange highlight class. Then find the new index and add the orange highlight class.

## Rules
### Text Boundary Rules
A text boundary is the beginning and the end positions of a single block of text. Due to the nature of HTML inline elements, the text boundaries can extend over multiple text nodes, as seen in _Text Grouping_.

For the most part, determining and tracking text node boundaries is pretty straightforward. In essence, text boundaries are determined by block elements. The purpose of block elements are to split up the document into chunks. They appear on a new line and take up the entire space of their parent element. As such, a text boundary occurs at the start or end of a new block. For example, consider a text node at an element depth of 3. If the node that precedes the text node is a block element, then the text node has a boundary at the opening of that element. In the example below, node boundaries are represented by the pipe `|` symbol.

```
...
 <div>
      |text node
      |<div>
           |block element
      |</div>
 </div>
...
```

To track node boundaries when creating the DOM model object, it is necessary to keep a record of the previous tree node depth. In the above example, moving from a depth of 3 into a block element with a depth of 4 signals that a text boundary has been reached. The depth is also needed to track a decrease in node depth. The TreeWalker is implemented such that closing element tags are not returned, making it difficult to track node boundaries on closing block elements. In the previous example, a boundary exists between the text `block element` and the next closing `</div>` tag, but the closing tag is never returned from the TreeWalker. Therefore, not only is it necessary to track the previous node depth, but it is also necessary to track the depths of all ancestor block elements. This is done in the form of a stack.

The `<br/>` element is special case, because it is considered an inline level element even though it behaves like a block level element. This extension treats the `<br/>` element as a block element.

### Filtered Node Rules
A small subset of elements should not be considered at all when building the DOM model object. Currently there are three elements appearing in a document body that are skipped by the TreeWalker: `noscript`, `script`, and `style`. These elements are filtered using a filter function.

Furthermore, some elements are styled such that they are not visible in the web page. These elements, and their children, should not be considered when creating the DOM model object, because any highlights added to text nodes within these hidden elements will not be made visible to the user.

### Whitespace Rules
Whitespace appears everywhere in the DOM. Text nodes that contain only whitespace and carriage return characters--used for formatting the raw html source--exist everywhere, making it difficult filter out whitespace that is visible on the page.

When parsing the DOM to build the DOM model object, the TreeWalker makes use of a filter function that determines which nodes to skip. The function works by checking if 1) the text contains any non-whitespace characters, and 2) if the text nodes contains only a single whitespace. In both these cases, the nodes are accepted and processed.

Text nodes require further processing after they are accepted into the DOM model object. All groups of whitespace characters in text nodes appear as a single whitespace character when displayed by the web page. This is how the browser displays HTML. So, text like:
<pre>|     test          test test|</pre>
will appear as
<pre>| test test test|</pre>

There is, however, an exception to this rule, and this is with the `<pre>` element. The `pre` element is used for preformatted text. Text appearing in a pre element, or any element with the style `whitespace: pre` will appear exactly as written in the web page.

Another important rule involves text nodes that are sibling to closing block element tags. All leading whitespace characters in such a text node will be collapsed and removed. As an example, `...</span>   text! ...` will render as `... text!`, but  `...</div>   text! ...` will render as `text!` on a new line.

Similarly, trailing whitespaces in text nodes that are boundary with a closing tag will be collapsed and removed. So, `...text!   </div>` will render as `...text!` with no trailing whitespaces.