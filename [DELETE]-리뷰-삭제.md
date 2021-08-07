
| Method | URL  | Description      |
| ------ | ------ | --------- |
| DELETE    | /api/reviews/{reviewId}| 리뷰 삭제|

<br>

<img width="100" src="https://user-images.githubusercontent.com/69340410/128603984-d8e823a4-1493-4f2a-902e-9257cb3e7f0c.png" />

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
    "message": "리뷰 삭제 성공입니다.",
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

- 리뷰 존재하지 않는 경우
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




