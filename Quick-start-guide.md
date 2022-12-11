## Preface

The entire guide uses relative paths. If your contentapi instance is hosted at `http://localhost:5000`, then a path like `/api/user` will be at `http://localhost:5000/api/user`.

The guide assumes you have a user account. Later, the guide may go over how to create a user account.

The entire API works with JSON, both for posting and retrieving data. You'll want to make sure you set the header `Accept: application/json` all the time, and `Content-Type: application/json` on POST requests.

Contentapi is meant to be hosted behind HTTPS, make sure you can connect to https endpoints. This also means that any "plaintext" passwords you see being sent will actually be encrypted

The API returns proper HTTP status codes. If you try to write to something that doesn't exist, you will get **404**. If you do not have permission, you will get **403**. If your token expires, you will get **401**. If you use the wrong verb for an endpoint (GET/POST), you'll get **405**. If you post incorrect data in some way that the API can't understand, you'll get **400**. Finally, if you do something crazy that the frontend didn't expect, you may get a **500**. In the last case, you may not get JSON back from the server.


## Let's go

### Login
First, you'll probably want to get a session token. You can read a lot of data from the API without a session, but you can't write ANYTHING without one.

Assuming you already have a user account, make a **POST** request to `/api/user/login` with data like:
```json
{
   "username":"YourUserName",
   "password":"YourPlaintextPassword"
}
```
contentapi is meant to be behind HTTPS, so your password is not sent in the open.

This will return a json string that represents your session, your "token". From here on, you'll need to pass this token in the `Authorization` header of your requests as a 'Bearer', whether GET, POST, etc. Bearer just means you prefix it with 'Bearer', like so:
`Authorization: Bearer ABCDEFG184903.WHATEVER`

By default, your token lasts probably a week. You can make it last longer by setting `"expireSeconds" : 7776000` in your login request (90 days, but you can set whatever value you want).

### Who are you?
Now that you have a session token, let's see who you are. This will also tell you if your token is expired (you'll get an error on this page if so). Make a **GET** request to `/api/user/me`. You will get back json like:
```json
{
  "id": 0,
  "username": "string",
  "avatar": "string",
  "special": "string",
  "type": 1,
  "createDate": "2022-12-11T05:56:34.064Z",
  "createUserId": 0,
  "super": true,
  "registered": true,
  "deleted": true,
  "groups": [
    0
  ],
  "usersInGroup": [
    0
  ]
}
```
but with all the fields filled out of course. You can use this to display the current logged in user, their avatar, etc. 

### Files
Files are indicated by a "hash", a unique sequence of characters. You can get the image itself from `/api/file/raw/<hash>?size=100&crop=true`. For instance, if your `avatar` field is `abcde`, the link to a 200 pixel square thumbnail is `/api/file/raw/abcde?size=200&crop=true`. Fullsize is `/api/file/raw/abcde`.

