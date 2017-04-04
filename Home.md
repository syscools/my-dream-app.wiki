# Welcome to the my-dream-app wiki!
### Wed, Apr 05, 2017  7:50:27 AM
Today I did the following things:
1. Start f2ftestshell docker container
2. npm install -g @angular/cli
3. ng new my-dream-app
4. cd my-dream-app
5. ng serve

I modified src/app/app.component.ts to become:
````
import {
  Component,trigger,state,style,transition,animate,keyframes
} from '@angular/core';

@Component({
  selector: 'app-root',
  template: `<button [@myTrigger]='state'>Respect HTML</button>`,
  styles: [],
  animations: [
    trigger('myTrigger',[
      //state()
      //transition()
    ])
  ]
})
export class AppComponent {
  state: string = "small";
}
````

And then, **ng serve --host 0.0.0.0**