
| Method | URL  | Description      |
| ------ | ------ | --------- |
| GET    | /api| 검색 리스트 조회(페이징 처리) |

<br>

<img width="800" src="https://user-images.githubusercontent.com/69340410/128596739-9406eb95-4190-4aa4-ac56-954757ec76ac.png" />

### Example
```
[GET] /api?search=dp&size=3&cursorId=111
```

## Response
### Success
```json
{
    "status": 200,
    "message": "검색 결과 조회 성공입니다.",
    "data": [
        {
            "id": 108,
            "problemId": 105,
            "title": "9251. LCS",
            "step": 4,
            "link": "https://www.acmicpc.net/problem/9251",
            "createdDate": "2021-08-08",
            "content": "```\n'''\nACAYKP\nCAPCAK\n'''\na = input()\nb = input()\n\nlen1 = len(a)\nlen2 = len(b)\n\ndp = [[0 for _ in range(len2 + 1)] for _ in range(len1 + 1)]\n# 1부터 값이 채워질 것이다.\n\nfor i in range(1, len1 + 1):\n\t# 1 ~ len1 - 1까지가 a의 요소들이 존재하고, len1에 답이 존재\n  for j in range(1, len2 + 1):\n    if a[i - 1] == b[j - 1]:\n      dp[i][j] = dp[i - 1][j - 1] + 1\n    else:\n      dp[i][j] = max(dp[i][j - 1], dp[i - 1][j])\n\n\nprint(dp[-1][-1]) # dp[len1][len2]\n```"
        },
        {
            "id": 107,
            "problemId": 104,
            "title": "5557. 1학년",
            "step": 2,
            "link": "https://www.acmicpc.net/problem/5557",
            "createdDate": "2021-08-08",
            "content": "```\n## 1학년\n'''\n11\n8 3 2 4 8 7 2 4 0 8 8\n'''\n\nimport sys\ninpuy = sys.stdin.readline\n\nn = int(input())\nnums = list(map(int, input().split()))\n\ndp = [[0 for _ in range(21)] for _ in range(n + 1)] # 0부터 20이하의 수가 index, 개수가 value\n\n# + 또는 - 를 넣어야 한다.\ndp[0][nums[0]] = 1 # dp[자릿수(인덱스))][해당값(만든 숫자)] = 경우의 수(해당 자릿수까지 계산하여 숫자가 만들어질 수 있는 경우의 수)\n# dp[0][nums[0]] => 처음에 8은 0번째 자릿수(인덱스)라고 치고, 계산없이 8이 들어간다. 즉 0번째 자릿수에서 8이 될 수 있는 경우의 수 1가지 \nfor i in range(1, n - 1): # 우리가 목표하는 값 nums[n - 1] 전까지 계산한다.\n# i 번째 자릿수(인덱스)를 계산한다.\n  for j in range(21): # 숫자를 만들 수 있는지 확인하는 0 ~ 20의 숫자 (인덱스가 아니라 만들 숫자를 위한 값이다.)\n    if j + nums[i] <= 20: # + 가능한 값일 때\n      dp[i][j + nums[i]] += dp[i - 1][j] # (i - 1)번째 dp에서 숫자가 j인 경우의 수를 더한다. \n    if j - nums[i] >= 0: # - 가능한 값일 때 \n      dp[i][j - nums[i]] += dp[i - 1][j]  # (i - 1)번째 dp에서 숫자가 j인 경우의 수를 더한다. \n\nprint(dp[n - 2][nums[n - 1]])\n```\n풀이 안 보고 풀려고 엄청나게 생각해냈다.\n결국 해냈다.. 요를레이호/ 호호\n설명은 주석을 참고.\n행복하다.... \n\n이전에도 풀었던 기록이 있는데 내가 혼자 푼 건진 모르겠다.\n"
        },
        {
            "id": 83,
            "problemId": 97,
            "title": "10844. 쉬운 계단 수",
            "step": 3,
            "link": "https://www.acmicpc.net/problem/10844",
            "createdDate": "2021-08-07",
            "content": "```\n# 길이가 N인 계단 수가 총 몇 개 있는지 구하는 문제\n\nn = int(input())\n# 현재 자릿 수까지의 경우의 수를 구해야 함.\n# dp[자릿수][현재 값] = 총 개수\n# 답 : sum(dp[n])\n\ndp = [[0 for _ in range(10)] for _ in range(n + 1)]\n\n# 첫 번째 자리수에는 0 제외하고 다 가능하다. 1로 초기화하자.\nfor i in range(1, 10):\n  dp[1][i] = 1\n\n# i는 자릿 수\nfor i in range(2, n + 1):\n  # 0 은 이전 숫자가 없으니 따로 구한다.\n  dp[i][0] += dp[i - 1][1]\n  # 1 ~ 8\n  for num in range(1, 9):\n    dp[i][num] = dp[i - 1][num - 1] + dp[i - 1][num + 1]\n  # 9는 다음 숫자가 없으니 따로 구한다.\n  dp[i][9] += dp[i - 1][8]\n\nprint(sum(dp[n]) % 1_000_000_000)\n```\n우왓.. 바로 통과했다. 너무 좋다... (`1_000_000_000` 이거 까먹고 안했던 거 빼고 ㅎ)\ndp 재밌다... 왕. dp로 다시 봐도 좋을 문제라 적어본다.\n이전 자릿수의 있는 숫자대로 답을 추가하면 된다.\n숫자가 0과 9일 때만 빼서 계산했다. (이전 숫자 / 다음 숫자가 없으니까)!\n\n"
        }
    ]
}
```

| Field | Description  |
| ------ | ------ | 
|status    | 상태 코드|
|message| 성공 메세지|
|data| 검색 리스트|
|data[i].id| i번째 문제 인덱스|
|data[i].title| i번째 문제 이름(제목)|
|data[i].step| i번째 문제 난이도|
|data[i].link| i번째 문제 링크|
|data[i].createdDate| i번째 문제 작성 날짜|
|data[i].content| i번째 문제 작성 내용|


### Fail
- 서버 에러
```json
{
    "status": 500,
    "message": "Internal Server Error",
    "data": null
}
```




