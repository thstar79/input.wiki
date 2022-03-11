Front End Routes
============

[](#routes)Routes
---------------

### [](#navbar)Navbar
A navbar is displayed across all pages of the app, and contains links to:

 *  GET /users
 *  GET /users/signup
 *  GET /users/login
 *  GET /users/logout
 *  GET /stories
 *  GET /stories/new

---------------

### [](#login)/users/login

This page displays a log in form

Route to page:

 *  GET /users/login

Routes from page:

 *  POST /users/login

---------------

### [](#signup)/users/signup

This page displays a sign up form

Route to page:

  *  GET /users/signup

Routes from page:

  *  POST /users/signup

---------------

### [](#stories)/stories

This page displays all stories

Route to page:

  *  GET /stories

Routes from page:

  *  DELETE /stories

  *  PUT /stories

---------------

### [](#stories)/stories/new

This page displays all stories

Route to page:

  *  GET /stories/new

Routes from page:

  *  POST /stories

---------------

### [](#comments)/stories/:id

This page displays a story with matching id

Route to page:

  *  GET /stories/:id

Routes from page:

  *  DELETE /stories

  *  PUT /stories/:id

---------------

### [](#comments)/stories/:id/comments

This page displays comments for a specific story

Route to page:

  *  GET /stories/:id/comments

Routes from page:

  *  DELETE /stories/:id/comments
  *  PUT /stories/:id/comments

---------------

### [](#games)/games [[BONUS]]

This page displays a list of games.

Route to page:

  *  GET /stories/:id/comments

Routes from page:

  *  DELETE /stories/:id/comments
  *  PUT /stories/:id/comments

