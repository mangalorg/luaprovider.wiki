# aes

 AES encryption and decryption.

## decrypt


```lua
function aes.decrypt(key: string, value: string)
  -> decrypted: string
```

 Decrypts a string using AES.

@*param* `key` — The key to use for decryption.

@*param* `value` — The string to decrypt.

@*return* `decrypted` — The decrypted string.

## encrypt


```lua
function aes.encrypt(key: string, value: string)
  -> encrypted: string
```

 Encrypts a string using AES.

@*param* `key` — The key to use for encryption.

@*param* `value` — The string to encrypt.

@*return* `encrypted` — The encrypted string.


---

# base64

 Base64 encoding and decoding.

## decode


```lua
function base64.decode(value: string, encoding?: userdata)
  -> decoded: string
```

 Decodes a base64 string.

@*param* `value` — The base64 string to decode.

@*param* `encoding` — The encoding to use. Defaults to `std_encoding`.

@*return* `decoded` — The decoded string.

## encode


```lua
function base64.encode(value: string, encoding?: userdata)
  -> encoded: string
```

 Encodes a string to base64.

@*param* `value` — The string to encode.

@*param* `encoding` — The encoding to use. Defaults to `std_encoding`.

@*return* `encoded` — The encoded string.

## raw_std_encoding


```lua
userdata
```

The standard raw, unpadded base64 encoding, as defined in RFC 4648.

## raw_url_encoding


```lua
userdata
```

The alternate raw, unpadded base64 encoding defined in RFC 4648. It is typically used in URLs and file names.

## std_encoding


```lua
userdata
```

The standard base64 encoding, as defined in RFC 4648.

## url_encoding


```lua
userdata
```

The alternate base64 encoding defined in RFC 4648. It is typically used in URLs and file names.


---

# base64_encoding


```lua
userdata
```


---

# crypto

 Various cryptographic functions.

## aes


```lua
aes
```

AES encryption and decryption.

## md5


```lua
md5
```

MD5 cryptographic hash function.

## sha1


```lua
sha1
```

SHA1 cryptographic hash function.

## sha256


```lua
sha256
```

SHA256 cryptographic hash function.

## sha512


```lua
sha512
```

SHA-512 cryptographic hash function.


---

# encoding


## base64


```lua
base64
```

Base64 encoding and decoding.

## json


```lua
json
```

Provides functions for encoding and decoding JSON.


---

# headless

 Headless browser

## browser


```lua
function headless.browser()
  -> browser: headless_browser
```

 Creates a new headless browser

@*return* `browser` — headless browser instance


---

# headless_browser


## page


```lua
(method) headless_browser:page(url: string)
  -> page: headless_page
```

 Visit the page

@*param* `url` — url of the page to visit


---

# headless_element


## click


```lua
(method) headless_element:click()
```

## html


```lua
(method) headless_element:html()
  -> html: string
```

## input


```lua
(method) headless_element:input(text: string)
```


---

# headless_page


## element


```lua
(method) headless_page:element(selector: string)
  -> element: headless_element
```

 Get HTML element by CSS selector

@*param* `selector` — CSS selector for the element

@*return* `element` — HTML element

## html


```lua
(method) headless_page:html()
  -> html: string
```

## navigate


```lua
(method) headless_page:navigate(url: string)
```


@*param* `url` — URL to navigate


---

# html

 This library provides functions for parsing HTML and querying it using CSS selectors. It is based on [goquery](https://github.com/PuerkitoBio/goquery).

## parse


```lua
function html.parse(html: string)
  -> document: html_document
```

 Parses the given HTML and returns a selection containing the root element.

@*param* `html` — The HTML to parse.

@*return* `document` — The document object.


---

# html_document

 Document represents an HTML document to be manipulated. Unlike jQuery, which is loaded as part of a DOM document, and thus acts upon its containing document, GoQuery doesn't know which HTML document to act upon. So it needs to be told, and that's what the document class is for. It holds the root document node to manipulate, and can make selections on this document.

## find


```lua
(method) html_document:find(selector: string)
  -> selection: html_selection
```

 Finds all elements that match the selector string. It returns a new selection object with the matched elements.

@*param* `selector` — The CSS selector to use to find the elements.

@*return* `selection` — A selection object.

## html


```lua
(method) html_document:html()
  -> html: string
```

 Gets the HTML contents of the first element in the set of matched elements. It includes text and comment nodes.

@*return* `html` — The HTML contents of the first element in the set of matched elements.

## markdown


```lua
(method) html_document:markdown()
  -> markdown: string
```

 Converts the document to Markdown. Can be used to show the contents of a document in info page

@*return* `markdown` — The Markdown representation of the document.

## selection


```lua
(method) html_document:selection()
  -> selection: html_selection
```

 Converts document to a selection object.

@*return* `selection` — A selection object.

## simplified


```lua
(method) html_document:simplified()
  -> html: html_document
```

 Gets the readable part of the document (simplified view). Similar to reader mode in browsers.

@*return* `html` — The simplified document


---

# html_selection


## add


```lua
(method) html_selection:add(selector: string)
  -> selection: html_selection
```

 Add adds the selector string's matching nodes to those in the current selection and returns a new selection object. The selector string is run in the context of the document of the current selection object.

@*param* `selector` — The CSS selector to use to find the elements.

@*return* `selection` — A selection object.

## add_back


```lua
(method) html_selection:add_back(selection: html_selection)
  -> selection: html_selection
```

 Adds the specified Selection object's nodes to those in the current selection and returns a new Selection object.

@*param* `selection` — A selection object.

@*return* `selection` — A selection object.

## add_class


```lua
(method) html_selection:add_class(class: string)
```

 Adds the specified class(es) to each of the set of matched elements.

@*param* `class` — One or more class names to be added to the class attribute of each matched element.

## add_selection


```lua
(method) html_selection:add_selection(selection: html_selection)
  -> selection: html_selection
```

 Adds the specified selection object's nodes to those in the current selection and returns a new selection object.

@*param* `selection` — A selection object.

@*return* `selection` — A selection object.

## attr


```lua
(method) html_selection:attr(name: string)
  -> value: string
  2. ok: boolean
```

 Returns the value of the given attribute of the first element in the selection.

@*param* `name` — The name of the attribute to get.

@*return* `value` — The value of the attribute, or nil if the attribute is not present.

@*return* `ok` — Whether the attribute was present.

## attr_or


```lua
(method) html_selection:attr_or(name: string, default: string)
  -> value: string
```

 Returns the value of the given attribute of the first element in the selection, or a default value if the attribute is not present.

@*param* `name` — The name of the attribute to get.

@*param* `default` — The default value to return if the attribute is not present.

@*return* `value` — The value of the attribute, or the default value if the attribute is absent.

## children


```lua
(method) html_selection:children()
  -> selection: html_selection
```

 Gets all direct child elements of each element in the Selection. It returns a new selection object containing the matched elements.

@*return* `selection` — A selection object.

## closest


```lua
(method) html_selection:closest(selector: string)
  -> selection: html_selection
```

 Gets the first element that matches the selector by testing the element itself and traversing up through its ancestors in the DOM tree.

@*param* `selector` — The CSS selector to use to find the elements.

@*return* `selection` — A selection object.

## contents


```lua
(method) html_selection:contents()
  -> selection: html_selection
```

 Contents gets the children of each element in the selection, including text and comment nodes. It returns a new selection object containing these elements

@*return* `selection` — A selection object.

## each


```lua
(method) html_selection:each(fn: fun(selection: html_selection, index: number))
```

 Iterates over all elements in the selection, calling the given function for each one.

@*param* `fn` — The function to call for each element.

## eq


```lua
(method) html_selection:eq(index: number)
  -> selection: html_selection
```

 Reduces the set of matched elements to the one at the specified index. If a negative index is given, it counts backwards starting at the end of the set. It returns a new Selection object, and an empty Selection object if the index is invalid.

@*param* `index` — The index of the element to select.

@*return* `selection` — A selection object.

## filter


```lua
(method) html_selection:filter(selector: string)
  -> selection: html_selection
```

 Filter reduces the set of matched elements to those that match the selector string. It returns a new Selection object for this subset of matching elements.

@*param* `selector` — The CSS selector to use to find the elements.

@*return* `selection` — A selection object.

## find


```lua
(method) html_selection:find(selector: string)
  -> selection: html_selection
```

 Finds all elements matching the given selector.

@*param* `selector` — The CSS selector to use to find the elements.

@*return* `selection` — A selection object.

## find_selection


```lua
(method) html_selection:find_selection(selection: html_selection)
  -> selection: html_selection
```

 gets the descendants of each element in the current selection, filtered by a selection. It returns a new selection object containing these matched elements.

@*param* `selection` — A selection object.

@*return* `selection` — A selection object.

## first


```lua
(method) html_selection:first()
  -> selection: html_selection
```

 Reduces the set of matched elements to the first in the set. It returns a new selection object, and an empty selection object if the the selection is empty.

@*return* `selection` — A selection object.

## has_class


```lua
(method) html_selection:has_class(class: string)
  -> ok: boolean
```

 determines whether any of the matched elements are assigned the given class.

@*param* `class` — The class to check for.

@*return* `ok` — Whether any of the matched elements have the given class.

## html


```lua
(method) html_selection:html()
  -> html: string
```

 Returns the HTML contents of the first element in the selection.

@*return* `html` — Gets the HTML contents of the first element in the set of matched elements. It includes text and comment nodes.

## is


```lua
(method) html_selection:is(selector: string)
  -> ok: boolean
```

 Checks the current matched set of elements against a selector and returns true if at least one of these elements matches.

@*param* `selector` — The CSS selector to use to find the elements.

@*return* `ok` — Whether any of the matched elements match the selector.

## last


```lua
(method) html_selection:last()
  -> selection: html_selection
```

 Reduces the set of matched elements to the last in the set. It returns a new selection object, and an empty selection object if the the selection is empty.

@*return* `selection` — A selection object.

## length


```lua
(method) html_selection:length()
  -> n: number
```

 Returns the number of elements in the selection.

@*return* `n` — The number of elements in the selection.

## map


```lua
(method) html_selection:map(fn: fun(selection: html_selection, index: number):any)
  -> results: any[]
```

 Iterates over a selection, executing a function for each matched element. The function's return value is added to the returned table.

@*param* `fn` — The function to execute for each element. It receives the index of the element in the selection and the element as arguments.

@*return* `results` — A table containing the return values of the function for each element.

## markdown


```lua
(method) html_selection:markdown()
  -> markdown: string
```

 Converts the selection to Markdown. Can be used to show the contents of a selection in info page

@*return* `markdown` — The Markdown representation of the selection.

## next


```lua
(method) html_selection:next()
  -> selection: html_selection
```

 Gets the immediately following sibling of each element in the set of matched elements, optionally filtered by a selector. It returns a new Selection object containing the matched elements.

@*return* `selection` — A selection object.

## next_all


```lua
(method) html_selection:next_all()
```

 Gets all the following siblings of each element in the Selection. It returns a new Selection object containing the matched elements.

## next_until


```lua
(method) html_selection:next_until(selector: string)
  -> selection: html_selection
```

 gets all following siblings of each element up to but not including the element matched by the selector. It returns a new Selection object containing the matched elements.

@*param* `selector` — The CSS selector to use to find the elements.

@*return* `selection` — A selection object.

## parent


```lua
(method) html_selection:parent()
  -> selection: html_selection
```

 Gets the parent of each element in the Selection. It returns a new Selection object containing the matched elements.

@*return* `selection` — A selection object.

## parents


```lua
(method) html_selection:parents()
  -> selection: html_selection
```

 Gets the ancestors of each element in the current Selection. It returns a new Selection object with the matched elements.

@*return* `selection` — A selection object.

## parents_until


```lua
(method) html_selection:parents_until(selector: string)
  -> selection: html_selection
```

 Gets the ancestors of each element in the current Selection, up to but not including the element matched by the selector. It returns a new Selection object with the matched elements.

@*param* `selector` — The CSS selector to use to find the elements.

@*return* `selection` — A selection object.

## prev


```lua
(method) html_selection:prev()
  -> selection: html_selection
```

 Gets the immediately preceding sibling of each element in the Selection. It returns a new selection object containing the matched elements.

@*return* `selection` — A selection object.

## prev_all


```lua
(method) html_selection:prev_all()
  -> selection: html_selection
```

 Gets all the preceding siblings of each element in the Selection. It returns a new selection object containing the matched elements.

@*return* `selection` — A selection object.

## prev_until


```lua
(method) html_selection:prev_until(selector: string)
  -> selection: html_selection
```

 Gets all preceding siblings of each element up to but not including the element matched by the selector. It returns a new selection object containing the matched elements.

@*param* `selector` — The CSS selector to use to find the elements.

@*return* `selection` — A selection object.

## remove


```lua
(method) html_selection:remove(selector: string)
  -> selection: html_selection
```

 Removes elements from the selection that match the selector string. It returns a new selection object with the matching elements removed.

@*param* `selector` — The CSS selector to use to find the elements.

@*return* `selection` — A selection object.

## remove_class


```lua
(method) html_selection:remove_class(class: string)
```

 Removes the given class(es) from each element in the set of matched elements. Multiple class names can be specified, separated by a space or via multiple arguments. If no class name is provided, all classes are removed.

@*param* `class` — The class to remove. If not provided, all classes are removed.

## siblings


```lua
(method) html_selection:siblings()
  -> selection: html_selection
```

 Gets all sibling elements of each element in the Selection. It returns a new selection object containing the matched elements.

@*return* `selection` — A selection object.

## simplified


```lua
(method) html_selection:simplified()
  -> selection: html_selection
```

 Gets the readable part of the selection (simplified view). Similar to reader mode in browsers.

@*return* `selection` — A selection object.

## slice


```lua
(method) html_selection:slice(start: number, finish: number)
  -> selection: html_selection
```

 Returns a selection containing a subset of the elements in the original selection. It returns a new selection object with the matched elements.

@*param* `start` — The index of the first element to include in the new selection.

@*param* `finish` — The index of the first element to exclude from the new selection.

@*return* `selection` — A selection object.

## terminate


```lua
(method) html_selection:terminate()
  -> selection: html_selection
```

 Ends the most recent filtering operation in the current chain and returns the set of matched elements to its previous state.

@*return* `selection` — A selection object.

## text


```lua
(method) html_selection:text()
  -> text: string
```

 Returns the text contents of the first element in the selection.

@*return* `text` — The text contents of the first element in the selection.

## toggle_class


```lua
(method) html_selection:toggle_class(class: string)
```

 Adds or removes the given class(es) for each element in the set of matched elements. Multiple class names can be specified, separated by a space or via multiple arguments.

@*param* `class` — The class to toggle.


---

# http

 Package http provides HTTP client implementations. Make HTTP (or HTTPS) requests

## METHOD_CONNECT


```lua
string
```

CONNECT HTTP Method

## METHOD_DELETE


```lua
string
```

DELETE HTTP Method

## METHOD_GET


```lua
string
```

GET HTTP Method

## METHOD_HEAD


```lua
string
```

HEAD HTTP Method

## METHOD_PATCH


```lua
string
```

PATCH HTTP Method

## METHOD_POST


```lua
string
```

POST HTTP Method

## METHOD_PUT


```lua
string
```

PUT HTTP Method

## STATUS_OK


```lua
number
```

Returned if the request was successful

## request


```lua
function http.request(method: 'CONNECT'|'DELETE'|'GET'|'HEAD'|'PATCH'...(+2), url: string, body?: string)
  -> request: http_request
```

 Create a new HTTP request

@*param* `method` — HTTP method

@*param* `url` — URL

@*param* `body` — Request body

@*return* `request` — Request

```lua
method:
    | 'GET'
    | 'HEAD'
    | 'POST'
    | 'PUT'
    | 'PATCH'
    | 'DELETE'
    | 'CONNECT'
```


---

# http_request

 HTTP Request

## content_length


```lua
(method) http_request:content_length(length?: number)
  -> length: number?
```

 Get or set request content length

@*param* `length` — Content length

@*return* `length` — Content length

## cookie


```lua
(method) http_request:cookie(key: string, value?: string)
  -> value: string?
```

 Get or set request cookie

@*param* `key` — Cookie key

@*param* `value` — Cookie value

@*return* `value` — Cookie value

## header


```lua
(method) http_request:header(key: string, value?: string)
  -> value: string?
```

 Get or set request header

@*param* `key` — Header key

@*param* `value` — Header value

@*return* `value` — Header value

## send


```lua
(method) http_request:send()
  -> response: http_response
```

 Perform request

@*return* `response` — Response


---

# http_response

 HTTP Response

## body


```lua
(method) http_response:body()
  -> body: string
```

 Get response body

@*return* `body` — Body

## content_length


```lua
(method) http_response:content_length()
  -> length: number
```

 Get response content length

@*return* `length` — Content length

## cookies


```lua
(method) http_response:cookies()
  -> cookies: { name: string, value: string }[]
```

 Get response cookies. Returns a list of cookies.

@*return* `cookies` — Cookies

## header


```lua
(method) http_response:header(key: string)
  -> value: string
```

 Get response header

@*param* `key` — Header key

@*return* `value` — Header value

## status


```lua
(method) http_response:status()
  -> status: number
```

 Get response status

@*return* `status` — Status


---

# js

 JavaScript execution.

## vm


```lua
function js.vm()
  -> vm: js_vm
```

 Creates a new JavaScript virtual machine.

@*return* `vm` — The new JavaScript virtual machine.


---

# js_vm

 A JavaScript virtual machine. This is used to execute JavaScript code.

## get


```lua
(method) js_vm:get(name: string)
  -> value: js_vm_value
```

 Gets the value of the given property on the global object.

@*param* `name` — The name of the property.

@*return* `value` — The value of the property.

## run


```lua
(method) js_vm:run(code: string)
  -> value: js_vm_value
```

 Runs the given JavaScript code.

@*param* `code` — The JavaScript code to run.

@*return* `value` — The value returned by the code.

## set


```lua
(method) js_vm:set(name: string, value: any)
```

 Sets the value of the given property on the global object. It will convert the given Lua value to a JavaScript value.

@*param* `name` — The name of the property.

@*param* `value` — The value to set.


---

# js_vm_value

 A value returned from a JavaScript VM.

## export


```lua
(method) js_vm_value:export()
  -> value: any
```

 Exports the value to a Lua value.

@*return* `value` — The exported value.

## is_boolean


```lua
(method) js_vm_value:is_boolean()
  -> ok: boolean
```

 Returns whether the value is a boolean.

@*return* `ok` — Whether the value is a boolean.

## is_function


```lua
(method) js_vm_value:is_function()
  -> ok: boolean
```

 Returns whether the value is a function.

@*return* `ok` — Whether the value is a function.

## is_nan


```lua
(method) js_vm_value:is_nan()
  -> ok: boolean
```

 Returns whether the value is NaN.

@*return* `ok` — Whether the value is NaN.

## is_null


```lua
(method) js_vm_value:is_null()
  -> ok: boolean
```

 Returns whether the value is null.

@*return* `ok` — Whether the value is null.

## is_number


```lua
(method) js_vm_value:is_number()
  -> ok: boolean
```

 Returns whether the value is a number.

@*return* `ok` — Whether the value is a number.

## is_object


```lua
(method) js_vm_value:is_object()
  -> ok: boolean
```

 Returns whether the value is an object.

@*return* `ok` — Whether the value is an object.

## is_string


```lua
(method) js_vm_value:is_string()
  -> ok: boolean
```

 Returns whether the value is a string.

@*return* `ok` — Whether the value is a string.

## is_undefined


```lua
(method) js_vm_value:is_undefined()
  -> ok: boolean
```

 Returns whether the value is undefined.

@*return* `ok` — Whether the value is undefined.

## to_string


```lua
(method) js_vm_value:to_string()
  -> string: string
```

 Converts the value to a string.

@*return* `string` — The string representation of the value.


---

# json

 Provides functions for encoding and decoding JSON.

## decode


```lua
function json.decode(json: string)
  -> value: any
```

 Decodes a JSON string into a Lua value.

@*param* `json` — The JSON string to decode.

@*return* `value` — The decoded value.

## encode


```lua
function json.encode(value: any)
  -> json: string
```

 Encodes a Lua value into a JSON string.

@*param* `value` — The value to encode.

@*return* `json` — The encoded JSON string.


---

# levenshtein

 Levenshtein distance algorithm

## distance


```lua
function levenshtein.distance(s1: string, s2: string)
  -> distance: number
```

 Compute Levenshtein distance between two strings

@*return* `distance` — Levenshtein distance between s1 and s2


---

# md5

 MD5 cryptographic hash function.

## sum


```lua
function md5.sum(value: string)
  -> hash: string
```

 Returns the MD5 hash of the given string.

@*param* `value` — The string to hash.

@*return* `hash` — The MD5 hash of the given string.


---

# re

 Compiled regular expression

## find_submatch


```lua
(method) re:find_submatch(text: string)
  -> matches: table
```

 Returns a slice of strings holding the text of the leftmost match of the regular
 expression in s and the matches, if any, of its subexpressions. A return value of empty table indicates no match.

@*param* `text` — A string to search in

@*return* `matches` — Found matches

## groups


```lua
(method) re:groups(text: string)
  -> groups: table
```

 Returns a table of all capture groups.

@*param* `text` — The text to split

@*return* `groups` — A table of all capture groups

## match


```lua
(method) re:match(text: string)
  -> matched: table
```

 Reports whether the string s contains any match of the regular expression.

@*param* `text` — A string to search in

@*return* `matched` — Whether the string s contains any match of the regular expression.

## replace_all


```lua
(method) re:replace_all(text: string, replacement: string)
  -> replaced: string
```

 Returns a copy of text, replacing matches of the regexp with the replacement string.
 Inside replacement, $ signs are interpreted as in expand, so for instance $1 represents the text of the first submatch.

@*param* `text` — A string to replace matches in

@*param* `replacement` — A string to replace matches with

@*return* `replaced` — The result of the replacement

## replace_all_func


```lua
(method) re:replace_all_func(text: string, replacer: fun(match: string):string)
  -> replaced: string
```

 Returns a copy of text, replacing matches of the regexp with the replacement function.

@*param* `text` — A string to replace matches in

@*param* `replacer` — A function to replace matches with

@*return* `replaced` — The result of the replacement

## split


```lua
(method) re:split(text: string)
  -> parts: table
```

 Splits the given text into a table of strings.

@*param* `text` — The text to split

@*return* `parts` — The result of the split


---

# regexp

 A regular expression library.

## compile


```lua
function regexp.compile(pattern: string)
  -> regexp: re
```

 Compiles the given pattern into a regular expression.

@*param* `pattern` — The pattern to compile

@*return* `regexp` — The compiled regular expression

## match


```lua
function regexp.match(pattern: string, text: string)
  -> matched: table
```

 Matches the given pattern against the given text.

@*param* `pattern` — The pattern to match

@*param* `text` — The text to match against

@*return* `matched` — A table of all matches

## urls_relaxed


```lua
userdata
```

Matches all the urls it can find.

## urls_strict


```lua
userdata
```

Only matches urls with a scheme to avoid false positives.


---

# sdk

 Contains various utilities for making HTTP requests, working with JSON, HTML, and more.

## crypto


```lua
crypto
```

Various cryptographic functions.

## encoding


```lua
encoding
```


## headless


```lua
headless
```

Headless browser

## html


```lua
html
```

This library provides functions for parsing HTML and querying it using CSS selectors. It is based on [goquery](https://github.com/PuerkitoBio/goquery).

## http


```lua
http
```

Package http provides HTTP client implementations. Make HTTP (or HTTPS) requests

## js


```lua
js
```

JavaScript execution.

## levenshtein


```lua
levenshtein
```

Levenshtein distance algorithm

## regexp


```lua
regexp
```

A regular expression library.

## strings


```lua
strings
```

Simple functions to manipulate UTF-8 encoded strings.

## time


```lua
time
```

Time library

## urls


```lua
urls
```

URLs is a library for working with URLs.

## util


```lua
util
```

Functional helpers


---

# sha1

 SHA1 cryptographic hash function.

## sum


```lua
function sha1.sum(value: string)
  -> hash: string
```

 Returns the SHA1 hash of the given string.

@*param* `value` — The string to hash.

@*return* `hash` — The SHA1 hash of the given string.


---

# sha256

 SHA256 cryptographic hash function.

## sum


```lua
function sha256.sum(value: string)
  -> hash: string
```

 Returns the SHA256 hash of the given string.

@*param* `value` — The string to hash.

@*return* `hash` — The SHA256 hash of the given string.


---

# sha512

 SHA-512 cryptographic hash function.

## sum


```lua
function sha512.sum(value: string)
  -> hash: string
```

 Returns the SHA-512 hash of the given string.

@*param* `value` — The string to hash.

@*return* `hash` — The SHA-512 hash of the given string.


---

# strings

 Simple functions to manipulate UTF-8 encoded strings.

## contains


```lua
function strings.contains(s: string, substr: string)
  -> ok: boolean
```

 Returns true if the string s contains substr.

@*param* `s` — The string to check.

@*param* `substr` — The substring to check for.

@*return* `ok` — True if the string contains the substring.

## contains_any


```lua
function strings.contains_any(s: string, chars: string)
  -> ok: boolean
```

 Returns true if the string s contains any of the runes in chars.
 If chars is the empty string, contains_any returns false.

@*param* `s` — The string to check.

@*param* `chars` — The characters to check for.

@*return* `ok` — True if the string contains any of the characters.

## count


```lua
function strings.count(s: string, substr: string)
  -> n: number
```

 Returns the number of non-overlapping instances of substr in s.

@*param* `s` — The string to check.

@*param* `substr` — The substring to check for.

@*return* `n` — The number of non-overlapping instances of substr in s.

## count_any


```lua
function strings.count_any(s: string, chars: string)
  -> n: number
```

 Returns the number of non-overlapping instances of any of the runes in chars in s.

@*param* `s` — The string to check.

@*param* `chars` — The characters to check for.

@*return* `n` — The number of non-overlapping instances of any of the runes in chars in s.

## duplicate


```lua
function strings.duplicate(s: string, count: number)
  -> s: string
```

 Returns a new string consisting of count copies of the string s. If count is zero or negative, returns the empty string.

@*param* `s` — The string to repeat.

@*param* `count` — The number of times to repeat the string.

@*return* `s` — A new string consisting of count copies of the string s.

## equal_fold


```lua
function strings.equal_fold(s: string, t: string)
  -> ok: boolean
```

 Returns true if the strings s and t, interpreted as UTF-8 strings, are equal under Unicode case-folding.

@*param* `s` — The first string to check.

@*param* `t` — The second string to check.

@*return* `ok` — True if the strings are equal under Unicode case-folding.

## has_prefix


```lua
function strings.has_prefix(s: string, prefix: string)
  -> ok: boolean
```

 Returns true if the string s begins with prefix.

@*param* `s` — The string to check.

@*param* `prefix` — The prefix to check for.

@*return* `ok` — True if the string has the prefix.

## has_suffix


```lua
function strings.has_suffix(s: string, suffix: string)
  -> ok: boolean
```

 Returns true if the string s ends with suffix.

@*param* `s` — The string to check.

@*param* `suffix` — The suffix to check for.

@*return* `ok` — True if the string has the suffix.

## index


```lua
function strings.index(s: string, substr: string)
  -> i: number
```

 Returns the index of the first instance of substr in s, or -1 if substr is not present in s.

@*param* `s` — The string to check.

@*param* `substr` — The substring to check for.

@*return* `i` — The index of the first instance of substr in s, or -1 if substr is not present in s.

## index_any


```lua
function strings.index_any(s: string, chars: string)
  -> i: number
```

 Returns the index of the first instance of any of the runes in chars in s, or -1 if none of the runes in chars are present in s.

@*param* `s` — The string to check.

@*param* `chars` — The characters to check for.

@*return* `i` — The index of the first instance of any of the runes in chars in s, or -1 if none of the runes in chars are present in s.

## last_index


```lua
function strings.last_index(s: string, substr: string)
  -> i: number
```

 Returns the index of the last instance of substr in s, or -1 if substr is not present in s.

@*param* `s` — The string to check.

@*param* `substr` — The substring to check for.

@*return* `i` — The index of the last instance of substr in s, or -1 if substr is not present in s.

## last_index_any


```lua
function strings.last_index_any(s: string, chars: string)
  -> i: number
```

 Returns the index of the last instance of any of the runes in chars in s, or -1 if none of the runes in chars are present in s.

@*param* `s` — The string to check.

@*param* `chars` — The characters to check for.

@*return* `i` — The index of the last instance of any of the runes in chars in s, or -1 if none of the runes in chars are present in s.

## replace


```lua
function strings.replace(s: string, old: string, new: string, n: number)
  -> new: string
```

 Replaces the first n instances of old with new in s.

@*param* `s` — The string to replace in.

@*param* `old` — The string to replace.

@*param* `new` — The string to replace with.

@*param* `n` — The number of instances to replace.

@*return* `new` — The new string.

## replace_all


```lua
function strings.replace_all(s: string, old: string, new: string)
  -> new: string
```

 Replaces all instances of old with new in s.

@*param* `s` — The string to replace in.

@*param* `old` — The string to replace.

@*param* `new` — The string to replace with.

@*return* `new` — The new string.

## split


```lua
function strings.split(s: string, sep: string)
  -> table: table
```

 Splits s around each instance of sep and returns a table of the substrings between those instances.

@*param* `s` — The string to split.

@*param* `sep` — The string to split around.

@*return* `table` — A table of the substrings between each instance of sep.

## title


```lua
function strings.title(s: string)
  -> s: string
```

 Returns a copy of the string s with all Unicode letters that begin words mapped to their title case.

@*param* `s` — The string to convert.

@*return* `s` — A copy of the string s with all Unicode letters that begin words mapped to their title case.

## to_lower


```lua
function strings.to_lower(s: string)
  -> new: string
```

 Returns a copy of the string s with all Unicode letters mapped to their lower case.

@*param* `s` — The string to convert.

@*return* `new` — The new string.

## to_upper


```lua
function strings.to_upper(s: string)
  -> new: string
```

 Returns a copy of the string s with all Unicode letters mapped to their upper case.

@*param* `s` — The string to convert.

@*return* `new` — The new string.

## trim


```lua
function strings.trim(s: string, cutset: string)
  -> new: string
```

 Returns a copy of the string s with all leading and trailing Unicode code points contained in cutset removed.

@*param* `s` — The string to trim.

@*param* `cutset` — The set of Unicode code points to remove.

@*return* `new` — The new string.

## trim_left


```lua
function strings.trim_left(s: string, cutset: string)
  -> new: string
```

 Returns a copy of the string s with all leading Unicode code points contained in cutset removed.

@*param* `s` — The string to trim.

@*param* `cutset` — The set of Unicode code points to remove.

@*return* `new` — The new string.

## trim_prefix


```lua
function strings.trim_prefix(s: string, prefix: string)
  -> new: string
```

 Returns a copy of the string s without the provided leading prefix string. If s doesn't start with prefix, s is returned unchanged.

@*param* `s` — The string to trim.

@*param* `prefix` — The prefix to remove.

@*return* `new` — The new string.

## trim_right


```lua
function strings.trim_right(s: string, cutset: string)
  -> new: string
```

 Returns a copy of the string s with all trailing Unicode code points contained in cutset removed.

@*param* `s` — The string to trim.

@*param* `cutset` — The set of Unicode code points to remove.

@*return* `new` — The new string.

## trim_space


```lua
function strings.trim_space(s: string)
  -> new: string
```

 Returns a copy of the string s with all leading and trailing white space removed, as defined by Unicode.

@*param* `s` — The string to trim.

@*return* `new` — The new string.

## trim_suffix


```lua
function strings.trim_suffix(s: string, suffix: string)
  -> new: string
```

 Returns a copy of the string s without the provided trailing suffix string. If s doesn't end with suffix, s is returned unchanged.

@*param* `s` — The string to trim.

@*param* `suffix` — The suffix to remove.

@*return* `new` — The new string.


---

# time

 Time library

## hour


```lua
number
```

Duration constant. 60 * minute

## microsecond


```lua
number
```

Duration constant. 1000 * nanosecond

## millisecond


```lua
number
```

Duration constant. 1000 * microsecond

## minute


```lua
number
```

Duration constant. 60 * second

## nanosecond


```lua
number
```

Duration constant

## second


```lua
number
```

Duration constant. 1000 * millisecond

## sleep


```lua
function time.sleep(duration: number)
```

 Sleep for the given duration


---

# urls

 URLs is a library for working with URLs.

## parse


```lua
function urls.parse(raw_url: string)
  -> url: urls_url
```

 Parses URL

@*param* `raw_url` — URL string to parse

@*return* `url` — Parsed URL

## path_escape


```lua
function urls.path_escape(path: string)
  -> escaped: string
```

 Escapes the string so it can be safely placed inside a URL path segment, replacing special characters (including /) with %XX sequences as needed.

@*param* `path` — The path to escape.

@*return* `escaped` — The escaped path.

## path_unescape


```lua
function urls.path_unescape(escaped: string)
  -> path: string
```

 Unescapes a string; the inverse operation of path_escape. It converts each 3-byte encoded substring of the form "%AB" into the hex-decoded byte 0xAB.

@*param* `escaped` — The escaped path.

@*return* `path` — The unescaped path.

## query_escape


```lua
function urls.query_escape(query: string)
  -> escaped: string
```

 Escapes the string so it can be safely placed inside a URL query parameter, replacing special characters (including /) with %XX sequences as needed.

@*param* `query` — The query to escape.

@*return* `escaped` — The escaped query.

## query_unescape


```lua
function urls.query_unescape(escaped: string)
  -> query: string
```

 Unescapes a string; the inverse operation of query_escape. It converts each 3-byte encoded substring of the form "%AB" into the hex-decoded byte 0xAB.

@*param* `escaped` — The escaped query.

@*return* `query` — The unescaped query.

## values


```lua
function urls.values()
  -> values: urls_values
```

 Creates a new values.

@*return* `values` — The new values.


---

# urls_url

 Structured URL

## copy


```lua
(method) urls_url:copy()
  -> url: urls_url
```

 Copy URL

@*return* `url` — A copied URL

## hostname


```lua
(method) urls_url:hostname()
  -> hostname: string
```

 Return hostname without port numbers.

@*return* `hostname` — URLs hostname

## join_path


```lua
(method) urls_url:join_path(...string)
  -> url: urls_url
```

 Returns a new URL with the provided path elements joined to any existing path and the resulting path cleaned of any ./ or ../ elements. Any sequences of multiple / characters will be reduced to a single /.

## parse


```lua
(method) urls_url:parse(ref: string)
  -> url: urls_url
```

 Parses a URL in the context of the receiver. The provided URL may be relative or absolute.

## query


```lua
(method) urls_url:query(query?: urls_values)
  -> query: urls_values?
```

## string


```lua
(method) urls_url:string()
  -> url: string
```

 Reassembles the URL into a valid URL string.


---

# urls_values

 Values maps a string key to a list of values. It is typically used for query parameters and form values. Unlike in the `http.header` map, the keys in a `values` map are case-sensitive.

## add


```lua
(method) urls_values:add(key: string, value: string)
```

 Adds the key and value to the values. It appends to any existing values associated with key.

@*param* `key` — The key to add. It must not be empty.

@*param* `value` — The value to add. It must not be empty.

## del


```lua
(method) urls_values:del(key: string)
```

 Deletes the values associated with key.

@*param* `key` — The key to delete.

## get


```lua
(method) urls_values:get(key: string)
  -> value: string
```

 Gets the first value associated with the given key. If there are no values associated with the key, Get returns "".

@*param* `key` — The key to get.

@*return* `value` — The first value associated with the given key.

## has


```lua
(method) urls_values:has(key: string)
  -> has: boolean
```

 Returns true if the values contains the specified key, false otherwise.

@*param* `key` — The key to check.

@*return* `has` — True if the values contains the specified key, false otherwise.

## parse


```lua
(method) urls_values:parse(encoded: string)
  -> values: urls_values
```

 Creates a values from the URL encoded form. It is the inverse operation of string.

@*param* `encoded` — The URL encoded form of the values.

@*return* `values` — The values created from the URL encoded form.

## set


```lua
(method) urls_values:set(key: string, value: string)
```

 Sets the key to value. It replaces any existing values associated with key.

@*param* `key` — The key to add. It must not be empty.

@*param* `value` — The value to add. It must not be empty.

## string


```lua
(method) urls_values:string()
  -> encoded: string
```

 Encodes the values into "URL encoded" form sorted by key.

@*return* `encoded` — The URL encoded form of the values.


---

# util

 Functional helpers

## chunk


```lua
function util.chunk(list: <T>[], size?: number)
  -> chunks: <T>[][]
```

 Split list into chunks

@*param* `list` — List to split

@*param* `size` — Chunk size

@*return* `chunks` — List of chunks

## contains_by


```lua
function util.contains_by(list: <T>[], predicate: fun(value: <T>):boolean)
  -> contains: boolean
```

 Checks if a list contains a value using predicate

@*param* `list` — List to check

@*param* `predicate` — Predicate function

@*return* `contains` — Whether the list contains the value

## drop


```lua
function util.drop(list: <T>[], n: number)
  -> dropped: <T>[]
```

 Drop n elements from the beginning list

@*param* `list` — List to drop from

@*param* `n` — Number of elements to drop

@*return* `dropped` — List of dropped elements

## drop_right


```lua
function util.drop_right(list: <T>[], n: number)
  -> dropped: <T>[]
```

 Drop n elements from the end of list

@*param* `list` — List to drop from

@*param* `n` — Number of elements to drop

@*return* `dropped` — List of dropped elements

## drop_right_while


```lua
function util.drop_right_while(list: <T>[], predicate: fun(value: <T>):boolean)
```

 Drop elements from the end of list while predicate is true

@*param* `list` — List to drop from

@*param* `predicate` — Predicate function

## drop_while


```lua
function util.drop_while(list: <T>[], predicate: fun(value: <T>):boolean)
```

 Drop elements from the beginning of list while predicate is true

@*param* `list` — List to drop from

@*param* `predicate` — Predicate function

## filter


```lua
function util.filter(list: <T>[], predicate: fun(value: <T>, index: number):boolean)
  -> filtered: <T>[]
```

 Filter list by predicate

@*param* `list` — List to filter

@*param* `predicate` — Predicate function

@*return* `filtered` — List of filtered elements

## find


```lua
function util.find(list: <T>[], predicate: fun(value: <T>):boolean)
  -> element: <T>
  2. ok: boolean
```

 Find first element in list that satisfies predicate.

@*param* `list` — List to search

@*param* `predicate` — Predicate function

@*return* `element` — First element that satisfies predicate

@*return* `ok` — True if element was found

## find_index


```lua
function util.find_index(list: <T>[], predicate: fun(value: <T>):boolean)
  -> index: number
  2. ok: boolean
```

 Find index of first element in list that satisfies predicate.

@*param* `list` — List to search

@*param* `predicate` — Predicate function

@*return* `index` — Index of first element that satisfies predicate

@*return* `ok` — True if element was found

## find_last_index


```lua
function util.find_last_index(list: <T>[], predicate: fun(value: <T>):boolean)
  -> index: number
  2. ok: boolean
```

 Find index of last element in list that satisfies predicate.

@*param* `list` — List to search

@*param* `predicate` — Predicate function

@*return* `index` — Index of last element that satisfies predicate

@*return* `ok` — True if element was found

## for_each


```lua
function util.for_each(list: <T>[], func: fun(value: <T>, index: number))
```

 Calls a function for each element in a list

@*param* `list` — List to iterate over

@*param* `func` — Function to call

## head


```lua
function util.head(list: <T>[])
  -> element: <T>?
```

 Get first element of list

@*param* `list` — List to get first element from

@*return* `element` — First element of list

## id


```lua
function util.id(value: <T>)
  -> result: <T>
```

 Returns the first argument

@*param* `value` — Value to return

@*return* `result` — The first argument

## init


```lua
function util.init(list: <T>[])
  -> initial: <T>[]?
```

 Get all elements of list except last

@*param* `list` — List to get initial from

@*return* `initial` — List of all elements except last

## last


```lua
function util.last(list: <T>[])
  -> element: <T>?
```

 Get last element of list

@*param* `list` — List to get last element from

@*return* `element` — Last element of list

## map


```lua
function util.map(table: table<<T>, <G>>, func: fun(value: <G>, key: <T>):<Q>)
  -> mapped: table<<T>, <Q>>
```

 Maps a function over a table values

@*param* `table` — Table to map over

@*param* `func` — Mapping function

@*return* `mapped` — Mapped list

## map_async


```lua
function util.map_async(table: table<<T>, <G>>, func: fun(value: <G>, key: <T>):<Q>)
  -> mapped: table<<T>, <Q>>
```

 Maps a function over a table values asynchronously

@*param* `table` — Table to map values over

@*param* `func` — Mapping function. Takes a value of each key

@*return* `mapped` — Mapped table

## max_by


```lua
function util.max_by(list: <T>[], func: fun(a: <T>, b: <T>):boolean)
  -> result: <T>
```

 Returns the maximum value of a list, based on a function

@*param* `list` — List to find the maximum value of

@*param* `func` — Function to use to compare values. Returns true if the first argument is less than the second

@*return* `result` — The maximum value

## min_by


```lua
function util.min_by(list: <T>[], func: fun(a: <T>, b: <T>):boolean)
  -> result: <T>
```

 Returns the minimum value of a list, based on a function

@*param* `list` — List to find the minimum value of

@*param* `func` — Function to use to compare values. Returns true if the first argument is less than the second

@*return* `result` — The minimum value

## reduce


```lua
function util.reduce(list: <T>[], func: fun(accumulator: <G>, value: <T>, index: number):<G>, inital: <G>)
  -> result: <G>
```

 Reduces a list to a single value

@*param* `list` — List to reduce

@*param* `func` — Function to reduce with

@*param* `inital` — An initial value

@*return* `result` — Result of the reduction

## reduce_right


```lua
function util.reduce_right(list: <T>[], func: fun(accumulator: <G>, value: <T>, index: number):<G>, initial: <G>)
  -> result: <G>
```

 Reduces a list to a single value

@*param* `list` — List to reduce

@*param* `func` — Function to reduce with

@*param* `initial` — An initial value

@*return* `result` — Result of the reduction

## reject


```lua
function util.reject(list: <T>[], predicate: fun(value: <T>, index: number):boolean)
  -> result: <T>[]
```

 Rejects all elements that match a predicate

@*param* `list` — List to reject from

@*param* `predicate` — Predicate function

@*return* `result` — List of rejected elements

## reverse


```lua
function util.reverse(list: <T>[])
  -> reversed: <T>[]
```

 Reverse list

@*param* `list` — List to reverse

@*return* `reversed` — Reversed list

## slice


```lua
function util.slice(list: <T>[], start: number, finish?: number)
  -> slice: <T>[]
```

 Get slice of list

@*param* `list` — List to get slice from

@*param* `start` — Start index of slice

@*param* `finish` — End index of slice. Defaults to length of list

@*return* `slice` — Slice of list

## sort


```lua
function util.sort(list: <T>[], cmp: fun(a: <T>, b: <T>):boolean)
  -> sorted: <T>[]
```

 Returns a sorted list

@*param* `list` — List to sort

@*param* `cmp` — Comparison function. Defaults to <

@*return* `sorted` — Sorted list

## tail


```lua
function util.tail(list: <T>[])
  -> tail: <T>[]?
```

 Get all elements of list except first

@*param* `list` — List to get tail from

@*return* `tail` — List of all elements except first

## take


```lua
function util.take(list: <T>[], n: number)
  -> elements: <T>[]?
```

 Get first n elements of list

@*param* `list` — List to get elements from

@*param* `n` — Number of elements to get

@*return* `elements` — First n elements of list

## take_while


```lua
function util.take_while(list: <T>[], predicate: fun(value: <T>):boolean)
  -> elements: <T>[]?
```

 Take elements from list while predicate is true

@*param* `list` — List to get elements from

@*param* `predicate` — Predicate function

@*return* `elements` — Elements of list before predicate is false