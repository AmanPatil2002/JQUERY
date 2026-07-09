# jQuery Learning Practice Project

This project is a beginner-friendly collection of small HTML files that demonstrate core jQuery concepts. Each file is a standalone example that helps you understand how jQuery works in the browser.

## What this project includes

- Basic jQuery syntax
- DOM selection and manipulation
- Event handling
- CSS and class changes
- Animation effects
- DOM insertion and removal
- AJAX request using jQuery
- Triggering events programmatically

## Main files in this project

### 1. pro3-syntax of jquery.html
This file introduces the basic syntax of jQuery.

It shows:
- how to include the jQuery library using a script tag
- how to wait until the document is ready with `$(document).ready(function(){ ... })`
- how to select an element using a CSS-style selector such as `.div`
- how to apply styles with `.css()`

Learning goal:
Understand the foundation of jQuery before moving to advanced examples.

### 2. pro4-mouse events.html
This file demonstrates mouse and keyboard events with jQuery.

It covers:
- `click()`
- `dblclick()`
- `contextmenu()`
- `mouseenter()`
- `mouseleave()`
- `keypress()`
- `keyup()`

The example changes the page appearance when the user interacts with buttons and input fields.

Learning goal:
Learn how to respond to user actions on the page.

### 3. pro6-form events.html
This file focuses on form-related events.

It demonstrates:
- `focus()` when an input is selected
- `blur()` when focus leaves an input
- `select()` when text inside an input is selected
- `change()` when the value of an input or select changes
- `submit()` when the form is submitted

The example shows how to validate and respond to form interactions.

Learning goal:
Understand how jQuery handles forms effectively.

### 4. pro7-get methods.html
This file shows several commonly used jQuery getter methods.

It includes examples for:
- `text()`
- `html()`
- `attr()`
- `val()`

These methods are used to retrieve content or attributes from HTML elements.

Learning goal:
Learn how to read values from the DOM using jQuery.

> Note: This example uses `val()` in a very simple way, so it is a good starting point for understanding how getters work.

### 5. pro8-addclassnand remove toggle class.html
This file demonstrates class manipulation.

It uses:
- `addClass()`
- `removeClass()`
- `toggleClass()`

The example adds a CSS class to a box and removes or toggles it when buttons are clicked.

Learning goal:
Learn how to dynamically change styling using classes.

### 6. pro9-on off.html
This file introduces event binding with `.on()` and `.off()`.

It shows:
- how to attach multiple events to one element
- how to remove specific event handlers with `.off()`

This is useful when you want to manage events more flexibly than using single event methods.

Learning goal:
Understand modern event delegation and event management in jQuery.

### 7. pro10-Append and prepend method.html
This file demonstrates DOM insertion methods.

It uses:
- `append()` to add content at the end of an element
- `prepend()` to add content at the beginning of an element
- `after()` to insert content after an element
- `before()` to insert content before an element

Learning goal:
Learn how to insert new HTML content into the page dynamically.

### 8. pro10-empty and remove.html
This file shows how to remove content from the DOM.

It covers:
- `empty()` to remove all child elements and text inside a container
- `remove()` to delete the selected element entirely

Learning goal:
Understand how to clean up HTML elements from the page.

### 9. pro11-clone method.html
This file demonstrates the `clone()` method.

It copies an existing element and inserts it into another section of the page.

Learning goal:
Learn how to duplicate HTML content without recreating it manually.

### 10. pro12-hide show toggle method.html
This file shows visibility effects.

It covers:
- `hide()`
- `show()`
- `toggle()`

The example uses animation durations to make the element disappear or appear smoothly.

Learning goal:
Learn how to show or hide elements with animation.

### 11. pro13-fadein fadeout.html
This file demonstrates fading effects.

It includes:
- `fadeOut()`
- `fadeIn()`
- `fadeToggle()`

These methods control how an element becomes transparent or visible over time.

Learning goal:
Understand visual transitions using jQuery effects.

### 12. pro14-slideup slidedown toggle.html
This file demonstrates sliding effects.

It uses:
- `slideUp()`
- `slideDown()`
- `slideToggle()`

These methods make an element slide open or close vertically.

Learning goal:
Learn how to create smooth slide-based UI interactions.

### 13. pro15-Animate method.html
This file is intended to demonstrate the `animate()` method.

The idea is to animate the size, position, or style of an element over time.

Learning goal:
Understand how to create custom animations with jQuery.

> Note: This example is a simple practice file and can be improved by fixing the selectors and animation logic.

### 14. pro16-stop method.html
This file demonstrates the `stop()` method used to stop currently running animations.

It is useful when you want to prevent an animation from continuing before it finishes.

Learning goal:
Learn how to control animation flow in jQuery.

### 15. pro17-chaining method.html
This file demonstrates method chaining.

Chaining means calling multiple jQuery methods one after another in a single statement.

Example idea:
- change CSS
- slide an element
- change text or size
- animate the element

Learning goal:
Learn how to write compact and readable jQuery code.

### 16. pro21-ajax get.html
This file shows how to use jQuery AJAX with `$.get()`.

It requests data from the file named `data.txt` and displays it in a response.

Learning goal:
Understand how jQuery can load data from a server or file asynchronously.

### 17. trigger method.html
This file demonstrates the `trigger()` method.

It manually fires an event such as `select` on an input element.

Learning goal:
Learn how to trigger events programmatically in jQuery.

## Support files

### data.txt
This text file is used by the AJAX example. It contains sample content that is fetched by the jQuery `$.get()` request.

### js/jquery-3.7.1.js
This is the local jQuery library file used by all HTML examples.

## How to run the files

1. Open the project folder in a browser.
2. Open any `.html` file directly in your browser.
3. Click buttons or interact with the page to see the jQuery effects.

## Suggested learning order

If you are new to jQuery, follow this order:

1. pro3-syntax of jquery.html
2. pro4-mouse events.html
3. pro6-form events.html
4. pro7-get methods.html
5. pro8-addclassnand remove toggle class.html
6. pro9-on off.html
7. pro10-Append and prepend method.html
8. pro10-empty and remove.html
9. pro11-clone method.html
10. pro12-hide show toggle method.html
11. pro13-fadein fadeout.html
12. pro14-slideup slidedown toggle.html
13. pro15-Animate method.html
14. pro16-stop method.html
15. pro17-chaining method.html
16. pro21-ajax get.html
17. trigger method.html

## Summary

This project is a practical introduction to jQuery. It helps you learn how to:
- select elements
- handle events
- manipulate content and styles
- animate elements
- work with AJAX

It is a great starting point for anyone who wants to practice jQuery step by step.
