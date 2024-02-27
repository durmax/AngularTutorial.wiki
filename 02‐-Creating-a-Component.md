# cli

`$ ng generate component calculator --skipTests `

OR

`$ ng g c calculator --skipTests` 


***************
# Manualy

1- create folder in app, name it server

2- ctraete server.component.html

3- ctraete server.component.ts

`import { Component } from '@angular/core';`

`@Component({`

  `selector: 'app-server',`

  `templateUrl: './server.component.html',`
 `})`

`export class ServerComponent {`

`}`


4- register the new component in AppModule

`import {serverComponent} from './server/server.component'`

`declarations: AppComponent, serverComponent`


5- use component


in the app.component.html (for example)
add a selector.
