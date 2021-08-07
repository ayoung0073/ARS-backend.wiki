
| Method | URL  | Description      |
| ------ | ------ | --------- |
| GET    | /api/guests| 방명록 리스트 조회 |

<br>

<img width="800" src="https://user-images.githubusercontent.com/69340410/128596606-25a603e5-349f-4d07-9534-049098b61509.png" />


## Response
### Success
```json
{
    "status": 200,
    "message": "방명록 목록 조회 성공입니다.",
    "data": [
        {
            "id": 48,
            "nickname": "익명",
            "content": "ㅇㄹㅇㅁㄹㅇㄹㄴ",
            "createdDate": "2021-08-04"
        },
        {
            "id": 47,
            "nickname": "익명",
            "content": "ㄹㅇㄹㅇ",
            "createdDate": "2021-08-04"
        },
        {
            "id": 46,
            "nickname": "익명",
            "content": "ㄹㅁㅇㄹㅁㄴ",
            "createdDate": "2021-08-04"
        },
        {
            "id": 45,
            "nickname": "익명",
            "content": "fdsafads",
            "createdDate": "2021-08-04"
        },
        {
            "id": 44,
            "nickname": "익명",
            "content": "dfasdfdfasf",
            "createdDate": "2021-08-04"
        },
        {
            "id": 43,
            "nickname": "익명",
            "content": "fadfadf",
            "createdDate": "2021-08-04"
        },
        {
            "id": 42,
            "nickname": "익명",
            "content": "dfadfsdf",
            "createdDate": "2021-08-04"
        },
        {
            "id": 41,
            "nickname": "익명",
            "content": "fdadfdsf",
            "createdDate": "2021-08-04"
        },
        {
            "id": 40,
            "nickname": "익명",
            "content": "adfasdfdasf",
            "createdDate": "2021-08-04"
        },
        {
            "id": 39,
            "nickname": "익명",
            "content": "fdafsdfadsf",
            "createdDate": "2021-08-04"
        }
    ]
}
```

| Field | Description  |
| ------ | ------ | 
|status    | 상태 코드|
|message| 성공 메세지|
|data[i].id| 방명록 인덱스|
|data[i].nickname| 방명록 작성자 닉네임|
|data[i].content| 방명록 작성 내용|
|data[i].createdDate| 작성 날짜|


### Fail
- 서버 에러
```json
{
    "status": 500,
    "message": "Internal Server Error",
    "data": null
}
```




