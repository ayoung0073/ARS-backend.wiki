
| Method | URL  | Description      |
| ------ | ------ | --------- |
| POST    | /api/problems| 문제 등록 |

<br>

<img width="800" src="https://user-images.githubusercontent.com/69340410/128596889-94e7905d-93d6-4396-87c3-bd6fbc3572a1.png" />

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
    "title":"테스트",
    "content":"테스트",
    "link":"test.com",
    "notificationDate":"2022-07-22",
    "tagList":["테스트", "백준"]
}
```
| Field | Description  |Required|
| ------ | ------ | ---|
|title    | 문제 이름(제목)|O|
|content| 문제 내용|O|
|link| 문제 링크|O|
|notificationDate| 알림 날짜|O|
|tagList| 태그명 리스트|O|

## Response
### Success
```json
{
    "status": 200,
    "message": "문제 등록 성공입니다.",
    "data": 100
}
```

| Field | Description  |
| ------ | ------ | 
|status    | 상태 코드|
|message| 성공 메세지|
|data| 문제 인덱스|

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




