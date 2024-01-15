# 1- One and two way Data Binding

https://www.edureka.co/blog/angular-data-binding/


## One-way Data Binding
- Interpolation or String Interpolation=> {{}}

		<h1>{{title}}</h1>
		2 * 2 = {{2 * 2}}
		<div><img src="{{image}}"></div>



- Property binding=> []

		<div><img [src]="image"></div>
			
			
- Event binding=>	()

		<button (click)="goBack()">Go back</button>
		

## Two-way Binding

		<input [(ngModel)]="course.name" placeholder="name"/>
      
### capture the data with dollar sign event:
                <input (input)="onUpdateServerName ($event)">


### Important: FormsModule is Required for Two-Way-Binding!
in the app.module.ts file:
import { FormsModule } from '@angular/forms';