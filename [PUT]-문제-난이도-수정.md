
| Method | URL  | Description      |
| ------ | ------ | --------- |
| PUT    | /api/problems/{problemId}/step| 문제 난이도 수정|

<br>

<img width="800" src="https://user-images.githubusercontent.com/69340410/128603907-afe2b93f-a7a7-40e9-950b-6dc137abbe30.png" />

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
    "step": 3
}
```

| Field | Description  |
| ------ | ------ | 
|step    | 수정할 난이도 (1~5)|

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




