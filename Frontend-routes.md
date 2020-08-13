My components are organized as follows:
* `Root`
  * `App`
    * `NavBar`
    * body components

The following routes, defined in App, will render components after NavBar.
* `/`
  * `Splash`
* `/login`
  * `SessionForm`
* `/signup`
  * `SessionForm`
* `feed`
  * `pinIndex`
    * `pinIndexItem` 
* `/users/:userId`
  * `profileComponent`
  * `pinIndex` 
    * `pinIndexItem`
  * `boardIndex`
    * `boardIndexItem`
* `/pins/new`
  * `pinForm`
* `/pins/:pinsId`
  * `pinShow`
* `/boards/new`
  * `boardForm`
* `/boards/:boardId`
  * `boardShow`
