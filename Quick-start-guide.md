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

### Content
Everything in the API is 'content', which can then have comments on them. So chatrooms are just "content", and chat messages are comments on that content. Pages, blogs, files, it's all content (so yes, you can comment on files). Content can have a parent content, or be an "orphan" with parent 0. Content has settable CRUD permissions, per user, per group, global, etc (similar to unix, but more granular). So, you might not have access to all content, and you can create and use content that only a select few people have access to, and organize it how you wish. The API keeps track of changes to content, so you can restore old copies. 

### Requesting data
Let's get some content. We'll use the request endpoint, which is a complex endpoint made to allow retrieving arbitrary data. Instead of being restricted by an API that assumes what you need, you ask for exactly what you need using an sql-like syntax. It's not GraphQL, but it's close enough.

First, let's get all content at the root level that has a contentType of 1, which indicates it is a normal page. You can find all content types at `/api/request/about`. That is a full list of all types, all macros, and all constants used in the request endpoint. 

All "requests" are **POST**, because the request format is complex. **POST** the following to `/api/request`:
```json
{
   "requests" : [
      {
         "type":"content",
         "fields":"*",
         "query":"contentType={{1}} and parentId={{0}}"
      }
   ]
}
```
This will return an object with a lot of fields, something like:
```json
{
  "search": {
    "values": {},
    "requests": [
      {
        "name": "string",
        "type": "string",
        "fields": "string",
        "query": "string",
        "order": "string",
        "limit": 0,
        "skip": 0
      }
    ]
  },
  "databaseTimes": { "something" : 50.5 },
  "objects": {
    "content": [ { /*this is important*/ } ]
  },
  "totalTime": 0,
  "nonDbTime": 0,
  "requestUser": 0
}
```
You can ignore most of the data if you don't want it: your request data will be in `objects.content`, which is an array of your results. Results are limited to a maximum of 1000 items. 

Note that it's called "content" because you asked for `"type":"content"`. Your request had stuff like `{{1}}`, this is a literal value. There are restrictions on literal values, but you should be able to use them for most things. The `query` part allows you to make arbitrary restrictions on the request. You can compare fields against literals using standard comparisons like `=`, `!=`, `<`, `>`, `<=`, `>=`, as well as SQL-like things such as `LIKE`, `NOT LIKE`, `IN`, `NOT IN`, etc. You can also call macros the API provides (more info on that eventually).

All requestable types, such as `content`, and their data formats, are available in `/api/request/about`. You can visit the request about in your browser, it's just JSON. The formats and constants are near the bottom of the data structure.

### Real world queries
OK let's use more advanced features of the API. Assuming we have a room (content) we care about, say `id=384`, let's get the last 30 comments on that page and all user data associated. While we're at it, let's get the room itself so we can display the title and description:

```json
{
  "values": { 
    "roomId" : 384
  },
  "requests" : [
    {
      "type" : "content",
      "fields" : "id,name,description",
      "query" : "id=@roomId"
    },
    {
      "type" : "message",
      "fields" : "*",
      "query" : "!basiccomments() and contentId=@roomId",
      "order" : "id_desc",
      "limit" : 30
    },
    {
      "type" : "user",
      "fields" : "*",
      "query" : "id in @message.createUserId or id in @message.editUserId"
    }
  ]
}
```
Remember, you **POST** this to `/api/request`. Your results will be in `objects.content`, `objects.message`, and `objects.user`. 

This looks complicated, but it shows off all the features of the request endpoint AND gets you data you might actually use. 

First, see that we can define values for reuse in queries. You can also define more complicated values here than just scalar literals: for instance, your value could be a list of ids, like `"myIds" : [1, 2, 3]` and you can query for `id in @myIds` somewhere. You use the `@` to denote a value. 

Next, notice we can limit the fields we request. Some fields are expensive to compute, or very big. I would suggest only requesting the fields you want, rather than "*" (which is all) for the best performance.

In our "message" request, we call a macro `!basiccomments()`. This is a preconstructed query block which removes deleted comments and 'module messages', which you don't have to worry about. You'll also notice we set the order and limit in this query: in the API, messages ids are always incrementing, so sorting by `id_desc` gives you the latest messages. Then we limit to just 30 results. Again, the max is 1000. You can page through results by using `skip` along with `limit`. 

Finally, perhaps the most important feature: notice that in the `user` query, we use `@message.createUserId`. This showcases that the API stores previous results in the `values` dictionary for use in later queries, and it does automatic flattening for fields. So, this user query gets you all users who created or edited the comments you asked for. You may see this called **chaining** in other documentation.