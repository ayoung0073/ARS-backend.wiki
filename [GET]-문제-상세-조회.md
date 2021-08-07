
| Method | URL  | Description      |
| ------ | ------ | --------- |
| GET    | /api/problems/{problemId}| 문제 상세 조회 |

<br>

<img width="800" src="https://user-images.githubusercontent.com/69340410/128596254-1138070c-16e8-4faa-abc0-9fa35f1553f7.png" />



### Example
```
[GET] /api/problems/89
```

## Response
### Success
```json
{
    "status": 200,
    "message": "문제 상세 조회 성공입니다.",
    "data": {
        "id": 89,
        "title": "12865. 평범한 배낭",
        "link": "https://www.acmicpc.net/problem/12865",
        "step": 5,
        "notificationDate": "2021-11-07",
        "reviewList": [
            {
                "createdDate": "2021-08-05T01:57:00.802448",
                "modifiedDate": "2021-08-05T01:57:00.802448",
                "id": 81,
                "content": "두 번째 풀이 방법이다.\n```\nimport sys\ninput = sys.stdin.readline\n\nn, k = map(int, input().split())\narr = []\nweights = [0] * (n + 1)\nvalues = [0] * (n + 1)\n\nfor i in range(1, n + 1):\n  weights[i], values[i] = map(int, input().split())\n\ndp = [[0] * (k + 1) for _ in range(n + 1)]\n\nfor i in range(1, n + 1):\n  for j in range(1, k + 1):\n    if j < weights[i]:\n      dp[i][j] = dp[i - 1][j]\n    else:\n      dp[i][j] = max(dp[i - 1][j - weights[i]] + values[i], dp[i - 1][j])\n\nprint(dp[n][k])\n```\n물건의 개수와 `k` 만큼 이중 반복을 돌린다. \n현재 물건 무게가 돌고 있는 무게(`j`)보다 크면 더이상 물건을 넣을 수 없으므로(무게가 `j`일 때의 기준) 이전 무게를 유지한다. \n크지 않다면 현재 물건을 넣을 때의 가치와 넣지 않을 때의 가치를 비교해서 최댓값(`dp[i][j]`)을 갱신한다. \n`dp[i]`의 값들은 계속 최댓값으로 갱신된다. "
            },
            {
                "createdDate": "2021-08-04T04:13:33.379464",
                "modifiedDate": "2021-08-04T04:13:33.379464",
                "id": 78,
                "content": "한 번 풀어본 문젠데 또 못 풀었다.\nDP는 알다가도 모를 애다,,;\n\n일단 알코리즘에서 배운 대로 재귀 함수를 이용했다. (다른 방식도 추가해야 함.)\n코드를 살펴보자\n```\nimport sys\ninput = sys.stdin.readline\n\nn, k = map(int, input().split())\narr = []\nfor _ in range(n):\n  arr.append(list(map(int, input().split()))) # 입력\n\n# 시간 초과를 막기 위한 dp 배열\ndp = [[0] * (k + 1) for _ in range(n)]\n\ndef pack(idx, w): # 재귀 함수\n  if idx == n:\n    return 0\n  if w >= k:\n    return 0\n  if dp[idx][w] == 0:\n    \n    v1 = 0\n    if w + arr[idx][0] <= k: # 현재 물건을 포함할 때 버틸 수 있으면 v1 갱신\n      v1 = arr[idx][1] + pack(idx + 1, w + arr[idx][0])\n    v2 = pack(idx + 1, w) # 현재 물건을 포함하지 않은 경우\n\n    max_value = max(v1, v2) # 더 큰 가치를 선택 \n    dp[idx][w] = max_value \n\n  return dp[idx][w]\nprint(pack(0, 0))\n```\n코드를 보면 바로 이해할 수 있지만,,\ndp 배열을 뭘 기준으로 선언하고 무슨 값을 대입해야할지를 다음번에 풀면 생각날 수 있을지 의문이다.\n\ndp 배열이 없어도 문제는 풀리지만 시간 초과가 발생해 제출하면 틀린다. \ndp는 메모이제이션으로, 시간 단축을 위한 배열이다.\n\n`dp[idx][w]`는 `pack(idx, w)`의 반환값이 된다. (딱 한 번! 최대 가치)\n\n가치를 `v1`, `v2`로 나누는 이유는 현재 물건을 포함하지 않고 다른 물건을 포함할 때 가치가 더 높아질 수도 있기 때문이다. \n\n예를 들어,\nk = 7이고 현재 포함된 무게가 4라고 하자.\n물건 1, 2, 3이 남았다고 해보자.\n```\n물건 1 : (2, 1)\n물건 2 : (2, 2)\n물건 3 : (1, 3)\n```\n\n여기서 최대 가치를 구하려면, 물건1을 제외하고 물건2와 물건 3이 담아져야 한다.\n그렇기 때문에 현재 물건을 포함하지 않은 경우도 생각해야 모든 상황을 고려할 수 있다."
            }
        ],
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
}
```

| Field | Description  |
| ------ | ------ | 
| status    | 상태 코드|
|message| 성공 메세지|
|data.id| 문제 인덱스|
|data.title| 문제 이름(제목)|
|data.link| 문제 링크|
|data.step| 문제 난이도|
|data.notificationDate| 성공 메세지|
|data.reviewList| 문제 리뷰 리스트 |
|data.tagList| 문제 태그 리스트|

### Fail
- 문제 존재하지 않는 경우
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




