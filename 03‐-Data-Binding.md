https://www.edureka.co/blog/angular-data-binding/

https://angular.dev/guide/templates


# One-way Data Binding
## Interpolation or String Interpolation=> {{}}

		<h1>{{title}}</h1>
		2 * 2 = {{2 * 2}}
		<div><img src="{{image}}"></div>



## Property binding=> []="expiration"

		`<div><img [src]="image"></div>`
----
`[class.sale]="onSale"`

Angular adds the class when the bound expression, onSale is truthy, and it removes the class when the expression is falsy—with the exception of undefined.
			
			
## Event binding=> ()="expiration"

		<button (click)="goBack()">Go back</button>
Or we can write an expiration between '':	
	
		<button
		class="btn btn-primary"
		[disabled]="isDisabled"
		(click)="username = ''">Reset User</button>
      
**Capture the data with dollar sign event:**

In html:

		<input (input)="onUpdateServerName ($event)">
In the class:

		onUpdateServerName (event: Event) {
		this. serverName = (<HTMLInputElement>event.target).value;
		}
		

# Two-way Binding

## syntax

https://angular.dev/guide/templates/two-way-binding

`<app-sizer [(size)]="fontSizePx"></app-sizer>`

## in forms
		<input [(ngModel)]="course.name" placeholder="name"/>


### Important: FormsModule is Required to use ngModel for in Two-Way-Binding!
in the app.module.ts file:
import { FormsModule } from '@angular/forms';