# Usage and API
The APIs of call-better are established on **RESTful API**. The APIs are divided into the following sections and possibly some sub-sections. Make API calls by making **RESTful methods** to the URL `http://<call-better-url>/<section>[/<sub-section>]`.

## Session
Each client application running on each device is recognized as a **session**. The client memorizes the **session key** and includes the key in every API call.

#### [GET] `/session?device_info=XXX`
- **Description**: Every client application has to use this API call to get a session key in order to make other API calls.
- **Method**: *GET*
- **Arguments**:
    - `device_info`: *[Required]* (string) The device info that make user recognize where the session belongs.
- **Return**:
    - **200 OK**, when success:
        - `session_key`: (string) A fresh session key never used by other.

## Login
Login section provides 2 sub-sections, **login** and **register**. After a success API call to either login or register, the session is recognized as already login.

### login/login
#### [POST] `/login/login`
- **Description**: Login an existing user by its email and password.
- **Method**: *POST*
- **Arguments**:
    - `session`: *[Required]* (string) The session key get from [session](#session).
    - `email`: *[Required]* (string) The user's email.
    - `password`: *[Required]* (string) The user's password.
- **Return**:
    - **200 OK**, when login successfully:
        - `id`: (integer)
        - `name`: (string).
        - `sex`: (integer).
        - `birthday`: (string).
        - `email`: (string).
    - **404 Not Found**, when login failed.

### login/register
#### [POST] `/login/register`
- **Description**: Register a new user.
- **Method**: *POST*
- **Arguments**:
    - `session`: *[Required]* (string) The session key get from [session](#session).
    - `name`: *[Required]* (string) The name of the new user.
    - `sex`: *[Required]* (integer) The sex of the new user. `0` for male and `1` for female.
    - `birthday`: *[Required]* (string) The birthday of the new user.
    - `email`: *[Required]* (string) The email of the new user, used for login.
    - `password`: *[Required]* (string) The password of the new user.
- **Return**:
    - **201 Created**, when register successfully:
        - `id`: (integer)
        - `name`: (string).
        - `sex`: (integer).
        - `birthday`: (string).
        - `email`: (string).
    - **400 Bad Request**, when arguments are missing or in bad format:
        - `missing`: (array of string) Missing arguments.
        - `bad`: (array of string) Arguments in bad format.
        - `reason`: (string) Reason.
    - **409 Conflict**, when the user cannot be registered because some argument is already used by others:
        - `reason`: (string) Reason.

## Account
Fetch or update user account information in this section.

#### [GET] `/account`
- **Description**: Fetch all the user information.
- **Method**: *GET*
- **Arguments**:
    - `session`: *[Required]* (string) The session key get from [session](#session).
- **Return**:
    - **200 OK**, when success:
        - `id`: (integer).
        - `name`: (string).
        - `sex`: (integer).
        - `birthday`: (string).
        - `email`: (string).

#### [PUT] `/account`
- **Description**: Change the profile of the user.
- **Method**: *PUT*
- **Arguments**:
    - `session`: *[Required]* (string) The session key get from [session](#session).
    - `old_password`: *[Required]* (string) The original password of the user.
    - `name`: *[Optional]* (string) The new name to change for some users.
    - `new_password`: *[Optional]* (string) The new password to change for the user.
- **Return**:
    - **200 OK**, when success:
        - `id`: (integer).
        - `name`: (string).
        - `sex`: (integer).
        - `birthday`: (string).
        - `email`: (string).
    - **403 Forbidden**, when original password is not correct:
        - `reason`: (string) The reason why forbidden.

## Friend
Manage the friendship between the login user and other users.

#### [GET] `/friend`
- **Description**: Get a complete friend list of the login user, including those waiting for acceptation.
- **Method**: *GET*
- **Arguments**:
    - `session`: *[Required]* (string) The session key get from [session](#session).
- **Return**:
    - **200 OK**, when success:
        - `friends`: an array of current friends (`id`, `name`, `sex`, `email`).
        - `inviting`: an array of emails of users being invited by the login user.
        - `invited`: an array of the users who are requesting a friendship with the login user (`friendship_id`, `name`, `sex`, `email`).

#### [POST] `/friend`
- **Description**: Make a friendship invitation to an user by its email.
- **Method**: *POST*
- **Arguments**:
    - `session`: *[Required]* (string) The session key get from [session](#session).
    - `email`: *[Required]* (string) The email of the user to invite.
- **Return**:
    - **201 Created**, when success.
    - **404 Not Found**, when the email is not registered by any user.

#### [PUT] `/friend`
- **Description**: Accept or refuse a friendship invitation.
- **Method**: *PUT*
- **Arguments**:
    - `session`: *[Required]* (string) The session key get from [session](#session).
    - `friendship_id`: *[Required]* (integer) The id of the friendship to accept or refuse.
    - `answer`: *[Required]* (string) `accept` or `refuse`.
- **Return**:
    - **200 OK**, when success.
    - **404 Not Found**, when the friendship id does not correspond to any invitation to the login user.

#### [DELETE] `/friend`
- **Description**: Remove a friendship between another user.
- **Method**: *DELETE*
- **Arguments**:
    - `session`: *[Required]* (string) The session key get from [session](#session).
    - `user_id`: *[Required]* (integer) The id of the user to break up.
- **Return**:
    - **204 No Content**, when success.
    - **404 Not Found**, when the user id does not correspond to any friend of the login user.

### /friend/current
#### [GET] `/friend/current`
- **Description**: Get a list of current friends of the login user.
- **Method**: *GET*
- **Arguments**:
    - `session`: *[Required]* (string) The session key get from [session](#session).
- **Return**:
    - **200 OK**, when success:
        - an array of current friends (`id`, `name`, `sex`, `email`).

### /friend/inviting
#### [GET] `/friend/inviting`
- **Description**: Get a list of users being invited by the login user.
- **Method**: *GET*
- **Arguments**:
    - `session`: *[Required]* (string) The session key get from [session](#session).
- **Return**:
    - **200 OK**, when success:
        - an array of emails of users being invited by the login user.

### /friend/invited
#### [GET] `/friend/invited`
- **Description**: Get a list of friendship invitation to the login user.
- **Method**: *GET*
- **Arguments**:
    - `session`: *[Required]* (string) The session key get from [session](#session).
- **Return**:
    - **200 OK**, when success:
        - an array of the users who are requesting a friendship with the login user (`friendship_id`, `name`, `sex`, `email`).

## Friend List
Notice that a friend list may not be delete because this may affect posts related to the list.

#### [GET] `/friendlist`
- **Description**: Get a list of friendlists create by the login user.
- **Method**: *GET*
- **Arguments**:
    - `session`: *[Required]* (string) The session key get from [session](#session).
- **Return**:
    - **200 OK**, when success:
        - an array of friendlists (id, name, last_modify).

#### [POST] `/friendlist`
- **Description**: Create a new friendlist.
- **Method**: *POST*
- **Arguments**:
    - `session`: *[Required]* (string) The session key get from [session](#session).
    - `content`: *[Required]* (json array of integer) The ids of users that are going to be in this list.
    - `name`: *[Optional]* (string) The name of this list.
- **Return**:
    - **201 Created**, when success:
        - `id`: (integer) the id of the friendlist.
        - `name`: (string) the name of the friendlist.
        - `last_modify`: (string) the time last modification occurred.
        - `content`: (array) an array of friends (`id`, `name`, `sex`, `email`).
    - **404 Not Found**, when some ids of friends does not correspond to any friend of the login user.

#### [PUT] `/friendlist`
- **Description**: Modify a friendlist. **Notice that this modification will affect those posts associated with the modified list.**
- **Method**: *PUT*
- **Arguments**:
    - `session`: *[Required]* (string) The session key get from [session](#session).
    - `list_id`: *[Required]* (integer) The id of the friendlist to modify.
    - `content`: *[Optional]* (json array of integer) The ids of users that are going to be in this list.
    - `name`: *[Optional]* (string) The name of this list.
- **Return**:
    - **200 OK**, when success:
        - `id`: (integer) the id of the friendlist.
        - `name`: (string) the name of the friendlist.
        - `last_modify`: (string) the time last modification occurred.
        - `content`: (array) an array of friends (`id`, `name`, `sex`, `email`).
    - **404 Not Found**, when the friendlist id does not correspond to any friendlist of the login user, or some ids of friends does not correspond to any friend of the login user.

### /friendlist/content
#### [GET] `/friendlist/content`
- **Description**: Get the content of a friendlist create by the login user.
- **Method**: *GET*
- **Arguments**:
    - `session`: *[Required]* (string) The session key get from [session](#session).
    - `list_id`: *[Required]* (integer) The id of the friendlist to view.
- **Return**:
    - **200 OK**, when success:
        - `id`: (integer) the id of the friendlist.
        - `name`: (string) the name of the friendlist.
        - `last_modify`: (string) the time last modification occurred.
        - `content`: (array) an array of friends (`id`, `name`, `sex`, `email`).
    - **404 Not Found**, when the friendlist id does not correspond to any friendlist of the login user.

## Post
#### [GET] `/post`
- **Description**: Get posts of an user.
- **Method**: *GET*
- **Arguments**:
    - `session`: *[Required]* (string) The session key get from [session](#session).
    - `user_id`: *[Required]* (string or integer) "self" or the user id whose posts to get.
    - `start_by`: *[Optional]* (integer) Default is 0.
    - `count`: *[Optional]* (integer) Default is 10.
- **Return**:
    - **200 OK**, when success:
        - (array) An array of posts (id, creator, creator_id, content, like_count, response_count, time).
    - **404 Not Found**, when the user id does not correspond to any friend of the login user.

#### [POST] `/post`
- **Description**: Make a post by the login user. The visibility may relate to an exist friendlist or a new list created along with the post.
- **Method**: *POST*
- **Arguments**:
    - `session`: *[Required]* (string) The session key get from [session](#session).
    - `content`: *[Required]* (string) The content of the post.
    - `visible_list`: *[Required]* (string, integer, or array) "all", id of an exist friendlist, or an array of friend ids.
    - `must_see_list`: *[Optional]* (integer or array) Id of an exist friendlist or an array of friend ids.
- **Return**:
    - **201 Created**, when success:
        - `id`: (integer)
        - `creator`: (string)
        - `creator_id`: (integer)
        - `content`: (string)
        - `time`: (string)
    - **404 Not Found**, when any id present in the arguments are not acceptable.

#### [DELETE] `/post`
- **Description**: Delete a post.
- **Method**: *GET*
- **Arguments**:
    - `session`: *[Required]* (string) The session key get from [session](#session).
    - `post_id`: *[Required]* (integer) The id of the post.
- **Return**:
    - **204 No Content**, when success.
    - **404 Not Found**, when the post id does not correspond to any post of the login user.

### /post/view
#### [GET] `/post/view`
- **Description**: Get the detail of a post.
- **Method**: *GET*
- **Arguments**:
    - `session`: *[Required]* (string) The session key get from [session](#session).
    - `post_id`: *[Required]* (integer) The id of the post.
- **Return**:
    - **200 OK**, when success:
        - `id`: (integer)
        - `creator`: (string)
        - `creator_id`: (integer)
        - `content`: (string)
        - `time`: (string)
        - `visible_list`: (array) Only available on posts by the login user.
        - `must_see_list`: (array) Only available on posts by the login user.
        - `responses`: (array) An array of responses to this post (id, creator, creator_id, content, time).
        - `likes`: (array) An array of likes to this post (id, creator, creator_id).
    - **404 Not Found**, when the post id does not correspond to any post the login user can see.

### /post/response
#### [POST] `/post/response`
- **Description**: Response to a post.
- **Method**: *POST*
- **Arguments**:
    - `session`: *[Required]* (string) The session key get from [session](#session).
    - `post_id`: *[Required]* (integer) The id of the post to response.
    - `content`: *[Required]* (string) The content of the response.
- **Return**:
    - **201 Created**, when success:
        - `id`: (integer)
        - `creator`: (string)
        - `creator_id`: (integer)
        - `content`: (string)
        - `time`: (string)
        - `post`: (object) (id, creator, creator_id, content, like_count, response_count, time)
    - **404 Not Found**, when the post id does not correspond to any post the login user can see.

#### [DELETE] `/post/response`
- **Description**: Remove a response to a post.
- **Method**: *DELETE*
- **Arguments**:
    - `session`: *[Required]* (string) The session key get from [session](#session).
    - `response_id`: *[Required]* (integer) The id of response.
- **Return**:
    - **204 No Content**, when success.
    - **404 Not Found**, when the response id does not correspond to any response made by the login user.

### /post/like
#### [POST] `/post/like`
- **Description**: Like to a post.
- **Method**: *POST*
- **Arguments**:
    - `session`: *[Required]* (string) The session key get from [session](#session).
    - `post_id`: *[Required]* (integer) The id of the post to like.
- **Return**:
    - **201 Created**, when success:
        - `id`: (integer)
        - `creator`: (string)
        - `creator_id`: (integer)
        - `like_count`: (integer)
    - **404 Not Found**, when the post id does not correspond to any post the login user can see.

#### [DELETE] `/post/like`
- **Description**: Remove a like to a post.
- **Method**: *DELETE*
- **Arguments**:
    - `session`: *[Required]* (string) The session key get from [session](#session).
    - `post_id`: *[Required]* (integer) The id of the post to dislike.
- **Return**:
    - **204 No Content**, when success.
    - **404 Not Found**, when the post id does not correspond to any post the login user can see.

## Wall
A wall is a place full of posts.

#### [GET] `/wall`
- **Description**: Get posts on the wall of the login user.
- **Method**: *GET*
- **Arguments**:
    - `session`: *[Required]* (string) The session key get from [session](#session).
    - `start_by`: *[Optional]* (integer) Default is 0.
    - `count`: *[Optional]* (integer) Default is 10.
- **Return**:
    - **200 OK**, when success:
        - (array) An array of posts (id, creator, creator_id, content, like_count, response_count, time).
