User Stories
============

[](#users)Users
---------------

### [](#sign-up)Sign Up

*   As an unregistered and unauthorized user, I want to be able to sign up for the website via a sign-up form.
    *   When I'm on the `/signup` page:
        *   I would like to be able to enter my email, username, and preferred password on a clearly laid out form.
        *   I would like the website to log me in upon successful completion of the sign-up form.
            *   So that I can seamlessly access the site's functionality
    *   When I enter invalid data on the sign-up form:
        *   I would like the website to inform me of the validations I failed to pass, and repopulate the form with my valid entries (except my password).
        *   So that I can try again without needing to refill forms I entered valid data into.

### [](#log-in)Log in

*   As a registered and unauthorized user, I want to be able to log in to the website via a log-in form.
    *   When I'm on the `/login` page:
        *   I would like to be able to enter my email and password on a clearly laid out form.
        *   I would like the website to log me in upon successful completion of the lob-up form.
            *   So that I can seamlessly access the site's functionality
    *   When I enter invalid data on the log-up form:
        *   I would like the website to inform me of the validations I failed to pass, and repopulate the form with my valid entries (except my password).
            *   So that I can try again without needing to refill forms I entered valid data into.

### [](#demo-user)Demo User

*   As an unregistered and unauthorized user, I would like an easy to find and clear button on both the `/signup` and `/login` pages to allow me to visit the site as a guest without signing up or logging in.
    *   When I'm on either the `/signup` or `/login` pages:
        *   I can click on a Demo User button to log me in and allow me access as a normal user.
            *   So that I can test the site's features and functionality without needing to stop and enter credentials.

### [](#log-out)Log Out

*   As a logged in user, I want to log out via an easy to find log out button on the navigation bar.
    *   While on any page of the site:
        *   I can log out of my account and be redirected to a page displaying recent FauxTweets.
            *   So that I can easily log out to keep my information secure.

[](#stories)Stories
-------------------------

### [](#create-stories)Create Stories

*   As a logged in user, I want to be able to post new story.
    *   When I'm on the `/new-story` page:
        *   I can write and submit a new story on a video game.
            *   So that I can share my thoughts and memes regarding a video game with my friends.

### [](#viewing-stories)Viewing Stories

*   As a logged in _or_ logged out user, I want to be able to view a selection of the most recent Stories.
    
    *   When I'm on the `/stories` page:
        *   I can view the ten most recently posted Stories.
            *   So that I can read and interact with the thoughts and memes of my friends.
*   As a logged in _or_ logged out user, I want to be able to view a specific Story and its associated comments and coin.
    
    *   When I'm on the `/stories/:id` page:
        *   I can view the content of the Story, as well as the associated comments and Coins.
            *   So that I can read and interact with the thoughts and memes of my friends, and add my own thoughts and memes in the comments.

### [](#updating-stories)Updating Stories

*   As a logged in user, I want to be able to edit my Stories by clicking an Edit button associated with the Story anywhere that Story appears.
    *   When I'm on the `/stories`, `/stories/:id`, or `/users/:id/stories` pages:
        *   I can click "Edit" to make permanent changes to Stories I have posted.
            *   So that I can fix any errors I make in my Stories.

### [](#deleting-stories)Deleting Stories

*   As a logged in user, I want to be able to delete my Stories by clicking a Delete button associated with the Story anywhere that Story appears.
    *   When I'm on the `/stories`, `/stories/:id`, or `/users/:id/stories` pages:
        *   I can click "Delete" to permanently delete a Story I have posted.
            *   So that when I realize I shouldn't have publicly said something, I can easily remove it.

[](#comments)Comments
-------------------------

### [](#create-comments)Create Comments

*   As a logged in user, I want to be able to post new Comment on a Story.
    *   When I'm on the `/stories/:id` page:
        *   I can write and submit a new Comment.
            *   So that I can share my thoughts and memes on a Story.

### [](#viewing-comments)Viewing Comments

*   As a logged in _or_ logged out user, I want to be able to view a list of comments on a Story.
    
    *   When I'm on the `/stories/:id` page:
        *   I can view the ten most recently posted Comments.
            *   So that I can read and interact with the thoughts and memes of my friends.
*   As a logged in _or_ logged out user, I want to be able to view a specific Story and its associated comments and coin.
    
    *   When I'm on the `/stories/:id` page:
        *   I can view ten most recently posted comments of a Story, and its Coins.

### [](#updating-comments)Updating Comments

*   As a logged in user, I want to be able to edit my comments by clicking an Edit button associated with the comment.
    *   When I'm on the `/stories/:id` page:
        *   I can click "Edit" to make permanent changes to comments I have posted.
            *   So that I can fix any errors I make in my Stories.

### [](#deleting-comments)Deleting Comments

*   As a logged in user, I want to be able to delete my Comments by clicking a Delete button associated with the Comment.
    *   When I'm on the  `/stories/:id` page:
        *   I can click "Delete" to permanently delete a comment I have posted.
            *   So that when I realize I shouldn't have publicly said something, I can easily remove it.