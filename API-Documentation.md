# API-Routes
This web app uses the following API routes to dynamically update the page to create a single-page-app-like feel for the user for specific features.

## users
* Get user information without causing a refresh/redirect.
    
    - GET /api/user/:id

* Get N random user information without causing a refresh/redirect.
    
    - GET /api/users/random/:N

## storyComments
* A logged in user may create a comment, adding it to the list of visible comments without causing a refresh/redirect.

    - POST /api/comments

* A logged in user may delete one of their own comments, removing it from the list of visible comments without causing a refresh/redirect. 

    - DELETE /api/comments/:id

* A logged in user may update one of their own comments, updating it from the list of visible comments without causing a refresh/redirect.

    - PATCH /api/comments/:id

## coins
* Users may see coins on the comment.

    - GET /api/coins/comments/:id

* A logged in user may give coins to a comment, adding them to the comment without causing a refresh/redirect.

    - POST /api/coins/comments/:id

* A logged in user may give coins to a story, adding them to the story without causing a refresh/redirect.

    - POST /api/coins/stories/:id

* A logged in user may delete coins from a comment, removing them from the comment without causing a refresh/redirect.

    - DELETE /api/coins/comments/:id

* A logged in user may delete coins from a story, removing them from the story without causing a refresh/redirect.

    - DELETE /api/coins/stories/:id

## follows

* A logged in user may see the list whom they follows without causing a refresh/redirect.

    - GET /api/follows

* A logged in user may follow/unfollow whom they want, adding them to the follows without causing a refresh/redirect.

    - POST /api/follows

* A logged in user may check if I am following the particular user without causing a refresh/redirect.

    - POST /api/follows/isfollow

