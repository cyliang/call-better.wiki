# Models
There are four models in the implementation of call-better. The following describe each models.

## Session_model
Manage every session with each client, as long as the login/logout action for each session.

#### create_session
#### login_session
#### list_all_login

## Account_model
Manage the profile of an user, user registration, and user login.

#### register
#### login
#### get_info
#### modify_info

## Friend_model
Manage things about friendship.

#### find_users
#### get_friends
#### make_invitation
#### response_invitation
#### delete_friend

## Post_model
Manage the wall and all about post, including response and like.

#### get_user_posts
#### create_post
#### delete_post
#### view_post
#### make_response
#### delete_response
#### like_post
#### dislike_post
#### get_wall