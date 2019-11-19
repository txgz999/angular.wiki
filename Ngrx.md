### Ngrx Flow

![](https://miro.medium.com/max/1262/1*wO1_IJX7dZgwjlouDyL3Ng.png)

![](https://www.codemag.com/Article/Image/1811061/image4.PNG)

Bilal Haidar, [Angular and the Store](https://www.codemag.com/Article/1811061/Angular-and-the-Store)

Santiago García da Rosa, [Angular: NGRX a clean and clear Introduction](https://medium.com/frontend-fun/angular-ngrx-a-clean-and-clear-introduction-4ed61c89c1fc)

![](https://miro.medium.com/max/3388/1*1RfsOa1RzbyM62pbjBJqDA.png)

### Key Elements
* store: contains application state, and provides a dispatch method for informing the actions, and a select method to get state through selectors
* selector: read-only function to get state from store 
* action: a data structure that describes action type and related data
* reducer: pure function, having action and current store state as input, and return a new state
* effect: listens to action. When occurs, perform side effects through services (e.g. communicate to server)

Reducers and effects both handle actions. Reducers are responsible to update state, whereas effects are responsible to perform side effects. But how can they coordinate their work? Say an effect gets a worker list, how can it give to a reducer to store that list as state? Through actions: the effect dispatches an action with worker list as payload to the reducer after the effect finishes its task.

### State
The store contains application states. States can be any business objects.
```javascript
// store/state/user.state.ts
import { IUser } from '../../models/user.interface';

export interface IUserState {
    users: IUser[],
    selectedUser: IUser
};

export const initialUserState = {
    users: null,
    selectedUser: null
};
```
```javascript
// store/state/app.state.ts
import { IUserState, initialUserState } from './user.state';

export interface IAppState {
    userState: IUserState;
}

export const initialAppState = {
    userState: initialUserState
}

export function getInitialAppState(): IAppState {
    return initialAppState;
}
```

### Actions
```javascript
// store/actions/user.actions.ts
import { Action } from '@ngrx/store';
import { IUser } from '../../models/user.interface';

export enum EUserActions {
  GetUsers = '[User] Get Users',
  GetUsersSuccess = '[User] Get Users Success',
  GetUser = '[User] Get User',
  GetUserSuccess = '[User] Get User Success'
}

export class GetUsers implements Action {
    public readonly type = EUserActions.GetUsers
}

export class GetUsersSuccess implements Action {
    public readonly type = EUserActions.GetUsersSuccess;
    constructor(public payload: IUser[]) {}
}

export class GetUser implements Action {
    public readonly type = EUserActions.GetUser;
    constructor(public payload: number) {}
}

export class GetUserSuccess implements Action {
    public readonly type = EUserActions.GetUserSuccess;
    constructor(public payload: IUser) {}
}

export type UserActions = GetUsers | GetUsersSuccess | GetUser | GetUserSuccess;
```

### Reducers
```javascript
// store/reducers/user.reducers.ts
import { IUserState, initialUserState } from '../state/user.state';
import { EUserActions, UserActions } from '../actions/user.actions';

export const userReducers = (
    state: IUserState = initialUserState,
    action: UserActions
) => {
    switch (action.type) {
    case EUserActions.GetUsersSuccess:
        return {
            ... state,
            users: action.payload
        };

    case EUserActions.GetUserSuccess:
        return {
            ... state,
            selectedUser: action.payload
        };

    default:
        return state;
    }
};
```
```javascript
// store/reducers/app.reducers.ts
import { ActionReducerMap } from '@ngrx/store';
import { IAppState } from '../state/app.state';
import { userReducers } from './user.reducers';

export const appReducers: ActionReducerMap<IAppState, any> = {
    userState: userReducers
};
```
### effects
```javascript
// store/effects/user.effects.ts
import { Injectable } from '@angular/core';
import { Effect, ofType, Actions } from '@ngrx/effects';
import { UserService } from 'src/app/services/user.service';
import { IAppState } from '../state/app.state';
import { Store } from '@ngrx/store';
import { GetUsers, EUserActions, GetUsersSuccess } from '../actions/user.actions';
import { of } from 'rxjs/';
import { switchMap } from 'rxjs/operators';

@Injectable()
export class UserEffects {
  constructor(private _userService: UserService,
    private _actions: Actions, // class Actions<V = Action> extends Observable<V>
    private _store: Store<IAppState>
  ) {}

  @Effect()
  getUsers$ = this._actions.pipe(
      ofType<GetUsers>(EUserActions.GetUsers),
      switchMap(() => of(new GetUsersSuccess(this._userService.GetUsers())))
  );
}
```

### Selectors
```javascript
// store/selectors/user.selectors.ts
import { createSelector } from '@ngrx/store';
import { IAppState } from '../state/app.state';
import { IUserState } from '../state/user.state';

export const selectUserList = createSelector(
  (state: IAppState) => state.userState,
  (state: IUserState) => state.users
);
```

## Store
The store is the container of states, and can be injected into the constructor of a component as follows:
```javascript
// app.component.ts
import { Store, select } from '@ngrx/store';
...
export class AppComponent implements OnInit {
  ngOnInit(): void {
    this._store.dispatch(new GetUsers);
  }

  constructor(private _store: Store<IAppState>) {}
  users$ = this._store.pipe( select(selectUserList) );
}
```
As we see the store object has type `Store<T>` where `T` is the type of the state. 
```html
// app.component.html
<ul>
  <li *ngFor="let user of users$ | async ">
    {{ user.name }}
  </li>
</ul>
```

### Setup
```javascript
// app.module.ts
import { StoreModule } from '@ngrx/store';
import { EffectsModule } from '@ngrx/effects';
import { appReducers } from './store/reducers/app.reducers';
import { UserEffects } from './store/effects/user.effects';
import { UserService } from './services/user.service';
...

@NgModule({
  declarations: [
    AppComponent
  ],
  imports: [
    BrowserModule,
    AppRoutingModule,
    StoreModule.forRoot( appReducers ),
    EffectsModule.forRoot([ UserEffects ])
  ],
  providers: [ UserService ],
  bootstrap: [AppComponent]
})
export class AppModule { }
```

### Resources
* https://ngrx.io/guide/store
* https://stackoverflow.com/questions/40599496/why-is-a-redux-reducer-called-a-reducer