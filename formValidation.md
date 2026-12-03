1. What is form validation?
Form validation is the process of checking whether the information entered by a user satisfies certain rules before accepting it.

For example, suppose a user is creating an account:
Input	Validation rule
Username	Cannot be empty; minimum 3 characters
Email	Must have a valid email format
Password	Minimum 8 characters
Confirm password	Must match the original password

Validation helps prevent incorrect, incomplete, or improperly formatted data from being submitted.

2. Types of form validation
There are two main types.
A. Client-side validation
Validation performed inside the user's browser using HTML or JavaScript.

Examples:
- Checking if an input is empty.
- Checking whether an email format is valid.
- Checking password length.
- Checking if two passwords match.
Advantages:
- Immediate feedback.
- Better user experience.
- Reduces unnecessary requests to the server.
However, client-side validation can be bypassed.
B. Server-side validation
Validation performed on the backend after data reaches the server.

This is necessary because users can bypass browser validation by modifying HTML, disabling JavaScript, or sending requests directly.

Never rely only on client-side validation for security.

3. HTML form validation
HTML provides built-in validation attributes without requiring JavaScript.
required
Makes an input mandatory.
<input type="text" required>


minlength and maxlength
Control the minimum and maximum number of characters.
<input type="text" minlength="3" maxlength="20">


min and max
Control numerical or date ranges.
<input type="number" min="1" max="100">


type="email"
Checks whether the email has a valid email format.
<input type="email">


pattern
Allows us to specify a validation pattern using a regular expression.
<input type="text" pattern="[A-Za-z]{3,}">


This example requires at least three alphabetic characters.
placeholder
Displays a temporary hint inside the input.
<input type="email" placeholder="example@gmail.com">


A placeholder is not a substitute for a proper label.
Quick reference
Attribute	Purpose
required	Input cannot be empty
minlength	Minimum characters
maxlength	Maximum characters
min	Minimum value
max	Maximum value
type	Defines input type and associated validation
pattern	Custom pattern matching
step	Defines allowed numerical increments


4. What is novalidate?
Normally, the browser automatically validates forms based on HTML attributes such as required and type="email".
<form>
    <input type="email" required>
    <button type="submit">Submit</button>
</form>


If the email is invalid, the browser prevents submission and displays its own validation message.

However, in our example we used:
<form id="signupForm" novalidate>


novalidate disables the browser's automatic validation UI during form submission.

We use it because we want to handle validation and display our own error messages using JavaScript.

Important: novalidate does not remove the input's validity information. Methods like checkValidity() and properties like validity still work.

5. The submit event
The submit event occurs when a form is submitted.

It is generally better to listen for the submit event on the form itself rather than only the button's click event.
form.addEventListener("submit", function (event) {

    event.preventDefault();

    // Validation logic

});


Why?

A form can be submitted through:
- Clicking the submit button.
- Pressing Enter inside certain form inputs.
- Programmatically submitting the form through appropriate methods.
Listening to the form's submit event covers the actual submission process.
preventDefault()
Stops the browser's default behavior.

For a form, the default behavior usually involves submitting the data and potentially navigating or refreshing the page.
event.preventDefault();


We prevent this so we can validate the data ourselves first.

6. Understanding event.target
The event object contains information about the event.
form.addEventListener("submit", function (event) {

    console.log(event.target);

});


Here, event.target refers to the form that triggered the submit event.

In the input event:
username.addEventListener("input", function (event) {

    console.log(event.target.value);

});


event.target refers to the input that triggered the event.

7. Understanding .value
The .value property retrieves the current value entered into an input element.
<input type="text" id="username">


let username = document.querySelector("#username");

console.log(username.value);


If the user enters TheFool, the value becomes:
TheFool


We can also modify the input value:
username.value = "New Username";



8. Why use .trim()?
trim() removes whitespace from the beginning and end of a string.
let username = "   The Fool   ";

console.log(username.trim());


Output:
The Fool


Without trimming, a user could enter only spaces and our code might incorrectly treat that as a valid username.
if (username.value.trim() === "") {
    console.log("Username is required");
}


Important: trim() doesn't remove spaces between words.

For example:
" The Fool ".trim();


Becomes:
"The Fool"



9. Understanding isValid
In our code:
let isValid = true;


We use this variable to track whether all validation rules have passed.

Whenever an error occurs:
isValid = false;


At the end:
if (isValid) {
    console.log("Form is valid");
}


This is a simple way of checking multiple validation rules before allowing the form to proceed.

The logic is:
Start: isValid = true

Check username
    If invalid → isValid = false

Check email
    If invalid → isValid = false

Check password
    If invalid → isValid = false

Check confirm password
    If invalid → isValid = false

Finally:
    If isValid is true → proceed
    If isValid is false → show errors



10. checkValidity() and validity
JavaScript provides built-in methods and properties to check an input's validity.
checkValidity()
Returns true if an input satisfies its HTML validation rules, otherwise false.
let email = document.querySelector("#email");

console.log(email.checkValidity());


For example, if the input is type="email", the browser checks whether the value is valid according to its email input rules.
validity
Provides detailed information about why an input is invalid.
console.log(email.validity);


Some useful validity properties:
Property	Meaning
valid	Whether input is valid
valueMissing	Required value is missing
typeMismatch	Value doesn't match input type
tooShort	Value is shorter than minimum
tooLong	Value exceeds maximum
patternMismatch	Value doesn't match pattern

Example:
if (email.validity.valueMissing) {
    console.log("Email is required");
}

if (email.validity.typeMismatch) {
    console.log("Invalid email format");
}



11. Password validation
Password validation usually involves checking multiple conditions.

For example:
- At least 8 characters.
- At least one uppercase letter.
- At least one lowercase letter.
- At least one number.
- Optionally, at least one special character.
A simple password length check:
if (password.value.length < 8) {
    console.log("Password must be at least 8 characters");
}


Using regular expressions
Regular expressions (regex) allow us to check whether a string follows a certain pattern.

Example:
let password = "Fool1234";

let hasUppercase = /[A-Z]/.test(password);
let hasLowercase = /[a-z]/.test(password);
let hasNumber = /[0-9]/.test(password);

console.log(hasUppercase); // true
console.log(hasLowercase); // true
console.log(hasNumber);    // true


The .test() method checks whether the string matches a regular expression and returns a Boolean (true or false).
Regex	Meaning
[A-Z]	Any uppercase letter
[a-z]	Any lowercase letter
[0-9]	Any digit
\d	Any digit
\w	Word character (letters, digits, underscore)
.	Any character except line terminators
+	One or more
*	Zero or more
{8,}	At least 8 occurrences
^	Start of string
$	End of string

Example password pattern:
let passwordPattern = /^(?=.*[A-Z])(?=.*[a-z])(?=.*\d).{8,}$/;

console.log(passwordPattern.test("Fool1234")); // true
console.log(passwordPattern.test("fool1234")); // false


This pattern requires:
- At least one uppercase letter.
- At least one lowercase letter.
- At least one digit.
- At least 8 characters.
Regex can be intimidating initially. Learn it gradually through practical examples.

12. Confirm password validation
We generally don't need complicated validation here. We just compare the two password values.
if (password.value !== confirmPassword.value) {
    console.log("Passwords do not match");
}


The !== operator checks whether the two values are different.

If they are different, we display an error.

13. Displaying error messages
We can use textContent to display validation errors inside HTML elements.

HTML:
<input type="text" id="username">
<small id="usernameError"></small>


JavaScript:
let usernameError = document.querySelector("#usernameError");

usernameError.textContent = "Username is required";


To remove the error:
usernameError.textContent = "";


We use textContent because we are inserting plain text, not HTML.

14. form.reset()
The reset() method resets all form controls to their initial values.
form.reset();


For example, after successful registration, we may want to clear all the inputs.
if (isValid) {
    form.reset();
}


It doesn't automatically clear the error messages that we created separately with JavaScript, so we must clear those ourselves if necessary.

5. The most important concepts to remember
Concept	Purpose
submit	Detects form submission
preventDefault()	Prevents default form behavior
.value	Gets or sets input value
.trim()	Removes leading/trailing whitespace
textContent	Displays error messages
checkValidity()	Checks HTML validation rules
validity	Provides details about validation errors
isValid	Tracks whether all validation checks pass
form.reset()	Resets the form
Regex	Checks data against patterns
required	Makes input mandatory
type="email"	Enables email format validation