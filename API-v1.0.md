# Généralités

+ Utilisation des codes de réponse standard HTTP.

## Demande d'authentification
Demandent une authentification de modérateur.

### Request
`POST: /api/auth/`

```json
{
    "username" : "guy-laurent",
    "password" : "1234",
}
```

### Failure
On error, a HTTP code of 403 will be returned.
```json
{
    "message"   : "You are not authorized."
}
```

### Success
```json
{
    "token"   : "ab5j20dk"
}
```
## Create a new question to a poll
Only moderators can do this.

### Request
URL should be of the form `/api/mod/nbMod/poll/nbPoll/question`

`POST : /api/mod/567/poll/123/question`
```json
{
    "token"         : "ab5j20dk",
    "title"         : "Hello world",
    "details"       : "Commentaire",
    "visibility"    : true,
    "answersMin"    : 1,
    "answersMax"    : 42
}
```
Attributs `visibility`, `answersMin` and `answersMax` are __optionnal__.

### Failure
Correct HTTP error code.
```json
{
    "message" : "An error occured and this is a specific error msg"
}
```
### Success
```json
{
    "idModerator"   : 567,
    "idPoll"        : 123,
    "idQuestion"    : 789,
    "title"         : "Hello world",
    "details"       : "Commentaire",
    "visibility"    : true,
    "answersMin"    : 1,
    "answersMax"    : 42
}
```
## Create a new answer to a question
Only moderators can do this.

### Request
URL should be of the form `/api/mod/nbMod/poll/nbPoll/question/nbQuestion`

`POST : /api/mod/567/poll/123/question/789`
```json
{
    "token"         : "ab5j20dk",
    "title"         : "Hello world.",
    "description"   : "This is a description."
}
```

### Failure
Correct HTTP error code.
```json
{
    "message" : "An error occured and this is a specific error msg"
}
```
### Success
```json
{
    "idModerator"   : 567,
    "idPoll"        : 123,
    "idQuestion"    : 789,
    "idAnswer"      : 1234,
    "title"         : "Hello world.",
    "description"   : "This is a description."
}
```

## PUT : /api/answer/567/123/789/1234
```json
{
    "title"         : "Hello world.",
}
```
```json
{
    "idModerator"   : 567,
    "idPoll"        : 123,
    "idQuestion"    : 789,
    "idAnswer"      : 1234,
    "title"         : "Hello world.",
    "description"   : "This is a description.",
}
```

## DELETE : /api/answer/567/123/789/1234
```json
{
    "message"   : "It went wrong."
}
```

Demande un token de session.
## GET : /api/answer?moderator=567&poll=123&question=789
```json
[
    {
        "idModerator"   : 567,
        "idPoll"        : 123,
        "idQuestion"    : 789,
        "idAnswer"      : 1234,
        "title"         : "Hello world.",
        "description"   : "This is a description.",
    },
    {
        "idModerator"   : 567,
        "idPoll"        : 123,
        "idQuestion"    : 789,
        "idAnswer"      : 1235,
        "title"         : "Hello world 2.",
        "description"   : "This is a description 2.",
    },
]
```

## GET : /api/answer/567/123/789/1234
```json
{
    "idModerator"   : 567,
    "idPoll"        : 123,
    "idQuestion"    : 789,
    "idAnswer"      : 1234,
    "title"         : "Hello world.",
    "description"   : "This is a description.",
}
```