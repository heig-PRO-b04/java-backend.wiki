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

### Error
On error, a HTTP code of 403 will be returned.
```json
{
    "message"   : "You are not authorized.",
}
```
### Success
```json
{
    "token"   : "ab5j20dk"
}
```

## POST : /api/answer/567/123/789
```json
{
    "title"         : "Hello world.",
    "description"   : "This is a description.",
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