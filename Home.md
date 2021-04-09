[[Convention rule]]

# Entity Relationship Diagram

![](https://github.com/isaac56/todo-list/blob/dev/BE/Doc/ERD.png)

# Server Api
## POST /api/cards/{열 이름}
**{열 이름(todo, doing, done)}에 해당하는 카드 목록을 가져옵니다**
- request body: empty
- response success code: 200
- response body:
```
[
    {
        "id": 카드pk,
        "user": 유저pk,
        "title": 카드제목,
        "content": 카드내용,
        "priority": 정렬순위(ex: 1.23),
        "columnType": 열 이름,
        "deleted": false
    },
    {
        "id": 카드pk,
        "user": 유저pk,
        "title": 카드제목,
        "content": 카드내용,
        "priority": 정렬순위(ex: 1.23),
        "columnType": 열 이름,
        "deleted": false
    },
    ...
]
```

## POST /api/cards/
**새로운 Card 생성을 요청합니다.**
- request body
```
{
    "title": 카드제목,
    "content": 카드내용,
    "priority": 정렬순위(ex: 1.21),
    "columnType": 열 이름(todo, doing, done)
}
```
- response success code: 201
- response body: 등록된 카드 정보 반환
```
{
    "id": 카드pk,
    "user": 유저pk,
    "title": 카드제목,
    "content": 카드내용,
    "priority": 1.21,
    "columnType": 열 이름,
    "deleted": false
}
```
## PUT /api/cards/{cardId}
**cardId에 해당하는 카드 수정**
- request body
```
{
    "title": 카드제목,
    "content": 카드내용,
    "priority": 정렬순위(ex: 1.21),
    "columnType": 열 이름(todo, doing, done)
}
```
- response success code: 200
- response body: 변경된 카드 정보 반환
```
{
    "id": 카드pk,
    "user": 유저pk,
    "title": 카드제목,
    "content": 카드내용,
    "priority": 1.21,
    "columnType": 열 이름,
    "deleted": false
}
```
## DELETE /api/cards/{cardId}
**{cardId}에 해당하는 카드 삭제**
- request body: emtpy
- response success code: 204
- response body: empty
