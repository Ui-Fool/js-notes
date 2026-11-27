DOM Manipulation – Theory Notes

1. What is the DOM?
   DOM stands for Document Object Model.

It is a programming interface that represents an HTML document as a tree-like structure of objects called nodes.

When a browser loads an HTML document, it parses the HTML and creates a DOM tree. JavaScript can interact with this tree to access, modify, add, and remove elements.

In simple terms: The DOM is the bridge between HTML and JavaScript.

For example:

<body>
    <h1>Hello World</h1>
    <p>Welcome to JavaScript</p>
</body>

The browser creates a tree-like representation of this structure, which JavaScript can manipulate. 2. How does the DOM represent HTML structure?
The DOM represents HTML as a hierarchical tree of nodes.

Each part of the HTML document is represented as a node, and nodes have parent-child relationships.

Example:

<body>
    <div>
        <h1>Hello</h1>
        <p>Welcome</p>
    </div>
</body>

Conceptual DOM tree:
Document
|
└── html
|
└── body
|
└── div
|
├── h1
| └── "Hello"
|
└── p
└── "Welcome"

Important terminology:

- Parent: A node that contains another node.
- Child: A node directly inside another node.
- Sibling: Nodes that share the same parent.
- Descendant: Any node inside another node, including children and deeper nested nodes.
- Ancestor: Any node above another node in the tree.

3. What are the different types of nodes in the DOM tree?
   The DOM contains several types of nodes.
   Node type Description Example
   Document node Represents the entire HTML document document
   Element node Represents HTML elements <h1>, <div>, <p>
   Text node Represents text inside elements Hello World
   Attribute node Represents HTML attributes id="heading"
   Comment node Represents HTML comments <!-- Comment -->
   DocumentType node Represents the document type declaration <!DOCTYPE html>

Important: Not all node types are used equally often in everyday DOM manipulation. Element nodes and text nodes are particularly important. 4. Difference between an Element Node and a Text Node
Element Node:

Represents an HTML element.

Example:

<h1>Hello World</h1>

The <h1> itself is an element node.

Text Node:

Represents the text inside an HTML element.

In the same example, Hello World is a text node.
Element Node Text Node
Represents an HTML element Represents text content
Can contain child nodes Cannot contain child elements
Can have attributes Does not have HTML attributes
Example: <h1> Example: Hello World

5. Difference between getElementById() and querySelector()
   Both methods select HTML elements, but they work differently.
   getElementById() querySelector()
   Selects using an ID Selects using any valid CSS selector
   Does not require # Requires # for IDs
   Returns one element or null Returns first matching element or null

Example:
// getElementById()
document.getElementById("heading");

// querySelector()
document.querySelector("#heading");

When to use:

- Use getElementById() when selecting an element by ID.
- Use querySelector() when you need flexibility with CSS selectors.

6. What does getElementsByClassName() return? Is it an array?
   No. getElementsByClassName() returns an HTMLCollection, not an array.

Example:
const elements = document.getElementsByClassName("description");

An HTMLCollection:

- Contains matching HTML elements.
- Is array-like and supports indexing.
- Has a length property.
- Is live, meaning it updates automatically when matching elements change in the DOM.
- Does not directly support array methods such as map() and filter().
  To use array methods, convert it into an actual array:
  const elementsArray = Array.from(elements);

elementsArray.map((element) => {
return element.textContent;
});

HTMLCollection vs NodeList vs Array
Feature HTMLCollection NodeList Array
Contains Elements Nodes Any JavaScript values
Indexing Yes Yes Yes
length Yes Yes Yes
forEach() No Yes, on modern NodeList Yes
map() No No Yes
filter() No No Yes
Live or static Usually live Depends on how obtained Not DOM-live

Remember:

- getElementsByClassName() → Live HTMLCollection.
- getElementsByTagName() → Live HTMLCollection.
- querySelectorAll() → Static NodeList.
- Array.from() → Converts an iterable or array-like collection into an array.

7. Difference between innerText, textContent, and innerHTML
   These properties are used to retrieve or modify content inside an element.
   Property Description
   innerText Gets or sets rendered text
   textContent Gets or sets text content, including hidden descendant text
   innerHTML Gets or sets HTML markup

Example:

<h1 id="heading">
    Hello <i>World</i>
</h1>

const heading = document.querySelector("#heading");

console.log(heading.textContent);
console.log(heading.innerText);
console.log(heading.innerHTML);

Conceptually, the results are:
textContent: Hello World

innerText: Hello World

innerHTML: Hello <i>World</i>

When should you use textContent instead of innerText?
Prefer textContent when:

1. You only need to get or set text.
2. You don't need to consider CSS visibility.
3. You want to avoid unnecessary layout-related work.
4. You are inserting user-provided plain text.
   innerText is useful when you specifically need the text as rendered to the user.

Remember: innerHTML should be used when you intentionally need to work with HTML markup, not simply to insert text. 8. Difference between classList and style property
Both can modify the appearance of HTML elements through JavaScript.
style
Directly modifies an element's inline CSS.
element.style.color = "red";
element.style.backgroundColor = "black";

classList
Allows you to add, remove, toggle, check, or replace CSS classes.
element.classList.add("active");

element.classList.remove("active");

element.classList.toggle("active");

element.classList.contains("active");

style classList
Modifies inline CSS Manages CSS classes
Useful for individual dynamic styles Useful for applying groups of styles
Can make JavaScript styling code lengthy Keeps styling in CSS
Directly changes style declarations Changes the element's class list

Best practice: Prefer classList for managing reusable styles and style for individual dynamic values. 9. What is DOM Traversal?
DOM traversal means navigating through the DOM tree to access related nodes and elements.

It allows JavaScript to move between parent, child, and sibling elements.

Common properties:
Property Purpose
parentElement Gets the parent element
children Gets child elements
childNodes Gets all child nodes
firstElementChild Gets the first child element
lastElementChild Gets the last child element
nextElementSibling Gets the next sibling element
previousElementSibling Gets the previous sibling element

Important: children only returns element nodes, whereas childNodes includes text and comment nodes too. 10. What is the difference between append() and appendChild()?
Both insert content at the end of a parent element.
append() appendChild()
Accepts multiple nodes and strings Accepts one Node
Returns undefined Returns the appended Node
More flexible More limited

Example:
container.append("Hello", newElement);

container.appendChild(newElement);

11. What is the difference between remove() and removeChild()?
    Both remove an element from the DOM.
    // remove()
    element.remove();

// removeChild()
parent.removeChild(element);

- remove() removes the element itself.
- removeChild() removes a specified child through its parent and returns the removed node.

12. What is the difference between an Attribute and a DOM Property?
    HTML attributes are written in the HTML markup. DOM properties are exposed through JavaScript objects representing HTML elements.

Example:
<input id="username" value="Sushant">

const input = document.querySelector("#username");

// Attribute
console.log(input.getAttribute("value"));

// DOM property
console.log(input.value);

The distinction becomes particularly important for form elements.

For example, changing an input's current value through JavaScript:
input.value = "New Value";

does not necessarily change its original HTML value attribute.

Remember: Attributes describe the markup; DOM properties expose the element's current JavaScript-accessible state and behavior. 13. What is the difference between querySelectorAll() and getElementsByClassName()?
Both can select multiple elements, but their return values differ.
querySelectorAll() getElementsByClassName()
Accepts CSS selectors Accepts class names
Returns static NodeList Returns live HTMLCollection
Supports forEach() Does not directly support forEach()
Can select using complex CSS selectors Selects by class name

Example:
document.querySelectorAll(".card");

document.getElementsByClassName("card");

14. What is closest()?
    closest() searches for the nearest element that matches a given CSS selector.

It checks the element itself first, then moves upward through its ancestors.

Example:
const button = document.querySelector("button");

const container = button.closest(".container");

This is useful when working with nested HTML elements, especially in event handling. 15. What is insertAdjacentHTML()?
It inserts HTML markup at a specific position relative to an element.

It accepts two arguments:

1. Position.
2. HTML string.
   Four possible positions:
   Position Meaning
   beforebegin Before the selected element
   afterbegin Inside the element, at the beginning
   beforeend Inside the element, at the end
   afterend After the selected element

Example:
element.insertAdjacentHTML(
"beforeend",
"<p>New paragraph</p>"
);

It can be useful when inserting markup without replacing existing content. However, don't insert untrusted HTML.

4. Most Important Things to Remember
   Concept Key takeaway
   DOM Represents an HTML document as a tree of nodes
   Element node Represents an HTML element
   Text node Represents text inside elements
   querySelector() First matching element
   querySelectorAll() All matching elements, static NodeList
   getElementsByClassName() Live HTMLCollection
   textContent Best default for plain text
   innerText Rendered text
   innerHTML HTML markup
   classList Manages CSS classes
   style Changes inline CSS
   append() Inserts at the end
   prepend() Inserts at the beginning
   remove() Removes an element
   parentElement Accesses parent
   children Accesses child elements
   closest() Finds nearest matching ancestor or self