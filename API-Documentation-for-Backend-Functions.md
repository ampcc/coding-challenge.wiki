[ Admin Functions ](#adminFunctions)
1. [ Admin Login ](#adminLogin)
2. [ Create Applicant ](#createApplicant)
3. [ Edit Applicant ](#editApplicant)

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

<a name="createApplicant"></a>
## 2. Create Applicant

**Description** : Method to create one applicant.

**URL** : `/api/admin/createApplicant?applicantID=applicationID&email=applicantEmail&challengeID=challengeID&days=days`

**Method** : `GET`

**Authorization required** : Yes (Admin-Token in Authorization field in HTTPS header)

**Parameters** :
| Name           | Description | Required | Note | Example |
| -------------- | ----------- | -------- | ---- | ------- |
| applicationID  | The ID of the application. | Yes | ApplicationID is bound to each single application. It is possible to have multiple applicationIDs for one applicant. | 1F2g591A |
| applicantEmail | The email adress that is used for the specific application. | Yes |  | applicant@gmail.com |
| challengeID    | The ID of the single challenge. | No | ChallengeID only consists of numerical values.<br>Default: random | 4 |
| days           | The maximum number of days that can be taken to complete the coding-challenge. | No | Always rounds up to 23:59 of the last specified day.<br>Default: 3 | 5 |

<br>

### Success Response

**Code** : `200 OK`

**Content** : The API returns an authentication object.

**Example** : 
```json
{
    "account": {
        "passphrase": "a4Xz!5T%",
        "applicantKey": "ea2c7f381b5f6a805cfa1b1a68ab9724e94ed819"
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

<a name="editApplicant"></a>
## 3. Edit Applicant

**Description** : Method to edit one applicant.

**URL** : `/api/admin/editApplicant?applicantID=applicationID&applicantStatus=applicantStatus&challengeID=challengeID&extendDays=extendDays`

**Method** : `GET`

**Authorization required** : Yes (Admin-Token in Authorization field in HTTPS header)

**Parameters** :
| Name           | Description | Required | Note | Example |
| -------------- | ----------- | -------- | ---- | ------- |
| applicationID  | The ID of the application to edit. | Yes | ApplicationID is bound to each single application. It is possible to have multiple applicationIDs for one applicant. | 1F2g591A |
| applicantStatus | The current status of the application. | No | ApplicantStatus only consists of numerical values. | 2 |
| challengeID    | The ID of the single challenge. | No | ChallengeID only consists of numerical values. | 4 |
| extendDays     | Additional number of days that the applicant gets to complete the challenge. | No | Always rounds up to 23:59 of the last specified day. | 5 |

<br>

### Success Response

**Code** : `200 OK`

**Content** : The API returns an applicant object.

**Example** : 
```json
{
    "applicant": {
        "applicantId" : "1F2g591A",
        "applicantKey" : "ea2c7f381b5f6a805cfa1b1a68ab9724e94ed819",
        "passphrase" : "a4Xz!5T%",
        "challengeId" : 3,
        "operatingSystem" : "MacOS 13.0.1" 
        "programmingLanguage" : "Python"
        "expiry" : "Sun Dec 31 2023 23:59:00 GMT+0100 (Mitteleuropäische Normalzeit)",
        "submission" : "Thu Dec 28 2023 11:23:22 GMT+0100 (Mitteleuropäische Normalzeit)",
        "githubRepo" : "https://github.com/ampcc/applicant1F2g591A_coding-challenge2",
        "status" : 2
    }
}
```

<br>

### Error Responses

`403 Forbidden` : The requestor does not have the required rights to access the ressource.

`404 Not Found` : The requested ressource can not be located. 

`500 Internal Server Error` : The server can't process the request due to an internal error.