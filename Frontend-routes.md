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
  * `PinIndex`
    * `PinIndexItem` 
* `/users/:userId`
  * `ProfileComponent`
  * `PinIndex` 
    * `PinIndexItem`
  * `BoardIndex`
    * `BoardIndexItem`
* `/pins/new`
  * `PinForm`
* `/pins/:pinsId`
  * `PinShow`
* `/boards/new`
  * `BoardForm`
* `/boards/:boardId`
  * `BoardShow`
