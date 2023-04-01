[ Admin Functions ](#adminFunctions)
1. [ Admin Login ](#adminLogin)
2. [ Create Application ](#createApplication)
3. [ Edit Application ](#editApplication)
4. [ Get Applications ](#getApplications)
5. [ Get Application ](#getApplication)

<br>
<br>

<a name="adminFunctions"></a>
# Admin Functions

<a name="adminLogin"></a>
## 1. Admin Login

**Description** : Method to authenticate admin-credentials.

**URL** : `/api/admin/login`

**Method** : `POST`

**Authorization required** : Yes (Object containing username and password in Authorization field in HTTPS header)
```json
{
    "username": "[valid email address]",
    "password": "[password in plain text]"
}
```
<br>

### Success Response

**Code** : `200 OK`

**Content** : The API returns a token.

**Example** : 
```json
{
    "adminToken": "62ce30b676d95ef439af5e1d84f9161034c67c4a"
}
```

<br>

### Error Responses

`401 Unauthorized` : The given credentials in the HTTPS header are not correct.

`404 Not Found` : The requested ressource can not be located. 

`500 Internal Server Error` : The server can't process the request due to an internal error.

<br>
<br>
<br>

<a name="createApplication"></a>
## 2. Create Application

**Description** : Method to create one application.

**URL** : `/api/admin/createApplication?applicationId=applicationId&applicantEmail=applicantEmail&challengeId=challengeId&days=days`

**Method** : `GET`

**Authorization required** : Yes (Admin-Token in Authorization field in HTTPS header)

**Parameters** :
| Name           | Description | Required | Note | Example |
| -------------- | ----------- | -------- | ---- | ------- |
| applicationId  | The ID of the application. | Yes | ApplicationId is bound to each single application. It is possible to have multiple applicationIds for one applicant. | 1F2g591A |
| applicantEmail | The email adress that is used for the specific application. | Yes |  | applicant@gmail.com |
| challengeId    | The ID of the single challenge. | No | ChallengeId only consists of numerical values.<br>Default: random | 4 |
| days           | The maximum number of days that can be taken to complete the coding-challenge. | No | Always rounds up to 23:59 on the last specified day.<br>Default: 3 | 5 |

<br>

### Success Response

**Code** : `200 OK`

**Content** : The API returns an authentication object.

**Example** : 
```json
{
    "account": {
        "passphrase": "a4Xz!5T%",
        "applicationKey": "ea2c7f381b5f6a805cfa1b1a68ab9724e94ed819"
    }
}
```

<br>

### Error Responses

`403 Forbidden` : The requestor does not have the required rights to access the ressource.

`404 Not Found` : The requested ressource can not be located. 

`500 Internal Server Error` : The server can't process the request due to an internal error.

<br>
<br>
<br>

<a name="editApplication"></a>
## 3. Edit Application

**Description** : Method to edit one application.

**URL** : `/api/admin/editApplication?applicationId=applicationId&applicationStatus=applicationStatus&challengeId=challengeId&extendDays=extendDays`

**Method** : `GET`

**Authorization required** : Yes (Admin-Token in Authorization field in HTTPS header)

**Parameters** :
| Name           | Description | Required | Note | Example |
| -------------- | ----------- | -------- | ---- | ------- |
| applicationId  | The ID of the application to edit. | Yes | ApplicationId is bound to each single application. It is possible to have multiple applicationIds for one applicant. | 1F2g591A |
| applicationStatus | The current status of the application. | No | ApplicationStatus only consists of numerical values. | 2 |
| challengeId    | The ID of the single challenge. | No | ChallengeId only consists of numerical values. | 4 |
| extendDays     | Additional number of days that the applicant gets to complete the challenge. | No | Always rounds up to 23:59 on the last specified day. | 5 |

<br>

### Success Response

**Code** : `200 OK`

**Content** : The API returns an application object.

**Example** : 
```json
{
    "application": {
        "applicationId" : "1F2g591A",
        "applicationKey" : "ea2c7f381b5f6a805cfa1b1a68ab9724e94ed819",
        "passphrase" : "a4Xz!5T%",
        "challengeId" : 3,
        "operatingSystem" : "MacOS 13.0.1" 
        "programmingLanguage" : "Python"
        "expiry" : "Sun Dec 31 2023 23:59:00 GMT+0100 (Mitteleuropäische Normalzeit)",
        "submission" : "Thu Dec 28 2023 11:23:22 GMT+0100 (Mitteleuropäische Normalzeit)",
        "githubRepo" : "https://github.com/ampcc/application1F2g591A_coding-challenge3",
        "status" : 2
    }
}
```

<br>

### Error Responses

`403 Forbidden` : The requestor does not have the required rights to access the ressource.

`404 Not Found` : The requested ressource can not be located. 

`500 Internal Server Error` : The server can't process the request due to an internal error.

<br>
<br>
<br>

<a name="getApplication"></a>
## 4. Get Application

**Description** : Method to get one application.

**URL** : `/api/admin/applications/{applicationId}`

**Method** : `GET`

**Authorization required** : Yes (Admin-Token in Authorization field in HTTPS header)

**Parameters** :
| Name           | Description | Required | Note | Example |
| -------------- | ----------- | -------- | ---- | ------- |
| applicationId  | The ID of the application to edit. | Yes | ApplicationId is bound to each single application. It is possible to have multiple applicationIds for one applicant. | 1F2g591A |

<br>

### Success Response

**Code** : `200 OK`

**Content** : The API returns an application object.

**Example** : 
```json
{
    "application": {
        "applicationId" : "1F2g591A",
        "applicationKey" : "ea2c7f381b5f6a805cfa1b1a68ab9724e94ed819",
        "passphrase" : "a4Xz!5T%",
        "challengeId" : 3,
        "operatingSystem" : "MacOS 13.0.1" 
        "programmingLanguage" : "Python"
        "expiry" : "Sun Dec 31 2023 23:59:00 GMT+0100 (Mitteleuropäische Normalzeit)",
        "submission" : "Thu Dec 28 2023 11:23:22 GMT+0100 (Mitteleuropäische Normalzeit)",
        "githubRepo" : "https://github.com/ampcc/application1F2g591A_coding-challenge3",
        "status" : 2
    }
}
```

<br>

### Error Responses

`403 Forbidden` : The requestor does not have the required rights to access the ressource.

`404 Not Found` : The requested ressource can not be located. 

`500 Internal Server Error` : The server can't process the request due to an internal error.

<br>
<br>
<br>

<a name="getApplications"></a>
## 5. Get Applications

**Description** : Method to get all applications.

**URL** : `/api/admin/applications?applicationStatus=applicationStatus`

**Method** : `GET`

**Authorization required** : Yes (Admin-Token in Authorization field in HTTPS header)

**Parameters** :
| Name           | Description | Required | Note | Example |
| -------------- | ----------- | -------- | ---- | ------- |
| applicationStatus | Status-filter for the applications. | No | ApplicationStatus only consists of numerical values. | 2 |

<br>

### Success Response

**Code** : `200 OK`

**Content** : The API returns an array of application objects.

**Example** : 
```json
{
    "applications" : [
        {
            "applicationId" : "1F2g591A",
            "applicationKey" : "ea2c7f381b5f6a805cfa1b1a68ab9724e94ed819",
            "passphrase" : "a4Xz!5T%",
            "challengeId" : 3,
            "operatingSystem" : "MacOS 13.0.1" 
            "programmingLanguage" : "Python"
            "expiry" : "Sun Dec 31 2023 23:59:00 GMT+0100 (Mitteleuropäische Normalzeit)",
            "submission" : "Thu Dec 28 2023 11:23:22 GMT+0100 (Mitteleuropäische Normalzeit)",
            "githubRepo" : "https://github.com/ampcc/application1F2g591A_coding-challenge3",
            "status" : 2
        },
        {
            "applicationId" : "d3aFg5b8"
            "applicationKey" : "9d8014b02a83a56bc2bcfc13423c6c33418bd2a9"
            "passphrase" : "f5!h/yg!"
            "challengeId" : 1,
            "operatingSystem" : "Windows 11 22H2" 
            "programmingLanguage" : "JavaScript"
            "expiry" : "Wed Dec 06 2023 23:59:00 GMT+0100 (Mitteleuropäische Normalzeit)",
            "submission" : "Tue Dec 05 2023 09:11:45 GMT+0100 (Mitteleuropäische Normalzeit)",
            "githubRepo" : "https://github.com/ampcc/applicationd3aFg5b8_coding-challenge1",
            "status" : 2
        }
    ]
}
```

<br>

### Error Responses

`403 Forbidden` : The requestor does not have the required rights to access the ressource.

`404 Not Found` : The requested ressource can not be located. 

`500 Internal Server Error` : The server can't process the request due to an internal error.