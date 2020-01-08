* `Root`
  * Login / SignUp
  * App
    * Header
    * Main
    * Left Bar
    * Right Bar
    * Footer

The following routes, defined in `App`, will render components between the border bars listed above.

* `/`

* `/login`
  * SessionForm

* `/signup`
  * SessionForm

* `/channel` 
  * MessageIndex
    * MessageItem

* `/conversation` 
  * MessageIndex
    * MessageItem

* `/users/:userId`
  * ProfileComponent