[ Account Functions ](#accountFunctions)
1. [ Login ](#adminLogin)
<br>

[ Application Functions ](#applicationFunctions)

2. [ Get Application ](#getApplication)
3. [ Get Current Applications ](#getCurrentApplications)
4. [ Get Archived Applications ](#getArchivedApplications)
5. [ Create Application ](#createApplication)
6. [ Edit Application ](#editApplication)
7. [ Delete Application ](#deleteApplication)
8. [ Get Result ](#getResult)
<br>

[ Challenge Functions ](#challengeFunctions)

9. [ Get Challenge ](#getChallenge)
10. [ Get Challenges ](#getChallenges)
11. [ Create Challenge](#createChallenge)
12. [ Edit Challenge ](#editChallenge)
13. [ Delete Challenge](#deleteChallenge)

<br>
<br>

<a name="accountFunctions"></a>
# Account Functions

<a name="adminLogin"></a>
## 1. Login

**Description** : Method to authenticate admin-credentials.

**URL** : `/api/admin/login`

**Method** : `GET`

**Authorization required** : Yes (Object containing username and password in Authorization field in HTTPS header)
```json
{
    "username": "[valid username]",
    "password": "[password in plain text]"
}
```

**Parameters**

Note: Parameters that are not required can be skipped. If so, the specific parameter must not occur in the passed object!

| Name           | Description | Required | Note | Example |
| -------------- | ----------- | -------- | ---- | ------- |
| username  | The username of the admin. | Yes |  | admin |
| password | The password of the admin. | Yes |  | 4F4ayF$1A!& |

<br>

### Success Response

**Code** : `200 OK`

**Content** : The API returns a token. This token must be used for all further admin-actions.

**Example** : 
```json
{
    "adminToken": "62ce30b676d95ef439af5e1d84f9161034c67c4a"
}
```

<br>

### Error Responses

`401 Unauthorized` : The given credentials in the HTTP header are not correct.

`404 Not Found` : The requested ressource can not be located. 

`500 Internal Server Error` : The server can't process the request due to an internal error.

<br>
<br>
<br>

<br>
<br>

<a name="applicationFunctions"></a>
# Application Functions

<a name="getApplication"></a>
## 2. Get Application

**Description** : Method to get one application.

**URL** : `/api/admin/applications/{applicationId}`

**Method** : `GET`

**Authorization required** : Yes (Object containing admin-token in Authorization field in HTTP header)
```json
{
    "admin-token": "[valid admin-token]",
}
```

**Parameters** :

Note: Parameters that are not required can be skipped. If so, the specific parameter must not occur in the passed path!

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
        "applicationKey" : "ca2e80b7349c9ba92bc39f0f7b2f597ae007"
        "applicationToken" : "ea2c7f381b5f6a805cfa1b1a68ab9724e94ed819",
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

<a name="getCurrentApplications"></a>
## 3. Get Current Applications

**Description** : Method to get current applications.

**URL** : `/api/admin/applications?applicationStatus=applicationStatus`

**Method** : `GET`

**Authorization required** : Yes (Object containing admin-token in Authorization field in HTTP header)
```json
{
    "admin-token": "[valid admin-token]",
}
```

**Parameters** :

Note: Parameters that are not required can be skipped. If so, the specific parameter must not occur in the passed path!

| Name              | Description | Required | Note | Example |
| ----------------- | ----------- | -------- | ---- | ------- |
| applicationStatus | Status-filter for the applications. Only requests matching the given status will be returned (e.g. status "In Review") | No | ApplicationStatus only consists of numerical values. | 2 |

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
            "applicationKey" : "ca2e80b7349c9ba92bc39f0f7b2f597ae007"
            "applicationToken" : "ea2c7f381b5f6a805cfa1b1a68ab9724e94ed819",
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
            "applicationKey" : "ca2e80b7349c9ba92bc39f0f7b2f597ae007"
            "applicationToken" : "9d8014b02a83a56bc2bcfc13423c6c33418bd2a9"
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

<br>
<br>
<br>

<a name="getArchivedApplications"></a>
## 4. Get Archived Applications

**Description** : Method to get all archived applications.

**URL** : `/api/admin/archivedApplications`

**Method** : `GET`

**Authorization required** : Yes (Object containing admin-token in Authorization field in HTTP header)
```json
{
    "admin-token": "[valid admin-token]",
}
```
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
            "applicationKey" : "ca2e80b7349c9ba92bc39f0f7b2f597ae007"
            "applicationToken" : "ea2c7f381b5f6a805cfa1b1a68ab9724e94ed819",
            "passphrase" : "a4Xz!5T%",
            "challengeId" : 3,
            "operatingSystem" : "MacOS 13.0.1" 
            "programmingLanguage" : "Python"
            "expiry" : "Sun Dec 31 2023 23:59:00 GMT+0100 (Mitteleuropäische Normalzeit)",
            "submission" : "Thu Dec 28 2023 11:23:22 GMT+0100 (Mitteleuropäische Normalzeit)",
            "githubRepo" : "https://github.com/ampcc/application1F2g591A_coding-challenge3",
            "status" : 4
        },
        {
            "applicationId" : "d3aFg5b8"
            "applicationKey" : "ca2e80b7349c9ba92bc39f0f7b2f597ae007"
            "applicationToken" : "9d8014b02a83a56bc2bcfc13423c6c33418bd2a9"
            "passphrase" : "f5!h/yg!"
            "challengeId" : 1,
            "operatingSystem" : "Windows 11 22H2" 
            "programmingLanguage" : "JavaScript"
            "expiry" : "Wed Dec 06 2023 23:59:00 GMT+0100 (Mitteleuropäische Normalzeit)",
            "submission" : "Tue Dec 05 2023 09:11:45 GMT+0100 (Mitteleuropäische Normalzeit)",
            "githubRepo" : "https://github.com/ampcc/applicationd3aFg5b8_coding-challenge1",
            "status" : 4
        }
    ]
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

<a name="createApplication"></a>
## 5. Create Application

**Description** : Method to create one application. The applicationKey shall later be part of the tmp-link to start or resume the coding-challenge.

**URL** : `/api/admin/createApplication`

**Method** : `POST`

**Authorization required** : Yes (Object containing admin-token in Authorization field in HTTP header)
```json
{
    "admin-token": "[valid admin-token]",
}
```

**Parameters** :

Note: Parameters that are not required can be skipped. If so, the specific parameter must not occur in the passed object!

The following object should be passed in the HTTP-Body:
```json
{
    "application" : {
        "applicationId" : "[applicationId]",
        "applicantEmail" : "[applicantEmail]",
        "challengeId" : "[challengeId]",
        "days" : "[days]"    
    }
}
```
| Name           | Description | Required | Note | Example |
| -------------- | ----------- | -------- | ---- | ------- |
| applicationId  | The ID of the application. | Yes | ApplicationId is bound to each single application. It is possible to have multiple applicationIds for one applicant.<br>If the applicationId already exists, a new (random) applicationId is choosen. | 1F2g591A |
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
    "authentication": {
        "applicationId": "1F2g591A",
        "passphrase": "a4Xz!5T%",
        "applicationKey" : "ca2e80b7349c9ba92bc39f0f7b2f597ae007"
        "applicationToken" : "ea2c7f381b5f6a805cfa1b1a68ab9724e94ed819"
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
## 6. Edit Application

**Description** : Method to edit one application.

**URL** : `/api/admin/editApplication/{applicationId}`

**Method** : `PUT`

**Authorization required** : Yes (Object containing admin-token in Authorization field in HTTP header)
```json
{
    "admin-token": "[valid admin-token]",
}
```

**Parameters** :

Note: Parameters that are not required can be skipped. If so, the specific parameter must not occur in the passed object!

The following object should be passed in the HTTP-Body:
```json
{
    "application" : {
        "applicationStatus" : "[applicationStatus]",
        "applicantEmail" : "[applicantEmail]",
        "challengeId" : "[challengeId]",
        "extendDays" : "[extendDays]"    
    }
}
```
| Name           | Description | Required | Note | Example |
| -------------- | ----------- | -------- | ---- | ------- |
| applicationId  | The ID of the application to edit. | Yes | ApplicationId is bound to each single application. It is possible to have multiple applicationIds for one applicant. | 1F2g591A |
| applicationStatus | The current status of the application. | No | ApplicationStatus only consists of numerical values. | 2 |
| applicantEmail | The email adress that is used for the specific application. | No |  | applicant@gmail.com |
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
        "applicationKey" : "ca2e80b7349c9ba92bc39f0f7b2f597ae007"
        "applicationToken" : "ea2c7f381b5f6a805cfa1b1a68ab9724e94ed819",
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

<a name="deleteApplication"></a>
## 7. Delete Application

**Description** : Method to delete an application object.

**URL** : `/api/admin/deleteApplication/{applicationId}`

**Method** : `DELETE`

**Authorization required** : Yes (Object containing admin-token in Authorization field in HTTP header)
```json
{
    "admin-token": "[valid admin-token]",
}
```

**Parameters** :

Note: Parameters that are not required can be skipped. If so, the specific parameter must not occur in the passed path!

| Name             | Description | Required | Note | Example |
| ---------------- | ----------- | -------- | ---- | ------- |
| applicationId  | The ID of the application to edit. | Yes | ApplicationId is bound to each single application. It is possible to have multiple applicationIds for one applicant. | 1F2g591A |

<br>

### Success Response

**Code** : `200 OK`

**Content** : The API returns a success object.

**Example** :
```json
{
    "success":"true"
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

<a name="getResult"></a>
## 8. Get Result

**Description** : Method to the result of the code-exectution of one coding-challenge.

**URL** : `/api/admin/applications/results/{applicationId}`

**Method** : `GET`

**Authorization required** : Yes (Object containing admin-token in Authorization field in HTTP header)
```json
{
    "admin-token": "[valid admin-token]",
}
```

**Parameters** :

Note: Parameters that are not required can be skipped. If so, the specific parameter must not occur in the passed path!

| Name           | Description | Required | Note | Example |
| -------------- | ----------- | -------- | ---- | ------- |
| applicationId  | The ID of the application to edit. | Yes | ApplicationId is bound to each single application. It is possible to have multiple applicationIds for one applicant. | 1F2g591A |

<br>

### Success Response

**Code** : `200 OK`

**Content** : The API returns a result object.

**Example** : t.b.d.
```json
{
    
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

<br>
<br>

<a name="challengeFunctions"></a>
# Challenge Functions

<a name="getChallenge"></a>
## 9. Get Challenge

**Description** : Method to get one challenge object.

**URL** : `/api/admin/challenges/{challengeId}`

**Method** : `GET`

**Authorization required** : Yes (Object containing admin-token in Authorization field in HTTP header)
```json
{
    "admin-token": "[valid admin-token]",
}
```

**Parameters** :

Note: Parameters that are not required can be skipped. If so, the specific parameter must not occur in the passed path!

| Name           | Description | Required | Note | Example |
| -------------- | ----------- | -------- | ---- | ------- |
| challengeId    | The ID of the single challenge. | Yes | ChallengeId only consists of numerical values. | 4 |

<br>

### Success Response

**Code** : `200 OK`

**Content** : The API returns a challenge object.

**Example** :
```json
{
    "challenge" : {
        "challengeId" : "4",
        "challengeHeading" : "Binarysearch",
        "challengeText" : "Implement the binary-search-algorithm ..."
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

<a name="getChallenges"></a>
## 10. Get Challenges

**Description** : Method to get all challenge objects.

**URL** : `/api/admin/challenges`

**Method** : `GET`

**Authorization required** : Yes (Object containing admin-token in Authorization field in HTTP header)
```json
{
    "admin-token": "[valid admin-token]",
}
```

**Parameters** :

Note: Parameters that are not required can be skipped. If so, the specific parameter must not occur in the passed object / path!

| Name           | Description | Required | Note | Example |
| -------------- | ----------- | -------- | ---- | ------- |
| challengeId    | The ID of the single challenge. | Yes | ChallengeId only consists of numerical values. | 4 |

<br>

### Success Response

**Code** : `200 OK`

**Content** : The API returns an array of challenge objects.

**Example** :
```json
{
    "challenges" : [
        {
            "challengeId" : "0",
            "challengeHeading" : "Reverse String",
            "challengeText" : "Implement a function that reverses a string ..."
        },
        {
            "challengeId" : "1",
            "challengeHeading" : "Pascal's triangle",
            "challengeText" : "Implement a function that prints the Pascal's triangle to a height of n ..."
        },
        {
            "challengeId" : "2",
            "challengeHeading" : "Scaled output",
            "challengeText" : "Print a number in '*' ..."
        },
        {
            "challengeId" : "3",
            "challengeHeading" : "Dijkstra algorithm",
            "challengeText" : "Implement the dijkstra algorithm ..."
        },
        {
            "challengeId" : "4",
            "challengeHeading" : "Binarysearch",
            "challengeText" : "Implement the binary-search-algorithm ..."
        }
    ]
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

<a name="createChallenge"></a>
## 11. Create Challenge

**Description** : Method to create a challenge object.

**URL** : `/api/admin/createChallenge`

**Method** : `POST`

**Authorization required** : Yes (Object containing admin-token in Authorization field in HTTP header)
```json
{
    "admin-token": "[valid admin-token]",
}
```

**Parameters** :

Note: Parameters that are not required can be skipped. If so, the specific parameter must not occur in the passed object!

The following object should be passed in the HTTP-Body:
```json
{
    "challenge" : {
        "challengeId" : "[challengeId]"
        "challengeHeading" : "[challengeHeading]",
        "challengeText" : "[challengeText]"    
    }
}
```
| Name             | Description | Required | Note | Example |
| ---------------- | ----------- | -------- | ---- | ------- |
| challengeId      | The ID of the single challenge. | Yes | ChallengeId only consists of numerical values.<br>If the specified ID already exists, a new (random) ID is choosen automatically. Therefore watch the ID of the return object! | 4 |
| challengeHeading | The heading of the single challenge. | Yes |  | "Binarysearch" |
| challengeText    | The description-text of the single challenge. | Yes |  | "Implement the binary-search-algorithm ..." |

<br>

### Success Response

**Code** : `200 OK`

**Content** : The API returns the updated challenge-object.

**Example** :
```json
{
    "challenge" : {
        "challengeId" : "4",
        "challengeHeading" : "Binarysearch",
        "challengeText" : "Implement the binary-search-algorithm ..."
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

<a name="editChallenge"></a>
## 12. Edit Challenge

**Description** : Method to edit a challenge object.

**URL** : `/api/admin/editChallenge/{challengeId}`

**Method** : `PUT`

**Authorization required** : Yes (Object containing admin-token in Authorization field in HTTP header)
```json
{
    "admin-token": "[valid admin-token]",
}
```

**Parameters** :

Note: Parameters that are not required can be skipped. If so, the specific parameter must not occur in the passed path!

The following object should be passed in the HTTP-Body:
```json
{
    "challenge" : {
        "challengeHeading" : "[challengeHeading]",
        "challengeText" : "[challengeText]"    
    }
}
```
| Name             | Description | Required | Note | Example |
| ---------------- | ----------- | -------- | ---- | ------- |
| challengeHeading | The heading of the single challenge. | No | | "Binarysearch" |
| challengeText    | The description-text of the single challenge. | No |  | "Implement the binary-search-algorithm ..." |

<br>

### Success Response

**Code** : `200 OK`

**Content** : The API returns the updated challenge-object.

**Example** :
```json
{
    "challenge" : {
        "challengeId" : "4",
        "challengeHeading" : "Binarysearch",
        "challengeText" : "Implement the binary-search-algorithm ..."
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

<a name="deleteChallenge"></a>
## 13. Delete Challenge

**Description** : Method to delete a challenge object.

**URL** : `/api/admin/deleteChallenge/{challengeId}`

**Method** : `DELETE`

**Authorization required** : Yes (Object containing admin-token in Authorization field in HTTP header)
```json
{
    "admin-token": "[valid admin-token]",
}
```

**Parameters** :

Note: Parameters that are not required can be skipped. If so, the specific parameter must not occur in the passed path!

| Name             | Description | Required | Note | Example |
| ---------------- | ----------- | -------- | ---- | ------- |
| challengeId      | The ID of the single challenge. | Yes | ChallengeId only consists of numerical values. | 4 |

<br>

### Success Response

**Code** : `200 OK`

**Content** : The API returns a success object.

**Example** :
```json
{
    "success":"true"
}
```

<br>

### Error Responses

`403 Forbidden` : The requestor does not have the required rights to access the ressource.

`404 Not Found` : The requested ressource can not be located. 

`500 Internal Server Error` : The server can't process the request due to an internal error.