
| Method | URL  | Description      |
| ------ | ------ | --------- |
| DELETE    | /api/guests/{guestId}|방명록 삭제|

<br>

<img width="900" src="https://user-images.githubusercontent.com/69340410/128604532-eaa33e79-d26d-488e-919f-ae3664e82fd1.png" />

익명도 가능하기 때문에 관리자(저)만 삭제 가능합니다. 
## Request Header
```json
{
    "Authorization": "[토큰]"
}
```


## Response 
### Success
```json
{
    "status": 200,
    "message": "방명록 삭제 성공입니다.",
    "data": null
}
```

| Field | Description  |
| ------ | ------ | 
|status    | 상태 코드|
|message| 성공 메세지|
|data| 데이터 X|

### Fail
- 토큰 잘못된 경우 
```json
{
    "status": 400,
    "message": "Json Write Error",
    "data": null
}
```

- 문제 존재하지 않는 경우
```json
{
    "status": 400,
    "message": "Entity Not Found",
    "data": null
}
```

- 서버 에러
```json
{
    "status": 500,
    "message": "Internal Server Error",
    "data": null
}
```




