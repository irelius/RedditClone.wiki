## Users
* **GET** - /authenticate
    * Verify user authentication
* **GET** - /unauthorized
    * Respond user as unauthorized
* **GET** - /users
    * Get all users
* **GET** - /users/current
    * Get user by id
* **GET** - /users/logout
    * Log out of the current user
* **POST** - /users/login
    * Log into the existing user
* **POST** - /users/signup
    * Create a new user 
* **PUT** - /users/current
    * Update current user information (username, first/last name, email, etc.)
* **DELETE** - /users/current
    * Delete current user


## Comments
* **GET** - /comments
    * Get all the comments made
* **GET** - /comments/:comment_id
    * Get a specific comment by id
* **GET** - /comments/current
    * Get all comments made by current user
* **GET** - /comments/user/:user_id
    * Get all comments made by a specific user by id
* **GET** - /comments/post/:post_id
    * Get all comments made on a specific post by id
* **GET** - /comments/subreddit/:subreddit_id
    * Get all comments made on a specific subreddit
* **POST** - /comments/post/:post_id
    * Create a new comment on a specific post by id
* **POST** - /comments/comment/:comment_id
    * Create a comment as a reply to another comment by id
* **PUT** - /comments/:comment_id
    * Edit a specific comment by id
* **DELETE** - /comments/:comment_id
    * Delete a comment by id


## Posts
* **GET** - /posts
    * Get all posts created
* **GET** - /posts/:post_id
    * Get a post by specific id
* **GET** - /posts/current
    * Get all posts made by current user
* **GET** - /posts/users/:user_id
    * Get all posts made by a specific user by id
* **GET** - /posts/subreddit/:subreddit_id
    * Get all posts made to a specific subreddit by id
* **POST** - /posts/subreddit/:subreddit_id
    * Create a new post to a specific subreddit by id
* **PUT** - /posts/:post_id
    * Edit a specific post by id
    * **DELETE** - /posts/:post_id
    * Delete a specific post by id


## Subreddit
* **GET** - /subreddits
    * Get all subreddits created
* **GET** - /subreddits/:subreddit_id
    * Get a specific Subreddit by id
* **POST** - /subreddits
    * Create a new subreddits
* **PUT** - /subreddits/:subreddit_id
    * Update a subreddit's information (description, mods, members, posts, and comments) by id

## Likes
* **GET** - /likes
    * Get all likes and dislikes made to posts and comments
* **GET** - /likes/users/current
    * Get all likes and dislikes made by current user
* **GET** - /likes/users/:user_id
    * Get all likes and dislikes made by a specific user by id
* **GET** - /likes/post/:post_id
    * Get all likes and dislikes made to a specific post by id
* **GET** - /likes/comments/:comment_id
    * Get all likes and dislikes made to a specific comment by id
* **POST** - /likes/posts/:post_id
    * Create a like or dislike to a specific post by id
* **POST** - /likes/comments/:comment_id
    * Create a like or dislike to a specific comment by id
* **PUT** - /likes/posts/:post_id
    * Update the like status of a specific post by id to like, dislike, or neutral
* **PUT** - /likes/comments/:comment_id
    * Update the like status of a specific comment by id to like, dislike, or neutral
