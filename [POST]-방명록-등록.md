
| Method | URL  | Description      |
| ------ | ------ | --------- |
| POST    | /api/problems/{problemId}/reviews| 리뷰 등록 |

<br>

<img width="800" src="https://user-images.githubusercontent.com/69340410/128604430-d5a592df-97bc-452b-a727-adf5b34accb1.png" />

## Request Header
```json
{
    "Content-Type": "application/json"
}
```

## Request Body
```json
{
    "nickname":"익명",
    "content":"테스트"
}
```
| Field | Description  |Required|
| ------ | ------ | ---|
|nickname| 닉네임|O|
|nickname| 방명록 |O|

## Response
### Success
```json
{
    "status": 200,
    "message": "방명록 등록 성공입니다.",
    "data": null
}
```

| Field | Description  |
| ------ | ------ | 
|status    | 상태 코드|
|message| 성공 메세지|
|data| 데이터 X|

### Fail
- 서버 에러
```json
{
    "status": 500,
    "message": "Internal Server Error",
    "data": null
}
```




