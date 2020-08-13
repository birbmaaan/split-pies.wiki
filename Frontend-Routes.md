## Frontend Routes
Our components are organized as follows:

* `Root`
  * `App`
    * `NavBar`
    * (main component goes here)
    * `Footer`

The following routes, defined in `App`, will render components between `NavBar` and `Footer`.

* `/`
  * `Splash`
* `/signup`
  * `SessionForm`
* `/login`
  * `SessionForm`
* `/api/users/:userid`
  * `BillIndex`
    * `BillIndexItem`
      * `CommentIndex`
        * `CommentIndexItem`
  * `FriendIndex`
    * `FriendIndexItem`
  * `TransactionHistory`
    * `BillIndexItem`
       * `CommentIndex`
        * `CommentIndexItem`
* `/api/bills/new`
  * `BillForm`
* `/api/bills/:billId/edit`
  * `BillForm`

The following routes are potential routes given enough time.

* `/api/users/:userId/groups`
  * `groupIndex`
    * `groupIndexItem`