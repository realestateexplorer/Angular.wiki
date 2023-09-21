### Editors
[https://stackblitz.com](https://stackblitz.com)

[https://alvarotrigo.com/blog/wait-1-second-javascript/](https://alvarotrigo.com/blog/wait-1-second-javascript/)
console.log("Executed now");

// 1 second delay
setTimeout(function(){
    console.log("Executed after 1 second");
}, 1000);

// Notice this!
console.log("Executed before the delay, but after the 1st console.log");


https://blog.hubspot.com/website/javascript-wait#:~:text=The%20setTimeout()%20function%20is,snippet%20after%20a%20specified%20delay.&text=The%20setTimeout()%20function%20accepts,milliseconds%20before%20executing%20the%20function.

setTimeout(myFunction, 1000); 
   
setInterval(myFunction, 1000); 
   

[Codevolution](https://www.youtube.com/watch?v=0eWrpsCLMJQ&list=PLC3y8-rFHvwhBRAgFinJR8KHIrCdTkZcZ)
### Interpolation
### Class:
public name = "codevolution"
greetUser() {
    return "Hello " + this.name
}
### Templ: 
{{2+2}}
{{name.length}}
{{name.toUpperCase()}}
{{greetUser()}}
### Property Binding
### Class:
public myID = "testId"
public isDisabled = true
### Templ: 
<input [id] = "myID" type = "text" value = "vishvas">
<input [disabled] = "isDisabled" id = {{myID}} type = "text" value = "vishvas">