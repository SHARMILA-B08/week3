# week3
This project successfully converts a static portfolio into an interactive website using JavaScript. It demonstrates foundational JavaScript concepts required for front-end development and prepares the base for advanced topics such as APIs and frameworks.
** Project Documentatio**
Interactive Portfolio Website – Week 3 (JavaScript)
1. Project Overview

The goal of this project is to enhance a static portfolio website by adding interactivity using JavaScript.
JavaScript is used to manipulate HTML elements dynamically, handle user events, and improve user experience through animations and form handling.

This project demonstrates core client-side scripting concepts such as DOM manipulation, event handling, and reusable functions.

2. Technologies Used

HTML5 – Structure of the website

CSS3 – Styling and animations

JavaScript (ES6) – Interactivity and logic

Browser APIs – DOM, Events, Local Storage (optional)

3. File Structure
project-folder/
│
├── index.html        # Main HTML file
├── style.css         # CSS styling and animations
├── script.js         # JavaScript functionality
├── README.md         # Project overview and instructions
├── images/           # Images used in portfolio
└── screenshots/      # Output screenshots (optional)

4. JavaScript Concepts Used
4.1 DOM Selection

The document.querySelectorAll() method is used to select multiple elements from the DOM.

const reveals = document.querySelectorAll(".reveal");


Selects all elements with the class .reveal

Used for scroll-based animations

4.2 Scroll-Based Reveal Animation

A reusable function is created to reveal elements when the user scrolls.

function revealOnScroll() {
    reveals.forEach(el => {
        const top = el.getBoundingClientRect().top;
        if (top < window.innerHeight - 100) {
            el.classList.add("active");
        }
    });
}


Explanation:

getBoundingClientRect().top gets the element’s position

window.innerHeight checks viewport height

Adds the active class when the element enters the visible area

Enhances user experience using animation

4.3 Event Handling (Scroll Event)
window.addEventListener("scroll", revealOnScroll);
revealOnScroll();


Listens for the scroll event

Calls the reveal function dynamically

Ensures animation also runs on page load

4.4 Form Submission Handling
document.getElementById("contactForm").addEventListener("submit", e => {
    e.preventDefault();
    alert("Message sent successfully!");
    e.target.reset();
});


Explanation:

Prevents page refresh using preventDefault()

Displays success alert

Resets form fields after submission

Demonstrates basic form validation handling

5. Interactive Features Implemented

Scroll Reveal Animation – Elements appear when scrolling

Form Submit Handling – Contact form submission feedback

Dynamic Class Manipulation – CSS animation triggered using JavaScript

These features satisfy the requirement of at least 3 interactive elements.

6. Architecture & Logic Flow

HTML elements are marked with specific classes (.reveal)

JavaScript selects elements using DOM selectors

Events (scroll, submit) trigger functions

CSS classes are added dynamically to create effects

User interaction updates the UI without page reload

7. Testing & Validation
Test Cases
Test Case	Expected Result
Scroll page	Elements animate into view
Submit contact form	Alert message appears
Form submission	Page does not refresh
Reload page	Animations still function
8. Learning Outcomes

Through this project, I learned:

How JavaScript interacts with HTML via the DOM

Handling browser events like scroll and submit

Writing reusable JavaScript functions

Improving UI/UX using dynamic class changes

Debugging using console.log() and browser DevTools

9. Conclusion

This project successfully converts a static portfolio into an interactive website using JavaScript.
It demonstrates foundational JavaScript concepts required for front-end development and prepares the base for advanced topics such as APIs and frameworks.
