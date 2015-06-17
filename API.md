# Usage and API
The APIs of call-better are established on **RESTful API**. The APIs are divided into the following sections and possibly some sub-sections. Make API calls by making **RESTful methods** to the URL `http://<call-better-url>/<section>[/<sub-section>]`.

## Session
Each client application running on each device is recognized as a **session**. The client memorizes the **session key** and includes the key in every API call.

#### [GET] `/session?device_info=XXX`
- **Description**: Every client application has to use this API call to get a session key in order to make other API calls.
- **Method**: *GET*
- **Arguments**:
    - `device_info`: *[Required]* The device info that make user recognize where the session belongs.
- **Return**:
    - `session_key`: A fresh session key never used by other.