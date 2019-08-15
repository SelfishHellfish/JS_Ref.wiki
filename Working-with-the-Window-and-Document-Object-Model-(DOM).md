there exist several browser objects that may be accessed using javascript  
### the window object  
`console.log(x)` or `console.log(window.x)`, where x = innerHeight, outerHeight, innerWidth, outerWidth, localStorage, sessionStorage, document (the DOM), open etc.  
`localStorage.setItem('key1', 1000);`  
`console.log(localStorage.getItem('key1'))`  
`console.log(window)` for entire list  
### the location object  
`console.log(location)`  
### the DOM  
`console.log(document)`  
each html element is transformed into an object with its own properties, e.g. the content of the first element in the body can be accessed using  
`console.log(document.body.children[0].textContent)`  
element object properties can also be changed during execution, e.g. first element in first element in body    
`console.log(document.body.children[0].children[0].style.backgroundColor = 'red';`  
### traversing the DOM  
there are more effective ways of traversing the DOM than by specifying children. more manual methods, however, include:  
firstElementChild, lastElementChild, nextElementSibling, parentElement  
#### a better way  

