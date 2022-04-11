Things you might not expect

### /api/user
- When registering a new user (with a username, password, email), usually you get a user object back. IF the system is set to "Instant" user confirmation, you still get a user, but the `special` field is temporarily set to the login token. You can thus check for whether the `special` field is non-empty, and skip to logging the user in and being fully done with registration
- Furthermore, if the system is set to "Instant" confirmation, the two confirmation code endpoints (`sendregistrationcode` and `confirmregistration`) are disabled, and you will get Forbidden http errors.

### /api/live/ws
- As explained on the https://github.com/randomouscrap98/contentapi/wiki/Errors page, critical errors will override your websocket request type (such as `ping`, `request`, `setuserlist`, etc) and close the websocket, **BUT**, non-critical errors are only indicated by filling out the `error` field. As such, if your websocket message handler assumes that any response with the proper type is valid, you will run into issues. You should check the `error` field, and if it's not empty, the result was an error.

### objects
- Many objects from the database are not fully deleted, and leave behind markers you can and will pick up in result sets, unless you filter them. `message`, `content`, and `user` are the main ones, basically anything with a `deleted` field. Deleted content is stripped of all information except the id and organizational data (like the `contentId` or `parentId`). If you do not want to see deleted objects, you can add the `!notdeleted()` macro to your searches.
- Speaking of `deleted`, you cannot delete anything by setting the `deleted` field, it is always readonly. Please use the deletion endpoints