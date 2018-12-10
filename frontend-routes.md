Components are organized as follows:

* `Root`
  * `App`
    * `NavBar`
    * Main Content
    * `Footer`

The following routes, defined in `App`, will render components between `NavBar` and `Footer`.

* `/` 
  * `Splash`
  * `SessionForm`
* `/signup` 
  * `UserForm`
* `/dashboard`
  * `UserShow`
  * `BillForm`
  * `TotalBalance`
  * `BillsIndex`
* `/activity`
  * `BillsIndex`
* `/friends/:friendId`
  * `BillForm`
* `/all`
  * `BillsIndex`
  * `BillForm`