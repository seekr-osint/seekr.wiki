# data.json

data.json is you main database.

## Structure

```json
{"1":
   {"id":"1",
    "maidenname":"Doe",
    "name":"John Doe",
    "age":23,
    "bday":"1.1.2000",
    "address":"That Street. 1, NYC, US",
    "phone":"+12 34567890",
    "ssn":"1234",
    "civilstatus":"Married",
    "kids":"1",
    "hobbies":"Coding",
    "email":"johndoe@placeholder.com",
    "occupation":"Accountant",
    "prevoccupation":"Mailman",
    "education":"The School",
    "military":"First Lieutenant",
    "religion":"None",
    "pets":"Cat",
    "club":"Chess Club",
    "legal":"Divorce with Jane Doe",
    "political":"Middle",
    "notes":"Very cool guy",
    "accounts":
        {"GitHub":
            {"service":"GitHub",
             "id":"1234567890",
             "username":"johndoe",
             "url":"https://github.com/johndoe",
             "profilePicture":["really long base64 string"],
             "imgHash":[123],
             "bio":["Hi! I am John Doe"],
             "firstname":"",
             "lastname":""},
        "SlideShare":
            {"service":"SlideShare",
             "id":"",
             "username":"johndoe",
             "url":"https://slideshare.net/johndoe",
             "profilePicture":["really long base64 string"],
             "imgHash":[123],
             "bio":null,
             "firstname":"",
             "lastname":""}},
    "notaccounts":null}}
```

## Curl Commands

### addAccounts
```sh
curl http://localhost:8080/people/3/addAccounts/9glenda
```

### getAccounts
```sh
curl http://localhost:8080/getAccounts/johndoe
```
```json
        {"GitHub":
            {"service":"GitHub",
             "id":"1234567890",
             "username":"johndoe",
             "url":"https://github.com/johndoe",
             "profilePicture":["really long base64 string"],
             "imgHash":[123],
             "bio":["Hi! I am John Doe"],
             "firstname":"",
             "lastname":""},
        "SlideShare":
            {"service":"SlideShare",
             "id":"",
             "username":"johndoe",
             "url":"https://slideshare.net/johndoe",
             "profilePicture":["really long base64 string"],
             "imgHash":[123],
             "bio":null,
             "firstname":"",
             "lastname":""}
        }

```
## add single account
```
curl http://localhost:8080/people/4/addAccount --include --header "Content-Type: application/json" --request "POST" --data '       {
            "service": "slideshare",
            "id": "",
            "username": "9glenda",
            "url": "",
            "profilePicture": null,
            "bio": null
        }'
```