# Moderators API
All of theses requests are to be made by moderators only.

## Poll
### Create a new Poll
URL should be of the form `/api/mod/nbMod/poll/`

#### Request

`POST : /api/mod/567/poll/`

```json
{
    "token"         : "ab5j20dk",
    "title"         : "My new exciting poll"
}
```

#### Success
```json
{
    "idModerator"   : 567,
    "idPoll"        : 123,
    "title"         : "My new exciting poll"
}
```

### Update an existing Poll
URL should be of the form `/api/mod/nbMod/poll/nbPoll`

#### Request

`PUT : /api/mod/567/poll/`

```json
{
    "token"         : "ab5j20dk",
    "title"         : "My apparentlny not so exciting poll"
}
```

__Note__: You only need to specify the data you would like to change.

#### Success
```json
{
    "idModerator"   : 567,
    "idPoll"        : 123,
    "title"         : "My apparentlny not so exciting poll"
}
```

### Delete an existing Poll
URL should be of the form `/api/mod/nbMod/poll/nbPoll`

#### Request
`DELETE : /api/mod/567/poll/123`

```json
{
    "token"         : "ab5j20dk"
}
```

#### Success
```json
{
    "message"       : "Poll deleted"
}
```

## Questions
### Create a new question in a poll
#### Request
URL should be of the form `/api/mod/nbMod/poll/nbPoll/question`

`POST : /api/mod/567/poll/123/question`
```json
{
    "token"         : "ab5j20dk",
    "title"         : "First Question Ever",
    "details"       : "Comment",
    "visibility"    : true,
    "answersMin"    : 1,
    "answersMax"    : 42
}
```
Attributs `visibility`, `answersMin` and `answersMax` are __optionnal__.

#### Success
```json
{
    "idModerator"   : 567,
    "idPoll"        : 123,
    "idQuestion"    : 789,
    "title"         : "First Question Ever",
    "details"       : "Comment",
    "visibility"    : true,
    "answersMin"    : 1,
    "answersMax"    : 42
}
```

### Update an existing question in a poll
#### Request
URL should be of the form `/api/mod/nbMod/poll/nbPoll/question/nbQuestion`

`PUT : /api/mod/567/poll/123/question/789`
```json
{
    "token"         : "ab5j20dk",
    "title"         : "First Question Ever",
    "details"       : "Comment",
    "visibility"    : false,
    "answersMin"    : 1,
    "answersMax"    : 42
}
```
__Note__: You only need to specify the data you would like to change.

#### Success
```json
{
    "idModerator"   : 567,
    "idPoll"        : 123,
    "idQuestion"    : 789,
    "title"         : "First Question Ever",
    "details"       : "Comment",
    "visibility"    : false,
    "answersMin"    : 1,
    "answersMax"    : 42
}
```

### Delete an existing question
URL should be of the form `/api/mod/nbMod/poll/nbPoll/question/nbQuestion`

#### Request
`PUT : /api/mod/567/poll/123/question/789`

```json
{
    "token"         : "ab5j20dk"
}
```

#### Success
```json
{
    "message"       : "Question deleted"
}
```

## Answers
### Create an Answer
#### Request
URL should be of the form `/api/mod/nbMod/poll/nbPoll/question/nbQuestion`

`POST : /api/mod/567/poll/123/question/789`
```json
{
    "token"         : "ab5j20dk",
    "title"         : "First Answer",
    "description"   : "This is a description."
}
```

#### Success
```json
{
    "idModerator"   : 567,
    "idPoll"        : 123,
    "idQuestion"    : 789,
    "idAnswer"      : 1234,
    "title"         : "First Answer",
    "description"   : "This is a description."
}
```

### Udate an Answer
#### Request
URL should be of the form `/api/mod/nbMod/poll/nbPoll/question/nbQuestion/answer/nbAnswer`

`PUT : /api/mod/567/poll/123/question/789/answer/1233`
```json
{
    "token"         : "ab5j20dk",
    "title"         : "First Answer",
    "description"   : "This is a new description."
}
```
__Note__: You only need to specify the data you would like to change.

#### Success
```json
{
    "idModerator"   : 567,
    "idPoll"        : 123,
    "idQuestion"    : 789,
    "idAnswer"      : 1234,
    "title"         : "First Answer",
    "description"   : "This is a new description."
}
```
### Delete an Answer
`DELETE : /api/answer/567/123/789/1234`

```json
{
    "message"       : "Answer deleted"
}
```
