There is (as of writing) another endpoint in contentapi which lets you build basic chat programs far more simply, or in less capable environments. Located at `/api/small`, it is a collection of endpoints to login, check your token, search, post comments, and listen for comments. Just enough to build a working chat client. More may come later.

All endpoints produce **csv** to make parsing easier, and all endpoints are **GET** (even ones that would normally be POST). To make life easier, the `search`, `post`, and `chat` endpoints all return the same set of columns. Those columns can currently be found here: https://github.com/randomouscrap98/contentapi/blob/master/contentapi/Controllers/SmallController.cs#L88, or if the line number changes, look for `GenericMessageResult`. The columns are 1 to 1 in the same order as the fields in that class.


## Quickstart
The basic steps are:
- Login and get a token using `/api/small/login`
- Search for a room by name to get the id using `/api/small/search`
- Start listening to the room using `/api/small/chat`
- Post in the room using `/api/small/post/<roomid>`

A reminder that you can always test the API directly using `/api/swagger/index.html`. The API is mostly self-describing through swagger. You can find a relatively simple implementation in https://github.com/randomouscrap98/lowcapi/tree/main/python

## Full runthrough
If you are confused at any point, there is a full example of each of these actions in https://github.com/randomouscrap98/lowcapi/tree/main/python. The name of each section should match the name of a python script in that directory which does the same thing.
### Auth
- Send a **GET** request to `/api/small/login?username=<username>&password=<password>`. The result is your token
- For all future requests, add this header: `Authorization: Bearer <token>`. That's the header **Authorization** with a value of `Bearer[space]<token>`. This will authenticate you and give you access to posting and your private rooms
  - Example: `Authorization: Bearer abc123.jkfdlasj3123.fdsklf3421`
- At any time, you can send a **GET** request to `/api/small/me` to get your current username and avatar. You will need the avatar to produce proper messages for the standard frontends
### Search
- Send a **GET** request to `/api/small/search?search=%25abc%25`, replacing abc with any search text you want. We surround the search with `%25` so it will find results with abc anywhere in the title, not an exact match. You could do `abc%25` to search for rooms that **start* with abc
  - If you already have a roomID and want to verify that it's valid (perhaps it came from the user), send a **GET** request to `/api/small/search?id=<roomid>`. You will **not** get a 404, instead you'll simply get an empty list if nothing was found, same as if you searched for text no room has.
### Listen
- With a room ID in hand, begin by requesting the last 30 or so messages from that room. You do this by sending a **GET** request to `/api/small/chat?rooms=<roomid>&mid=-1&get=-30`. 
  - You can listen to multiple rooms at once; here we send only a single value
  - mid -1 is the **last message in the room** at the time of request.
  - The mid is the "pivot point" for searching. It will either retrieve messages strictly before or after the message with this mid based on the get parameter
  - get -30 means get the 30 messages BEFORE the last message. The API handles the special case of negative get and mid=-1, making sure you still receive the very last message in the room (remember, mid is usually **not** included in the results, except for that special case of get being negative and mid=-1). 
    - To retrieve 30 messages AFTER mid, simply make get positive 30
- Assuming the room has any messages, you will immediately receive the csv for those messages along with some rows indicating the userlist and event ID. You can ignore those, or use them to output a userlist (see the `render` method in https://github.com/randomouscrap98/lowcapi/blob/main/python/listen.py)
- Make sure to keep track of the **maximum message id** you get from this endpoint. You will use it to continuously poll the `/api/small/chat` endpoint for new messages
- With your new max mid calculated and messages presumably output to the screen, you can now start your listen loop. The `/api/small/chat` endpoint will "block" if it doesn't find any messages, so you can loop on the request without issue (though a timeout should be set if a network error occurs, and any 400 errors should probably end the program).
- Repeatedly query `/api/small/chat?rooms=<roomid>&mid=<mid>&get=30`, outputting the results. Each result should include a userlist; you can ignore userlists that are the same as the one you already output. 
### Post
- Send a **GET** request to `/api/small/post/<roomid>?values[m]=12y2&values[a]=<youravatar>&message=<yourmessage>` to send messages to a particular room
  - It is good etiquette to send the `values[m]` and `values[a]` fields, even if your chat doesn't display avatars or parse the 12y2 markdown. The 2 main web-based frontends (including the one builtin to contentapi, which serves as an example/blueprint) both utilize these values, and your messages will not render properly if you don't send these
  - The avatar field is part of the result from `/api/small/me`. It is usually a small 5 character field, though sometimes it is a proper name depending on circumstances. It is not STRICTLY required, but chat searches in the future will return uneven results if you don't include it: messages sent from frontends will display the historically accurate avatar for that time, but messages sent from a poorly-behaving frontend will instead show either a blank image or the avatar the user currently has, which can be confusing when scanning through historical messages. People often use the avatar to know how "old" a message is.
  - If you do not want to query for your own avatar on every posted message, you can instead query for it at the start and keep resending the same value. Although this will be inaccurate if you change your avatar while the chat program is running, it's better than nothing...

## Csv fields
Recall that the csv fields are 1 to 1 with the `GenericMessageResult` in https://github.com/randomouscrap98/contentapi/blob/master/contentapi/Controllers/SmallController.cs. I will be using the proper names for the fields, you will need to check the actual field number in the csv (it may change).
- `contentTitle` - The full title for the content (room) housing this message. This is useful if you perhaps writing a multi-room client and want to display the titles of rooms which group the messages. This prevents you from having to perform a secondary search to retrieve room information
- `username` - The username for the user who sent the message. 
- `message` - The full message text
- `datetime` - The **create date** of the message. It is ALWAYS the create date, even if the message has been modified
- `module` - The API supports special system messages which come from "modules". These are stored and sent along with regular comments. This field gives the name of the module. This is generally unused currently, though for the `small` endpoint we do send special system messages for the `userlist` and the `eventId`.
- `state` - A character field which indicates various states of either the content or the message. Multiple characters may be present:
  - `E` - The comment was edited
  - `D` - The comment was deleted
  - `R` - The content is publicly readable. A common thing to show users is which rooms are private during search: any room WITHOUT the `R` flag is a private room
  - `P` - The current user is allowed to post in this content/room. This is also useful for rendering content during search, as you can either filter out or display rooms WITHOUT `P` differently
  - `O` - The current user owns the room.
- `cid` - The id of the content this message was posted in
- `uid` - The user ID of the user who **posted** the message
- `mid` - The id of the message

Note: when using the `/api/small/search` endpoint, many of these fields will be empty, as it is returning just the content information. We reuse the format between chat and search to make it easier to parse, even if it's slightly wasteful.
