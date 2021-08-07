
| Method | URL                                        | Description      |
| ------ | ---------------------------- | --------- |
| GET    | /api/problems| 태그, 난이도 별 문제 리스트 조회 |

<br>
<img width="800" src="https://user-images.githubusercontent.com/69340410/128595846-3e9fa2d4-1c1d-4ed9-aacd-495ace7343dc.png" />

#### Query Params

| Param |  Description      |Required|Default|
| ------  | --------- |---|--|
| tag    | 태그 이름|X|전체("")|
| step    | 난이도 (1~5)|X|전체(0)|
| page    |  페이지 번호|X|0|
| size    |  문제 개수 |X|12|

tag와 step 모두 입력하는 경우 전체 조회됩니다.

### Example
```
/api/problems?tag=백준&size=3
```

## Response
마이페이지의 사용자 정보는 사용자 정보 조회 정보와 동일합니다.
### Success
- 북마크 존재하는 경우
```json
{
    "status": 200,
    "message": "문제 리스트 조회 성공입니다.",
    "data": [
        {
            "id": 97,
            "title": "10844. 쉬운 계단 수",
            "link": "https://www.acmicpc.net/problem/10844",
            "step": 1,
            "notificationDate": "2021-11-07",
            "tagList": [
                {
                    "id": 91,
                    "tag": {
                        "id": 2,
                        "tagName": "백준"
                    }
                },
                {
                    "id": 92,
                    "tag": {
                        "id": 3,
                        "tagName": "DP"
                    }
                }
            ]
        },
        {
            "id": 96,
            "title": "2293. 동전 1",
            "link": "https://www.acmicpc.net/problem/2293",
            "step": 3,
            "notificationDate": "2021-08-21",
            "tagList": [
                {
                    "id": 89,
                    "tag": {
                        "id": 2,
                        "tagName": "백준"
                    }
                },
                {
                    "id": 90,
                    "tag": {
                        "id": 3,
                        "tagName": "DP"
                    }
                }
            ]
        },
        {
            "id": 89,
            "title": "12865. 평범한 배낭",
            "link": "https://www.acmicpc.net/problem/12865",
            "step": 5,
            "notificationDate": "2021-11-07",
            "tagList": [
                {
                    "id": 81,
                    "tag": {
                        "id": 2,
                        "tagName": "백준"
                    }
                },
                {
                    "id": 82,
                    "tag": {
                        "id": 3,
                        "tagName": "DP"
                    }
                }
            ]
        }
    ]
}
```

ㅤ
### Fail

- 서버 에러
```json
{
    "status": 500,
    "message": "Internal Server Error",
    "data": null
}
```




