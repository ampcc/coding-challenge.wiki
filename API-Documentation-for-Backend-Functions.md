# API-Documentation for Backend Functions

1. [ Create Applicant. ](#createApplicant)
<br>
<br>

<a name="createApplicant"></a>
## 1. Create Applicant

**Description** : Method to create one applicant.

**URL** : `/api/createApplicant?applicantID=applicationID&email=applicantEmail&challengeID=challengeID&days=days`

**Method** : `POST`

**Authorization required** : YES (Admin-Token in Authorization Field in HTTPS Header)

**Parameters** :
| Name           | Description | Note | Example |
| -------------- | ----------- | ----------- | ---- |
| applicationID  | The ID of the application. | ApplicationID is bound to each single application. It is possible to have multiple applicationIDs for one applicant. | 1F2g591A |
| applicantEmail | The email adress that is used for the specific application. |  | applicant@gmail.com |
| challengeID    | The ID of the single challenge. | ChallengeID only consists of numerical values.<br>Default: random | 4 |
| days           | The maximum number of days that can be taken to complete the coding-challenge. | Default: 3 | 5 |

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

`401 Unauthorized` : The given credentials in the HTTPS Header are not correct.

`404 Not Found` : The requested ressource can not be located. 

`500 Internal Server Error` : The server can't process the request due to an internal error.

