ng2-idle
* https://github.com/HackedByChinese/ng2-idle
* https://hackedbychinese.github.io/ng2-idle/
* https://github.com/HackedByChinese/ng-idle/wiki/Idle-and-Idleprovider

> setIdle(seconds: integer, default is 20min): After this amount of time passes without the user performing an action that triggers one of the watched DOM events, the user is considered idle. 

> setTimeout(seconds: integer, default is 20s): The amount of time the user has to respond (in seconds) once the user is in the idle status. If no action is performed within that period the user is considered timed out. If you only want to detect user's action that ends the idle status, then set this value to 0 or false to disable this feature. 

* npm install --save @ng-idle/core 
* modify app.module.ts
```javascript
import { NgIdleModule } from '@ng-idle/core'; 
```
```javascript
imports: [
  BrowserModule,
  NgIdleModule.forRoot()
],
```
* modify app.component.ts
```javascript
import {Idle, DEFAULT_INTERRUPTSOURCES} from '@ng-idle/core';
```
```javascript
constructor(private idle: Idle) {
  // sets the default interrupts, in this case, things like clicks, scrolls, touches to the document
  idle.setInterrupts(DEFAULT_INTERRUPTSOURCES); // this setting determines what actions are considered for none-idling.

  idle.setIdle(5); // user will be in idle status when not performing action in 5 seconds
  idle.setTimeout(0); // never timeout, i.e. user in idle status forever until he performs some action

  idle.onIdleEnd.subscribe(() => {
    // happens when user performed some action that caused him exiting from the idle status
    // this is the proper place to inform server to keep the user alive
  });

  idle.watch();

}
```

We can use the `watch` and `stop` methods to toggle the running of the idle service, but we cannot call `watch` for a running service or call `stop` for an already stopped service. So when we call these methods, if we are not sure of the current status of the service then better check it first:
```javascript
if (this.idle.isRunning()) this.idle.stop();
```
```javascript
if (!this.idle.isRunning()) this.idle.watch();
```

