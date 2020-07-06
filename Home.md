* Max Koretskyi, [Exploring Angular DOM manipulation techniques using ViewContainerRef](https://indepth.dev/exploring-angular-dom-manipulation-techniques-using-viewcontainerref/)
> The second parameter read is not always required, since Angular can infer the reference type by the type of the DOM element. For example, if it’s a simple html element like span, Angular returns ElementRef. If it’s a template element, it returns TemplateRef. Some references, like ViewContainerRef cannot be inferred and have to be asked for specifically in the read parameter. Others, like ViewRef cannot be returned from the DOM and have to be constructed manually.
>
> In the Angular world a View is a fundamental building block of the application UI. It is the smallest grouping of elements which are created and destroyed together. Angular philosophy encourages developers to see the UI as a composition of Views, not as a tree of standalone HTML tags.

* Chris Hoffman, [The Complete Guide to Creating Symbolic Links (aka Symlinks) on Windows](https://www.howtogeek.com/howto/16226/complete-guide-to-symbolic-links-symlinks-on-windows-or-linux/)
* angular.io, [Creating Libraries](https://angular.io/guide/creating-libraries)
* Sanjiv Kumar, [Complete beginner guide to publish an Angular library to npm](https://medium.com/@esanjiv/complete-beginner-guide-to-publish-an-angular-library-to-npm-d42343801660)
* Alexis Hevia, [The magic behind npm link](https://medium.com/@alexishevia/the-magic-behind-npm-link-d94dcb3a81af) (use `npm root -g` to find your global node_modules directory) (Library support is added in Angular 6)
* [How to take advantage of symbolic links in Windows 10](https://www.techrepublic.com/article/how-to-take-advantage-of-symbolic-links-in-window-10/) (run `mklink /D "target folder" "source folder"` in cmd in the admin mode)

* Tomas Trajan, [The Best Way To Unsubscribe RxJS Observables In The Angular Applications!](https://blog.angularindepth.com/the-best-way-to-unsubscribe-rxjs-observable-in-the-angular-applications-d8f9aa42f6a0)

### Typescript
* https://codeburst.io/learn-the-basis-of-typescript-to-start-writing-angular-7c5eebf1ba6
* https://github.com/Microsoft/TypeScript/issues/18237

### Interceptor
* Michael Karen, [Top 10 ways to use Interceptors in Angular](https://blog.angularindepth.com/top-10-ways-to-use-interceptors-in-angular-db450f8a62d6)

### Redux
* [Tutorial: Building Redux in TypeScript with Angular](https://blog.ng-book.com/introduction-to-redux-with-typescript-and-angular-2/)
* [Angular Service Layers: Redux, RxJs and Ngrx Store - When to Use a Store And Why?](https://blog.angular-university.io/angular-2-redux-ngrx-rxjs/)
* Siva Vanapalli, [Ngrx Introduction and its basic setup with Angular](https://blog.imaginea.com/ngrx-introduction-and-its-basic-setup-with-angular/)

### General
* https://angular.io/tutorial
* https://blog.angular-university.io/
* http://ebooks.syncfusion.com/downloads/angular-succinctly/angular-succinctly.pdf