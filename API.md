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
    - **200 OK**, when login successfully.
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
    - **201 Created**, when register successfully.
    - **400 Bad Request**, when arguments are missing or in bad format.
        - `missing`: (array of string) Missing arguments.
        - `bad`: (array of string) Arguments in bad format.
        - `reason`: (string) Reason.
    - **409 Conflict**, when the user cannot be registered because some argument is already used by others.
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
        - `name`: *[Required]* (string).
        - `sex`: *[Required]* (integer).
        - `birthday`: *[Required]* (string).
        - `email`: *[Required]* (string).

### account/name
#### [PUT] `/account/name`
- **Description**: Change name of the user.
- **Method**: *PUT*
- **Arguments**:
    - `session`: *[Required]* (string) The session key get from [session](#session).
    - `name`: *[Required]* (string) The new name to change for some users.
- **Return**:
    - **200 OK**, when success:
        - `name`: *[Required]* (string).
        - `sex`: *[Required]* (integer).
        - `birthday`: *[Required]* (string).
        - `email`: *[Required]* (string).


### account/password:
#### [PUT] `/account/password`
- **Description**: Change password of the user.
- **Method**: *PUT*
- **Arguments**:
    - `session`: *[Required]* (string) The session key get from [session](#session).
    - `old_password`: *[Required]* (string) The original password of the user.
    - `new_password`: *[Required]* (string) The new password to change for the user.
- **Return**:
    - **200 OK**, when success:
        - `name`: *[Required]* (string).
        - `sex`: *[Required]* (integer).
        - `birthday`: *[Required]* (string).
        - `email`: *[Required]* (string).
    - **403 Forbidden**, when original password is not correct.
        - `reason`: (string) The reason why forbidden.
