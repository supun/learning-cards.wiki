### Create component with CLI

To generate a component, execute the following command.

`ng generate component YOUR_COMPONENT_NAME`

home.component.ts

```
import { Component, OnInit} from '@angular/core';

@Component({
  selector: 'app-home',
  templateUrl: './home.component.html',
  styleUrls: ['./home.component.css']
})
export class HomeComponent implements OnInit {

  constructor() { }

  ngOnInit() {
  }
}
```
Each component should be registered through the app.module to make it work.
This component reference is already added inside the `app.module.ts` as below.

```
import { BrowserModule } from '@angular/platform-browser';
import { NgModule } from '@angular/core';
import { FormsModule } from '@angular/forms';
import { HttpModule } from '@angular/http';
import { AppComponent } from './app.component';
import { RoutingModule } from './app.routing.module';
import { HomeComponent } from './components/home/home.component';


@NgModule({
  declarations: [
    AppComponent,
    HomeComponent
  ],
  imports: [
    BrowserModule,
    FormsModule,
    HttpModule,
    RoutingModule,
  ],
  providers: [],
  bootstrap: [AppComponent]
})
export class AppModule { }
```

To view the home.component via browser, add `<app-home>Loading HomeComponent content here ...</app-home>` inside the `app.component.html`.

Likewise, any component can be loaded by using their selector, inside the html.