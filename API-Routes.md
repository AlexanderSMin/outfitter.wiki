## Splash
This route renders the landing page of the app. Unless a user is logged in, this is the only page accessible. Users can sign up, log in, or log in as a demo user from this page.
* Get /


## Auth/Users
Users can sign up, log in, or log in as demo user.

* GET /signup
* POST /signup
* GET /login
* POST /login

## Posts

* GET /posts : get all the posts on a timeline
* GET /posts/:postId: get details about a specific post
* POST /posts: add a new post
* PUT /posts/:postId: edit details of a post
* DELETE /posts/:postId: delete a post

## Replies
* GET /replies : get all the replies
* GET /replies/:replyId: get details about a reply
* POST /replies: add a new reply
* PUT /replies/:replyId: edit details of a reply
* DELETE /replies/:replyId: delete a reply
