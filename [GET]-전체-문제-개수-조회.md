
| Method | URL  | Description      |
| ------ | ------ | --------- |
| GET    | /api/problems/count| 문제 전체 개수 조회 |

<br>

<img width="100" src="https://user-images.githubusercontent.com/69340410/128596557-a2046bea-5dd4-458c-8fc3-812d03236617.png" />


## Response
### Success
```json
{
    "status": 200,
    "message": "문제 개수 조회 성공입니다.",
    "data": 11
}
```

| Field | Description  |
| ------ | ------ | 
|status    | 상태 코드|
|message| 성공 메세지|
|data| 문제 전체 개수|

### Fail
- 서버 에러
```json
{
    "status": 500,
    "message": "Internal Server Error",
    "data": null
}
```




