### Contents

   1. [Introduction](https://github.com/supun/learning-cards/wiki/Getting-Started/#introduction)
   2. [Installation](https://github.com/supun/learning-cards/wiki/Getting-Started/#installation)
   3. Creating your first application

### Introduction
   Angular is a fully component driven framework. Each component has its own html template where you can bind the data to this template through the respective component.Here is an example of a component that displays a simple string.
 
```
import { Component } from '@angular/core';

@Component({
  selector: 'my-app',
  template: `<h1>Hello {{name}}</h1>`
})
export class AppComponent { name = 'Angular'; }
```
Every component begins with an @Component decorator function that takes a metadata object. The metadata object describes how the HTML template and component class work together.

The selector property tells Angular to display the component inside a custom <my-app> tag in the index.html.

```
<my-app>Loading AppComponent content here ...</my-app>
```

The template property defines a message inside an `<h1>` header. The message starts with "Hello" and ends with {{name}}. At runtime, Angular replaces {{name}} with the value of the component's name property. 

### Installation