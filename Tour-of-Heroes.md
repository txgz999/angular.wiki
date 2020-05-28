* [Tour of Heroes app and tutorial](https://angular.io/tutorial)
  * [Routing](https://angular.io/tutorial/toh-pt5) [(read more)](https://angular.io/guide/router)
  * [Http Service](https://angular.io/tutorial/toh-pt6) [(read more)](https://angular.io/guide/http)

### Basics

```cmd
npm install -g @angular/cli
```

Basic Angular CLI Commands:
```cmd
ng new my-project
cd my-project
ng serve -o
```
```cmd
ng generate module/component/service
```

Notice what we create using `ng new` is an Angular workspace, which may contain multiple Angular projects. The src sub-folder contains an Angular project, the e2e sub-folder contains another Angular project.

Use `Input` decorator to members whose values is passed from parent component
```html
<app-hero-detail [hero]="selectedHero"></app-hero-detail>
```

Components should be lean and focused on supporting the view. Components shouldn't fetch or save data directly. They should focus on presenting data and delegate data access work to a service.

When you provide the service at the root level, Angular creates a single, shared instance of the service and injects into any class that asks for it.

routerLink vs href
```html
<a routerLink="/heroes">Heroes</a>
```
vs
```html
<a href="/heroes">Heroes</a>
```
href is html anchor tag attribute to navigate to another page. Here a new page will be loaded. RouterLink is used to achieve the same functionality but angular 2 or above are single page applications, where the page should not reloaded. RouterLink navigates to new Url and the component is rendered in place of router-outlet without reloading the page. https://www.quora.com/What-is-the-difference-between-the-href-and-routerLink

```html
<li *ngFor="let hero of heroes$ | async" >
```
The trailing $ sign of heroes$ is a convention that indicates it is an Observable, not an array. https://angular.io/guide/rx-library. It is called Finnish Notation, see [here](https://medium.com/@benlesh/observables-and-finnish-notation-df8356ed1c9b).

This application does not synchronize hero list at client side. Every time user switches tab, a new http request is sent out to server to get the new hero list.
```javascript
ngOnInit() {
    this.getHeroes();
}
```

### Template reference variables (#var)
* https://angular.io/guide/template-syntax#template-reference-variables--var-
* https://stackoverflow.com/questions/42677096/what-does-angular-2-hashtags-in-template-mean
* https://angular.io/tutorial/toh-pt6

Using the hashtag to create template reference variable to use in the template code along. It avoids the introduction of members in the class file. In the Tour of heroes application, the new hero input box is assigned with a template reference variable, when clicking the add button, the content of this input box is passed as parameter to the `add` method.
```html
<label>Hero name:
  <input #heroName />
</label>
<button (click)="add(heroName.value); heroName.value=''">add</button>
```

If we do not introduce this template reference variable, we have to add a member in the class file, then bind it to the input box.
```javascript
newName: string;

add2(): void {
  this.newName = this.newName.trim();
  if (!this.newName) { return; }
  this.heroService.addHero({ name : this.newName } as Hero)
    .subscribe(hero => {
      this.heroes.push(hero);
    });
  this.newName = "";
}   
```
```html
<label>Hero name:
  <input [(ngModel)]="newName" />
</label>
<button (click)="add2()">add</button>
```

Notice that ngOnInit cannot be used in service, see https://stackoverflow.com/questions/35110690/ngoninit-not-being-called-when-injectable-class-is-instantiated