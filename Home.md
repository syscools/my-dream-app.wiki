# Welcome to the my-dream-app wiki!
### Thu, Apr 06, 2017  1:06:18 AM
971f2a63c1a36b295cea3787282667e372ccb57d

So webpack successfully compiled but browser debug console shows errors saying cannot find BrowserAnimationsModule and the animation is not working. The fix is tricky as usual, in this order:

1. npm config set user 0
2. npm config set unsafe-perm true
3. npm install -g sm
4. npm install @angular/animations --save

And then everything works.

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

And then, **ng serve --host 0.0.0.0**. I started my container and exposed port in host something like:
````
docker run -it --net=host -v /c/Users/smeagol/Desktop/stargate:/stargate ubuntu bash
````
So, I open up browser and open http://192.168.99.100:4200 to view the page. I am using Windows 7 and Docker is not native here unlike in Linux. That is why, I have to exposed the networking interface into the container so that I can just access it from the Docker host. I also shared a folder between Docker host (boot2docker.iso) and Windows 7.