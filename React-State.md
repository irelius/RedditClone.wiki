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
	subreddits: {
		subreddit_id: {
			id: Integer,
			name: String,
			description: String,
			created_at: Date,
			updated_at: Date
			
		}
		subreddit_id: {
			id: Integer,
			name: String,
			description: String,
			created_at: Date,
			updated_at: Date
			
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
        id: Integer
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
        id: Integer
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


## Subreddits Created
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
    subbreddit_id: {
        id: Integer
        name: String
        description: String
        admin: {
            admin_id: {
                id: Integer
                first_name: String
                last_name: String
                user_name: String
                profile_pic: String
                email: String
            }
        }
        mods: {
            mod_id: {
                id: Integer
                first_name: String
                last_name: String
                user_name: String
                profile_pic: String
                email: String
            }
            mod_id: {
                id: Integer
                first_name: String
                last_name: String
                user_name: String
                profile_pic: String
                email: String
            }
        }
        users: {
            user_id: {
                id: Integer
                first_name: String
                last_name: String
                user_name: String
                profile_pic: String
                email: String
            }
            user_id: {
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
                id: Integer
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
                id: Integer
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