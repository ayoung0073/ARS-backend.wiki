
| Method | URL  | Description      |
| ------ | ------ | --------- |
| POST    | /api/members/google| 구글 로그인  |

<br>

<img width="150" src="https://user-images.githubusercontent.com/69340410/128604823-400c04ed-7806-4634-9a57-6000f682d0dc.png" />

## Request Header
```json
{
    "Content-Type": "application/json"
}
```

## Request Body
```json
{
    "accessToken": "[구글 액세슽 토큰]"
}


## Response
### Success
```json
{
    "status": 200,
    "message": "토큰 발급 성공입니다.",
    "data": {
               "nickname": "문아영",
               "access_token": "[서버 액세스 토큰]"
            }
}
```

| Field | Description  |
| ------ | ------ | 
|status    | 상태 코드|
|message| 성공 메세지|
|data| 닉네임, 액세스 토큰|

### Fail

- 서버 에러
```json
{
    "status": 500,
    "message": "Internal Server Error",
    "data": null
}
```




