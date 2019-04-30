Components
   * `Root`
     - `App`
       * `NavBar`
       * Main-Component
       * `Footer`

These following routes will be defined in `App` and will render components between `NavBar` and `Footer`.

* `/`
     * `Main Page`
* `/login`
     * `SessionForm`
* `/signup`
     * `SessionForm`
* `/feed`
     * `PicIndex`
          - `PicIndexItem`
* `/users/:userId`
       * `ProfileComponent`
       * `PicIndex`
       * `PicIndexItem`
* `/pics/new`
     *`UploadPicForm`
*`/pics/:picId`
     *`PicShow`



