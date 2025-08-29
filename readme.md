

### 6. Answer the following questions clearly:

1. What is the difference between **getElementById, getElementsByClassName, and querySelector / querySelectorAll**?
answer:
getElementById select only single  elements depends on its unique ID. so it will return only when the id will be match but 
getElementsByClassName Selects multiple elements that have  the same class name and It will return the collection of  elements that have the same className.

querySelector Select the first element that are same in  CSS selector but querySelectorAll selects all elements that match the CSS selector and returns them as a list way.


2. How do you **create and insert a new element into the DOM**?
Answer:

At first we have to create the element by let new = document.createElement("name").than we have to set its content by using the name of the element .innerText (new.innerText) and the we have to insert it using container.appendChild(new) where container contains document.getElementById("container"); 




3. What is **Event Bubbling** and how does it work?

Answer: Event bubbling means when we Click on something a button in a page than the button will work first  than the react will happen in the box that button contains and than the whole page untill we stop.In short bubbling is the process where the child will be called first than the parents will be called




4. What is **Event Delegation** in JavaScript? Why is it useful?

Answer:
Event Delegation is a method  where we use only  one event listener to a parent element rather than  adding multiple listeners to every child element.When a child element is clicked , the event bubbles up to the parent, and than the parent listener  detect which child is clicked .






5. What is the difference between **preventDefault() and stopPropagation()** methods?

Answer:
preventDefault() use to stop the browsers loading behavior .for example when we click on submit button or click any button browser will take a reload but using preventDefault() it will stop that reload.

stopPropagation() is used to stop the event into child .For example : if we click a button inside a box it will create bubble until we stop that but using stopPropagation() will stop the event on the button that is clicked

