### PowerShell

[Install Azure PowerShell on Windows](https://learn.microsoft.com/en-us/powershell/azure/install-azps-windows?view=azps-11.0.0&tabs=windowspowershell&pivots=windows-psgallery)

[Azure Monitor documentation](https://learn.microsoft.com/en-us/azure/azure-monitor/)

[Manage Application Insights resources by using PowerShell](https://learn.microsoft.com/en-us/azure/azure-monitor/app/powershell)

### Ai

[Microsoft Azure](https://www.youtube.com/@MicrosoftAzure)

[Azure AI Studio deep dive demo](https://www.youtube.com/watch?v=Qes7p5w8Tz8)

Andrej Karpathy

[{1hr Talk} Intro to Large Language Models](https://www.youtube.com/watch?v=zjkBMFhNj_g)

### Microsoft Insights

[Logging, tracing and metrics: instrumentation in .NET and Azure - Alex Thissen - NDC London 2023](https://www.youtube.com/watch?v=CdcApjTBLEM)

### Angular 17

Monsterlessons Academy

[Angular 17 Features With Examples - You Must Know That](https://www.youtube.com/watch?v=GhNcPbm8w0k)

npx -p @angular/cli@17 ng version

npx -p @angular/cli@17 ng new --directory .

ng new [app-name] --standalone false

[https://github.com/monsterlessonsacademy/monsterlessonsacademy/tree/404-angular-17](https://github.com/monsterlessonsacademy/monsterlessonsacademy/tree/404-angular-17)

### Projects

[Learn Angular by Building Real World Apps - 5 Angular Applications from Scratch | 10 Hours](https://www.youtube.com/watch?v=EuJsvyFz2kA)

[Code Logic](https://www.youtube.com/@CodeLogicByPrajyot)

[Hospital Management System](https://www.youtube.com/playlist?list=PL1UHgDbN7Tm7k58pRITizSQIzsgEO3Ubr)

### GitHub

[Net Ninja](https://www.youtube.com/@NetNinja)

[Getting Started with GitHub Pages](https://www.youtube.com/watch?v=QyFcl_Fba-k)

[How to Deploy an Angular App to GitHub Pages (like a PRO)](https://www.youtube.com/watch?v=F3HbnbT1Maw)

### MEAN Stack

[Mean stack project from scratch](https://www.youtube.com/playlist?list=PLp50dWW_m40XVtnF0aWp3t1oJIl2lqWe4)

[https://github.com/arctutorials/angular-10-notes](https://github.com/arctutorials/angular-10-notes)

### Git
[Fireship](https://www.youtube.com/@Fireship)
[13 Advanced (but useful) Git Techniques and Shortcuts](https://www.youtube.com/watch?v=ecK3EnyGD8o)

[Using Git with Visual Studio Code (Official Beginner Tutorial)](https://www.youtube.com/watch?v=i_23KUAEtUM)

[How To Use GitHub + VSCode: Create a Repository & Merge Changes With a Pull Request](https://www.youtube.com/watch?v=eLmpKKaQL54)

[7 Git Tips To Overcome Your Fear of Version Control](https://www.youtube.com/watch?v=TPyfM8ns_MY)

[The EXTREMELY helpful guide to merge conflicts](https://www.youtube.com/watch?v=HosPml1qkrg)

### Test
[Angular Unit Testing Course](https://www.youtube.com/playlist?list=PL_euSNU_eLbcqJ6_Z3FOZJ8mLZ2oMFItV)

[https://github.com/leelanarasimha/Angular-Unit-Testing](https://github.com/leelanarasimha/Angular-Unit-Testing)

[1 / 41](https://www.youtube.com/watch?v=VnaDJOucT-4&list=PL_euSNU_eLbcqJ6_Z3FOZJ8mLZ2oMFItV)

### Editors
[https://stackblitz.com](https://stackblitz.com)

[https://alvarotrigo.com/blog/wait-1-second-javascript/](https://alvarotrigo.com/blog/wait-1-second-javascript/)
console.log("Executed now");

// 1 second delay
`setTimeout(function(){`
    `console.log("Executed after 1 second");`
`}, 1000);`

// Notice this!
console.log("Executed before the delay, but after the 1st console.log");


https://blog.hubspot.com/website/javascript-wait#:~:text=The%20setTimeout()%20function%20is,snippet%20after%20a%20specified%20delay.&text=The%20setTimeout()%20function%20accepts,milliseconds%20before%20executing%20the%20function.

setTimeout(myFunction, 1000); 
   
setInterval(myFunction, 1000); 
   

[Codevolution](https://www.youtube.com/watch?v=0eWrpsCLMJQ&list=PLC3y8-rFHvwhBRAgFinJR8KHIrCdTkZcZ)

[Angular-Tutorials](https://github.com/gopinav/Angular-Tutorials)

[Angular-Forms-Tutorial](https://github.com/gopinav/Angular-Forms-Tutorial)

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
<input bind-disabled = "isDisabled" id = {{myID}} type = "text" value = "vishvas">

### Event Binding
### Class:
public greeting = ""
onClick() {
    this.greeting = "welcome to codevolution"
}
onClick(event) {
    console.log(event)
    this.greeting = event.type
}
### Templ: 
<button (click) = "onClick()">Greet</button>
{{greeting}}
<button (click) = "onClick($event)">Greet</button>
<button (click) = "greeting = 'welcome Vishvas'">Greet</button>

### Template Reference Variable
### Class:
logMessage(value) {
    console.log(value)
}
### Templ: 
<input #myInput type = "text">
<button (click) = "logMessage(myInput.value)">Log</button>
<button (click) = "logMessage(myInput)">Log</button>

### Two Way Binding
### Class:
public name = ""
### Templ: 
<input [(ngModel)]="name" type = "text">
{{name}}

### Component Interaction
### Class Parent:
public name = "vishvas"
public message = ""
### Templ Parent:
<app-test (childEvent)="message=$event" [parentData] = "name"></app-test>
{{message}}
### Class Child:
@Input() public parentData
@Input('parentData') public name 
@Output() public childEvent = new EventEmitter()
fireEvent(){
this.childEvent.emit('Codevolution')
}
### Templ Child:
<h2 {{parentData}}></h2>
<h2 {{name}}></h2>
<button (click) = "fireEvent()" >Send Event</button>

### Fetch Data Using Http
### Class Service:
@Injectable
export class EmployeeService {
    private _url: string = "/assets/data/employees.json"
    constructor(private hppt: HttpClient)
    getEmployees(): Observable<IEmployee[]> {
        return this.http.get<IEmployee[]>(this._url)
        .catch(this.errorHandler)
        -------
        return [
            {"id": 1, "name": "Andrew", "age": 30},
            etc
        ]
    }
    errorHandler(error: HttpErrorResponse){
return Observable.throw(error.message || "Server error")
    }
}
### Interface for Service:
export interface IEmployee {
    id: number,
    name: string,
    age: number
}
### Class for List:
export class EmployeeListComponent implements OnInit {
public employees = []
public errorMsg
constructor(private _employeeService: EmployeeService ) {}

ngOnInit(){
    this._employeeService.getEmployees()
    .subscribe(data => this.employees = data,
    error => this.errorMsg )
}
}
### Templ for List:
<h3>{{errorMsg}}</h3>
<ul *ngFor="let employee of employees">
{{employee.name}}
</ul>