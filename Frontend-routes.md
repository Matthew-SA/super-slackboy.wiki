* `Root`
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

* `/chat` (should this be divided into channel / conversation?)
  * MessageIndex
    * MessageItem

* `/users/:userId`
  * ProfileComponent

* `/messages/new`
  * MessageForm

* `/messages/:messageId`
  * MessageShow

* `/messages/:messageId/edit`
  * MessageForm

* `/channels/


