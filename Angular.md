# Pipes
Pipes is a way of formatting output:
- uppercase
- currency
- date
- etc

![image](https://github.com/user-attachments/assets/2dac76d2-55d9-426c-8452-a402fe59872b)



Here is [details of pipes](https://v17.angular.io/api/common#pipes) in Angular.


# Async
fetch() ==> Promise; one-off async result
subscribe() ==> Observable; continuous stream of emitted values



=============================================================================


Angular:
What does $ is used for in $event 

<button (click)="onVerboseToggle($event)">{{label()}}</button>

A: $event is an event registered by browser

What's the difference between " and ' in attributes? e.g.

<input type='number' [(ngModel)]="salary">

What does [] mean in element? e.g. 

<input type='number' [(ngModel)]="salary">

<div [hidden]='verbose'>


{{}}, [] and () are Angular data binding syntax:
	- {{}} ==> element's content data binding. E.g: 
	
	<div>Nationality: {{nationality}} </div>
	- [] ==> element's attribute data binding. E.g:
	<div [hidden]='verbose'>
	
	- () ==> element's event data binding. e.g:
	
	<button (click)="onVerboseToggle($event)">{{label()}}</button>
	
<div [class.emphasis] = "salary >= 40000"> ==> apply CSS style if salary > 40000

Posibility of 'undefined' must appear in both  .ts and .html files:
Html:
<div>Company car: {{companyCar?.make}}</div>
.ts:
companyCar?: Car; // ? means it might be undefined

> ? ==> optional chaining operator. If an object exists, display it. If not, continue without error. So companyCar?.make == companyCar != null ? companyCar.make : null.



[ () ] ==>  'banana in a box': 2-way data binding
[ ] ==> one way from model (code) to UI. Not UI to model.
( ) ==> one way from UI to model. Not model to UI.
ngModel ==> directive, i.e. object in library (@angular/forms) that tracks changes and injects additional behaviour when a change happens both in UI and model. If your component is a standalone component, then you need to specify the import of FormsModule in the component:

import { FormsModule } from '@angular/forms';

imports: [FormsModule],



value, click, change, hidden, style, class ==> standard html attribute



( change ) ==> change event from html, e.g. change the text in a text box


*ngIf = "salary > 40000"
<ng-template [ngIf]="salary > 40000">
…
</ng-template>

Use … then…else to show options what to display with # as Angular id identifier:

<div *ngIf="salary > 40000; then hiTaxTemplate2 else loTaxTemplate"></div>
<ng-template #hiTaxTemplate2>
    <div style="color:orange">[You earn too much mate]</div>
</ng-template>
<ng-template #loTaxTemplate>
    <div style="color:green">[Salary is {{40000 - salary}} below the tax threshold]</div>
</ng-template>


These are 2 ways of defining for loop in html with Angular (same result): *ngFor or ngFor
<div>Skills (syntax 1):
    <ul>
        <li *ngFor="let s of skills; let i=index">
            [Skill {{i+1}}] {{s}}
        </li>
    </ul>
</div>
<!-- ngFor syntax 2 - Defining for-loop in an ng-template tag -->
<div>Skills (syntax 2): 
    <ul>
        <ng-template ngFor let-s [ngForOf]="skills" let-i="index">
            <li>[Skill {{i+1}}] {{s}}</li>
        </ng-template>
    </ul>
</div>

index, first, last, even, odd are pseudo variables that can be used for loop.


2 Syntax for switch by using *ngSwitch or ngSwitch in html:
<div>
    Country:
    
    <!-- ngSwitch syntax 1 - Shortcut syntax, Angular puts branches inside ng-template tags implicitly -->
    <span [ngSwitch]="nationality">
        <span *ngSwitchCase="'Norge'">Norway</span>
        <span *ngSwitchCase="'UK'">UK</span>
        <span *ngSwitchDefault>[Other country]</span>
    </span>
</div>
<div>
    Dialling code:
        
    <!-- ngSwitch syntax 2 - Defining branches explicitly in ng-template tags -->
    <span [ngSwitch]="nationality">
        <ng-template [ngSwitchCase]="'Norge'">+47</ng-template>
        <ng-template [ngSwitchCase]="'UK'">+44</ng-template>
        <ng-template ngSwitchDefault>[Other dialling code]</ng-template>
    </span>
</div>








