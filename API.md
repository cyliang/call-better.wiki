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
#### [GET] `/friendlist/content/`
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