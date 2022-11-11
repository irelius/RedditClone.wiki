## Homepage
```
state: {
    session: {}
    posts: {}
}
```

## Signup
```
state: {
    session: {
        users: {
            id: Integer
            first_name: String
            last_name: String
            user_name: String
            profile_pic: String
            email: String
        }
    }
}
```

## Login
```
state: {
    session: {
        users: {
            id: Integer
            first_name: String
            last_name: String
            user_name: String
            profile_pic: String
            email: String
        }
    }
    posts: {
        post_id: {
            post_id: Integer
            user_id: Integer
            title: String
            body: String
            image: String
            video: String
            likes_total: Integer
        }
        post_id: {
            post_id: Integer
            user_id: Integer
            title: String
            body: String
            image: String
            video: String
            likes_total: Integer
        }
        post_id: {
            post_id: Integer
            user_id: Integer
            title: String
            body: String
            image: String
            video: String
            likes_total: Integer
        }
    }
}
```

## Logout
```
state: {
    session: {}
    posts: {}
}
```

## Post Created
```
state: {
    session: {
        users: {
            id: Integer
            first_name: String
            last_name: String
            user_name: String
            profile_pic: String
            email: String
        }
    }
    post_id: {
        post_id: Integer
        user_id: Integer
        title: String
        body: String
        image: String
        video: String
        likes_total: Integer
        comments: {
            comment_id: {
                id: Integer
                user_id: Integer
                subreddit_id: Integer
                reply_to_id: Integer
                body: String
                likes_total: Integer
            }
            comment_id: {
                id: Integer
                user_id: Integer
                subreddit_id: Integer
                reply_to_id: Integer
                body: String
                likes_total: Integer
            }
        }
    }
    post_id: {
        post_id: Integer
        user_id: Integer
        title: String
        body: String
        image: String
        video: String
        likes_total: Integer
        comments: {
            comment_id: {
                id: Integer
                user_id: Integer
                subreddit_id: Integer
                reply_to_id: Integer
                body: String
                likes_total: Integer
            }
            comment_id: {
                id: Integer
                user_id: Integer
                subreddit_id: Integer
                reply_to_id: Integer
                body: String
                likes_total: Integer
            }
        }
    }
}
```

## Comment Created
```
state: {
    session: {
        user: {
            id: Integer
            first_name: String
            last_name: String
            user_name: String
            profile_pic: String
            email: String
        }
    }
    comment_id: {
        id: Integer
        user_id: Integer
        post_id: Integer
        subreddit_id: Integer
        reply_to_id: Integer
        body: String
        likes_total: Integer
    }
}
```


## Likes Created
```
state: {
    session: {
        user: {
            id: Integer
            first_name: String
            last_name: String
            user_name: String
            profile_pic: String
            email: String
        }
    }
    likes: {
        id: {
            user_id: Integer
            post_id: Integer
            comment_id: Integer
        }
    }
}
```