# Frontend Routes

Components are organized as follows:

* `Root`
  * `App`
    * `NavBar`
    * (main component goes here)
    * `Footer`

The following routes, defined in `App`, will render components between `Navbar` and `Footer`.

* `/` (logged out)
  * `Splash`
* `/` (logged in)
  * `CheckinIndex`
    * `CheckinIndexItem`
* `/login`
  * `SessionForm`
* `/signup`
  * `SessionForm`
* `/users/:userId`
  * `ProfileComponent`
  * `CheckinIndex`
    * `CheckinIndexItem`
* `/beers`
  * `BeerIndex`
    * `BeerIndexItem`
* `/beer/new`
  * `BeerForm`
* `/beer/:beerId`
  * `BeerShow`
  * `CheckinIndex`
    * `CheckinIndexItem`
* `/beer/:beerId/edit`
  * `BeerForm`
* `/beer/checkin`
  * `CheckinForm`



