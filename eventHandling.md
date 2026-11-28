1. What is an event?
   An event is an action or occurrence in the browser that JavaScript can detect and respond to.

Examples:

- click — User clicks an element.
- input — User changes the value of an input.
- change — A value is committed or changed.
- submit — A form is submitted.
- keydown — User presses a keyboard key.
- mouseover — Pointer moves over an element.
- load — A resource or page finishes loading.
  Events allow us to make websites interactive.

2. What is an event listener?
   An event listener is a function that waits for a particular event to happen and executes code when it does.
   element.addEventListener("click", function () {
   console.log("Element clicked!");
   });

The three important parts:

1. Element — Where we want to listen.
2. Event name — What event we want to detect.
3. Callback function — What should happen when the event occurs.
4. addEventListener() vs removeEventListener()
   Method Purpose
   addEventListener() Adds an event listener
   removeEventListener() Removes an existing event listener

To remove a listener, you must provide the same event type and the same function reference.
function greet() {
console.log("Hello!");
}

button.addEventListener("click", greet);

button.removeEventListener("click", greet);

Important: Anonymous functions are difficult to remove later because you don't have a reference to them.

4. What is the event object?
   Whenever an event occurs, the browser automatically provides an event object to the callback function.

It contains information about the event.
button.addEventListener("click", function (event) {

    console.log(event.type);
    console.log(event.target);
    console.log(event.currentTarget);

});

Frequently used properties:
Property Meaning
event.type Type of event
event.target Element that originally triggered the event
event.currentTarget Element whose listener is currently executing
event.data Inserted or deleted data in certain input events
event.key Keyboard key pressed

Remember: event.target and event.currentTarget are not always the same.

5. Difference between input and change events
   Both are used when dealing with user input, but they behave differently.

Input event

Triggers whenever the value changes due to user input.
input.addEventListener("input", function (event) {
console.log(event.target.value);
});

Example: Typing Hello triggers the event as the user types.

Change event

Triggers when a value is changed and committed.
select.addEventListener("change", function (event) {
console.log(event.target.value);
});

Example: Selecting a different option from a dropdown triggers the event.

6. Event bubbling
   Event bubbling means that when an event occurs on a child element, it can propagate upward through its parent elements.

For example:

<div id="parent">
    <button id="child">Click me</button>
</div>

let parent = document.querySelector("#parent");
let child = document.querySelector("#child");

parent.addEventListener("click", function () {
console.log("Parent clicked");
});

child.addEventListener("click", function () {
console.log("Child clicked");
});

When you click the button, the output is:
Child clicked
Parent clicked

Why?

1. The button receives the click event.
2. The event bubbles upward.
3. The parent receives the same event.

4. Event capturing
   Event capturing is the opposite direction of bubbling.

The event travels from the outermost ancestor down toward the target element.

By default, event listeners use bubbling.

To enable capturing, pass true as the third argument:
parent.addEventListener("click", function () {
console.log("Parent clicked");
}, true);

A simplified comparison:
Capturing Bubbling
Parent → Child Child → Parent
Top to bottom Bottom to top
Enabled with true Default behavior

8. Event delegation
   Event delegation is a technique where we attach one event listener to a parent element instead of adding separate listeners to every child.

We use event bubbling to make this work.

Without delegation:
let buttons = document.querySelectorAll("button");

buttons.forEach(function (button) {
button.addEventListener("click", function () {
console.log("Button clicked");
});
});

With delegation:
let parent = document.querySelector("#parent");

parent.addEventListener("click", function (event) {

    if (event.target.tagName === "BUTTON") {
        console.log("Button clicked");
    }

});

Why is delegation useful?

- Less repetitive code.
- Fewer event listeners.
- Works with dynamically added child elements.
- Useful for lists, menus, tables, and many other interfaces.
  Important: For nested elements inside a button, event.target might be the nested element rather than the button. In those cases, use closest():
  parent.addEventListener("click", function (event) {

      let button = event.target.closest("button");

      if (button && parent.contains(button)) {
          console.log(`${button.textContent} clicked`);
      }

});

9. Two useful event methods
   preventDefault()

Stops the browser's default action.

For example, preventing a form from refreshing the page after submission:
form.addEventListener("submit", function (event) {
event.preventDefault();

    console.log("Form submitted without page refresh");

});

stopPropagation()

Stops an event from propagating further through the DOM.
child.addEventListener("click", function (event) {
event.stopPropagation();
});

Don't use these unnecessarily. They can interfere with other event handlers.

4. Important events to know
   Event Common use
   click Clicking buttons or links
   dblclick Double-clicking
   input Typing in input fields
   change Selecting options or changing values
   submit Submitting forms
   keydown Detecting key presses
   keyup Detecting released keys
   mouseover Pointer enters an element
   mouseout Pointer leaves an element
   mouseenter Pointer enters an element (doesn't bubble)
   mouseleave Pointer leaves an element (doesn't bubble)
   focus Element receives focus
   blur Element loses focus
