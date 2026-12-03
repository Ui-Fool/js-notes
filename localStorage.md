1. What is browser storage?
   Browser storage allows websites to save data inside the user's browser.

This allows websites to remember information even when the user refreshes or revisits a page.

Examples:

- Remembering a user's theme preference (dark/light).
- Saving items in a shopping cart.
- Remembering recently viewed products.
- Keeping temporary form data.
- Storing certain user preferences.
  There are three common browser storage mechanisms:

1. Local Storage
2. Session Storage
3. Cookies
4. Local Storage
   Local Storage stores data in the browser with no automatic expiration.

The data remains available even after:

- Refreshing the page.
- Closing the tab.
- Closing the browser.
- Restarting the computer.
  The data remains until it is manually removed or cleared by the browser/user.

Methods:
Method Purpose
setItem() Store data
getItem() Retrieve data
removeItem() Remove specific data
clear() Remove all local storage data for the current origin
key() Get a key by its index

Example:
localStorage.setItem("name", "The Fool");

console.log(localStorage.getItem("name"));

localStorage.removeItem("name");

3. Session Storage
   Session Storage stores data for a particular browser tab's page session.

The data:

- Survives page refreshes.
- Survives navigation within the same tab.
- Is normally removed when that tab or window session ends.
- Is separate from other tabs.
  Example:
  sessionStorage.setItem("name", "The Fool");

console.log(sessionStorage.getItem("name"));

Important: Session Storage is not the same as temporary JavaScript variables. Its data survives refreshing the page.

4. Local Storage vs Session Storage
   Feature Local Storage Session Storage
   Lifetime Until manually removed Until tab session ends
   Page refresh Data remains Data remains
   Browser closed Data remains Normally removed when session ends
   Scope Same origin Same origin and tab session
   Storage format Strings Strings

An origin is the combination of protocol, domain, and port. For example, https://example.com.

5. Cookies
   Cookies are small pieces of data stored by the browser.

They are commonly used for:

- Authentication and session management.
- Remembering certain preferences.
- Tracking and analytics.
  One important difference:

Cookies can automatically be included in HTTP requests to the server when their domain, path, security, and other rules match.

Local Storage and Session Storage are not automatically sent with requests.
Cookie size
A cookie is generally limited to approximately 4 KB, including its name and value.

Cookies can also have expiration dates and other settings.

Example:
document.cookie = "name=TheFool; max-age=3600; path=/";

Here:

- name = Cookie name.
- TheFool = Cookie value.
- max-age=3600 = Expires after 3600 seconds (one hour).
- path=/ = Available throughout the website's path.
  To read cookies:
  console.log(document.cookie);

To delete a cookie:
document.cookie = "name=; max-age=0; path=/";

Important cookie security concepts

- HttpOnly: Prevents JavaScript from accessing the cookie. Usually configured by the server.
- Secure: Sends the cookie only over secure HTTPS connections.
- SameSite: Controls when cookies are sent with cross-site requests.
  These are important when you eventually learn backend authentication.

6. Local Storage, Session Storage vs Cookies
   Feature Local Storage Session Storage Cookies
   Storage capacity Usually around 5 MiB per origin Usually around 5 MiB per origin Around 4 KB per cookie
   Expiration No automatic expiry Tab session Configurable
   Sent automatically to server? No No Yes, when applicable
   JavaScript access Yes Yes Yes, unless HttpOnly
   Common use Preferences Temporary tab data Authentication/session management

Storage limits are browser-dependent, not universal guarantees. Local Storage and Session Storage commonly have approximately 5 MiB each per origin in many browsers.

7. Why do we need JSON?
   This is one of the most important concepts in browser storage.

Local Storage and Session Storage store data as strings.

What happens if we try to store an array or object?
let friends = ["Fool", "German Sparrow"];

localStorage.setItem("friends", friends);

JavaScript converts the array into a string, but this does not preserve its original array structure.

For example, the stored value becomes something like:
Fool,German Sparrow

When we retrieve it, we get a string, not an array.

This is why we use JSON.
What is JSON?
JSON stands for JavaScript Object Notation.

It is a text-based format used to represent structured data.

It is commonly used to exchange data between frontend and backend applications.
JSON.stringify()
Converts a JavaScript object or array into a JSON string.
let friends = ["Fool", "German Sparrow"];

let data = JSON.stringify(friends);

console.log(data);
console.log(typeof data);

Output:
["Fool","German Sparrow"]
string

Now we can store it:
localStorage.setItem("friends", JSON.stringify(friends));

JSON.parse()
Converts a valid JSON string back into a JavaScript value.
let data = localStorage.getItem("friends");

let friends = JSON.parse(data);

console.log(friends);
console.log(typeof friends);

Output:
["Fool", "German Sparrow"]
object

Remember:
Method Purpose
JSON.stringify() JavaScript value → JSON string
JSON.parse() JSON string → JavaScript value

The complete process
JavaScript array / object

Example: ["Fool", "Sparrow"]

JSON.stringify()

JSON string

'["Fool","Sparrow"]'

localStorage.setItem()

Stored in browser

getItem() → JSON.parse()

JavaScript array / object restored

8. Important things to remember
1. Local Storage and Session Storage store strings, not native JavaScript objects.
1. Use JSON.stringify() before storing arrays and objects.
1. Use JSON.parse() after retrieving JSON data.
1. localStorage.clear() removes all local storage entries for the current origin, not just one key.
1. Browser storage is not secure storage. Don't store passwords, sensitive personal information, or authentication secrets in Local Storage.
1. Storage can be cleared by users or browsers, and storage operations can fail due to browser restrictions or quota limits.
