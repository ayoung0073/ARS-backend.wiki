
| Method | URL  | Description      |
| ------ | ------ | --------- |
| GET    | /api/members/check| 멤버 인증 |

<br>

## Request Header
```json
{
    "Authorization": "[토큰]"
}
```
헤더에 토큰을 담아 요청합니다.

## Response
### Success
```json
{
    "status": 200,
    "message": "인증 성공입니다.",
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
- 인증 실패
```json
{
    "status": 400,
    "message": "Authorization Exception",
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




