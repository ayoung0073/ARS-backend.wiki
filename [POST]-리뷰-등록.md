
| Method | URL  | Description      |
| ------ | ------ | --------- |
| POST    | /api/problems/{problemId}/reviews| 리뷰 등록 |

<br>

<img width="800" src="https://user-images.githubusercontent.com/69340410/128604327-1c7d1217-04c8-42a1-afa0-09f611bec15f.png" />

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
    "content":"테스트 내용",
    "notificationDate":"2022-07-22"
}
```
| Field | Description  |Required|
| ------ | ------ | ---|
|content| 문제 내용|O|
|notificationDate| 알림 날짜|O|

## Response
### Success
```json
{
    "status": 200,
    "message": "리뷰 등록 성공입니다.",
    "data": null
}
```

| Field | Description  |
| ------ | ------ | 
|status    | 상태 코드|
|message| 성공 메세지|
|data| 데이터 X|

### Fail
- 입력 제대로 하지 않은 경우 (+ 알림 날짜 "yyyy-mm-dd" 형식 맞추지 않은 경우)
```json
{
    "status": 400,
    "message": "Invalid Input Value",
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




