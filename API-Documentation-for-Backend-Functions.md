[ Admin Functions ](#adminFunctions)
1. [ Admin Login ](#adminLogin)
2. [ Create Applicant ](#createApplicant)

<br>
<br>

<a name="adminFunctions"></a>
# Admin Functions

<a name="adminLogin"></a>
## 1. Admin Login

**Description** : Method to authenticate admin-credentials.

**URL** : `/api/admin/login`

**Method** : `POST`

**Authorization required** : YES (Object containing username and password in Authorization field in HTTPS header)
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

**Authorization required** : YES (Admin-Token in Authorization field in HTTPS header)

**Parameters** :
| Name           | Description | Required | Note | Example |
| -------------- | ----------- | -------- | ---- | ------- |
| applicationID  | The ID of the application. | Yes | ApplicationID is bound to each single application. It is possible to have multiple applicationIDs for one applicant. | 1F2g591A |
| applicantEmail | The email adress that is used for the specific application. | Yes |  | applicant@gmail.com |
| challengeID    | The ID of the single challenge. | No | ChallengeID only consists of numerical values.<br>Default: random | 4 |
| days           | The maximum number of days that can be taken to complete the coding-challenge. | No | Default: 3 | 5 |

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

