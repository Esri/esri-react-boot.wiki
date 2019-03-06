## Redux

The project includes Redux which is used to manage state that may be needed by many components throughout the application. The `src/reducers` folder contains JS files structured using a form of the _Ducks_ methodology.

For more on Redux please visit their homepage: https://redux.js.org/
You can also view the Ducks proposal here: https://github.com/erikras/ducks-modular-redux

## Redux-Saga
Also included, is Redux-Saga which is used to manage side-effects or _effects_ in React. These are async actions that from through Redux but then can run independently. These effects likely update data in the Redux Store. An alternative to this is Redux-Thunk.

For more info on Redux-Saga please visit their github: https://github.com/redux-saga/redux-saga