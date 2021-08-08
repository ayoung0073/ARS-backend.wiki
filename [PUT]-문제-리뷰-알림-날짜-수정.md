
| Method | URL  | Description      |
| ------ | ------ | --------- |
| PUT    | /api/problems/{problemId}/notification| 문제 리뷰 알림 날짜 수정|

<br>

<img width="800" src="https://user-images.githubusercontent.com/69340410/128620599-faab0015-8f18-4b49-8aad-8988467e68c6.png" />

## Request Header
```json
{
    "Content-Type": "application/json",
    "Authorization": "[토큰]"
}
```
## Request Body
```json
{
    "notificationDate": "2021-07-03"
}
```

| Field | Description  |
| ------ | ------ | 
|notificationDate    | 수정할 알림 날짜 ("YYYY-MM-DD")|

## Response 
### Success
```json
{
    "status": 200,
    "message": "문제 수정 성공입니다.",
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
- 서버 에러
```json
{
    "status": 500,
    "message": "Internal Server Error",
    "data": null
}
```




