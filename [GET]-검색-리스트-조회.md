
| Method | URL  | Description      |
| ------ | ------ | --------- |
| GET    | /api| 검색 리스트 조회 |

<br>

<img width="800" src="https://user-images.githubusercontent.com/69340410/128596739-9406eb95-4190-4aa4-ac56-954757ec76ac.png" />

### Example
```
[GET] /api?search=dp
```

## Response
### Success
```json
{
    "status": 200,
    "message": "검색 결과 조회 성공입니다.",
    "data": [
        {
            "id": 97,
            "title": "10844. 쉬운 계단 수",
            "step": 1,
            "link": "https://www.acmicpc.net/problem/10844",
            "createdDate": "2021-08-07",
            "content": "```\n# 길이가 N인 계단 수가 총 몇 개 있는지 구하는 문제\n\nn = int(input())\n# 현재 자릿 수까지의 경우의 수를 구해야 함.\n# dp[자릿수][현재 값] = 총 개수\n# 답 : sum(dp[n])\n\ndp = [[0 for _ in range(10)] for _ in range(n + 1)]\n\n# 첫 번째 자리수에는 0 제외하고 다 가능하다. 1로 초기화하자.\nfor i in range(1, 10):\n  dp[1][i] = 1\n\n# i는 자릿 수\nfor i in range(2, n + 1):\n  # 0 은 이전 숫자가 없으니 따로 구한다.\n  dp[i][0] += dp[i - 1][1]\n  # 1 ~ 8\n  for num in range(1, 9):\n    dp[i][num] = dp[i - 1][num - 1] + dp[i - 1][num + 1]\n  # 9는 다음 숫자가 없으니 따로 구한다.\n  dp[i][9] += dp[i - 1][8]\n\nprint(sum(dp[n]) % 1_000_000_000)\n```\n우왓.. 바로 통과했다. 너무 좋다... (`1_000_000_000` 이거 까먹고 안했던 거 빼고 ㅎ)\ndp 재밌다... 왕. dp로 다시 봐도 좋을 문제라 적어본다.\n이전 자릿수의 있는 숫자대로 답을 추가하면 된다.\n숫자가 0과 9일 때만 빼서 계산했다. (이전 숫자 / 다음 숫자가 없으니까)\n\n"
        },
        {
            "id": 96,
            "title": "2293. 동전 1",
            "step": 3,
            "link": "https://www.acmicpc.net/problem/2293",
            "createdDate": "2021-08-07",
            "content": "```py\nimport sys\ninput = sys.stdin.readline\n\nn, k = map(int, input().split())\ncoins = [int(input()) for _ in range(n)]\n\ndp = [0 for _ in range(k + 1)] # index: 가치, value: 경우의 수\ndp[0] = 1 # 동전을 1개만 쓸 때 사용한다.\n'''\n예시를 살펴보자.\n입력이 1, 2, 5일 때\ndp[2] = dp[0] 일 것이다.\n      = 1 !!\n'''\n\n# k원이 될 수 있는 경우의 수를 찾아라\nfor coin in coins:\n  # i는 현재 추가하려는 가치(가격)이 될 것이다.\n  for i in range(coin, k + 1): # coin을 포함한 이유 : 동전의 개수가 1개일 때를 생각해야 한다. (위의 예시)\n    dp[i] += dp[i - coin]  # 경우의 수를 추가한다. \n\nprint(dp[k])\n```\n\n이건 다른 풀이 참고해서 쓴 코드다.\ndp 정말 생각하기 어려운 듯하다. ... (그래서 주석 자세히 쓰면서 이해하려고 노력했다.)\ndp에 들어가는 값은 우리가 구하는 경우의 수다.\n경우의 수를 구하려는 가격을 `for`문을 통해 늘리면서  각각의 가격에 대한 경우의 수를 더한다.\n```\n dp[i] += dp[i - coin]  # 경우의 수를 추가한다. \n```\n이 코드는 뭐냐면 우리는 이미 `coin` (가격)을 추가할 수 있다는 것을 알고 있다.\n그러니까 가격이 `i-coin`인 경우의 수에 `coin`을 더하면 가격이 `i`가 되므로, `dp[i]`에도 `i-coin`인 경우의 수를 더하는 것이다. \n이 코드가 가장..? 중요한 것 같다. 이걸 이해해야지 `dp` 하는 이유도 바로 이해가 될 듯하다. "
        },
        {
            "id": 89,
            "title": "12865. 평범한 배낭",
            "step": 5,
            "link": "https://www.acmicpc.net/problem/12865",
            "createdDate": "2021-08-04",
            "content": "한 번 풀어본 문젠데 또 못 풀었다.\nDP는 알다가도 모를 애다,,;\n\n일단 알코리즘에서 배운 대로 재귀 함수를 이용했다. (다른 방식도 추가해야 함.)\n코드를 살펴보자\n```\nimport sys\ninput = sys.stdin.readline\n\nn, k = map(int, input().split())\narr = []\nfor _ in range(n):\n  arr.append(list(map(int, input().split()))) # 입력\n\n# 시간 초과를 막기 위한 dp 배열\ndp = [[0] * (k + 1) for _ in range(n)]\n\ndef pack(idx, w): # 재귀 함수\n  if idx == n:\n    return 0\n  if w >= k:\n    return 0\n  if dp[idx][w] == 0:\n    \n    v1 = 0\n    if w + arr[idx][0] <= k: # 현재 물건을 포함할 때 버틸 수 있으면 v1 갱신\n      v1 = arr[idx][1] + pack(idx + 1, w + arr[idx][0])\n    v2 = pack(idx + 1, w) # 현재 물건을 포함하지 않은 경우\n\n    max_value = max(v1, v2) # 더 큰 가치를 선택 \n    dp[idx][w] = max_value \n\n  return dp[idx][w]\nprint(pack(0, 0))\n```\n코드를 보면 바로 이해할 수 있지만,,\ndp 배열을 뭘 기준으로 선언하고 무슨 값을 대입해야할지를 다음번에 풀면 생각날 수 있을지 의문이다.\n\ndp 배열이 없어도 문제는 풀리지만 시간 초과가 발생해 제출하면 틀린다. \ndp는 메모이제이션으로, 시간 단축을 위한 배열이다.\n\n`dp[idx][w]`는 `pack(idx, w)`의 반환값이 된다. (딱 한 번! 최대 가치)\n\n가치를 `v1`, `v2`로 나누는 이유는 현재 물건을 포함하지 않고 다른 물건을 포함할 때 가치가 더 높아질 수도 있기 때문이다. \n\n예를 들어,\nk = 7이고 현재 포함된 무게가 4라고 하자.\n물건 1, 2, 3이 남았다고 해보자.\n```\n물건 1 : (2, 1)\n물건 2 : (2, 2)\n물건 3 : (1, 3)\n```\n\n여기서 최대 가치를 구하려면, 물건1을 제외하고 물건2와 물건 3이 담아져야 한다.\n그렇기 때문에 현재 물건을 포함하지 않은 경우도 생각해야 모든 상황을 고려할 수 있다."
        },
        {
            "id": 89,
            "title": "12865. 평범한 배낭",
            "step": 5,
            "link": "https://www.acmicpc.net/problem/12865",
            "createdDate": "2021-08-05",
            "content": "두 번째 풀이 방법이다.\n```\nimport sys\ninput = sys.stdin.readline\n\nn, k = map(int, input().split())\narr = []\nweights = [0] * (n + 1)\nvalues = [0] * (n + 1)\n\nfor i in range(1, n + 1):\n  weights[i], values[i] = map(int, input().split())\n\ndp = [[0] * (k + 1) for _ in range(n + 1)]\n\nfor i in range(1, n + 1):\n  for j in range(1, k + 1):\n    if j < weights[i]:\n      dp[i][j] = dp[i - 1][j]\n    else:\n      dp[i][j] = max(dp[i - 1][j - weights[i]] + values[i], dp[i - 1][j])\n\nprint(dp[n][k])\n```\n물건의 개수와 `k` 만큼 이중 반복을 돌린다. \n현재 물건 무게가 돌고 있는 무게(`j`)보다 크면 더이상 물건을 넣을 수 없으므로(무게가 `j`일 때의 기준) 이전 무게를 유지한다. \n크지 않다면 현재 물건을 넣을 때의 가치와 넣지 않을 때의 가치를 비교해서 최댓값(`dp[i][j]`)을 갱신한다. \n`dp[i]`의 값들은 계속 최댓값으로 갱신된다. "
        },
        {
            "id": 84,
            "title": "2156. 포도주 시식",
            "step": 3,
            "link": "https://www.acmicpc.net/problem/2156",
            "createdDate": "2021-08-02",
            "content": "```\nimport sys\ninput = sys.stdin.readline\n\nn = int(input())\narr = [0] * 10000\ndp = [0] * 10000\n\nfor i in range(n):\n  arr[i] = int(input())\n\n# dp[0], dp[1], dp[2] 먼저 구한다.\ndp[0] = arr[0]\ndp[1] = dp[0] + arr[1]\ndp[2] = max(dp[1], arr[0] + arr[2], arr[1] + arr[2]) \n\nfor i in range(3, n):\n  dp[i] = max( \\\n        dp[i - 3] + arr[i - 1] + arr[i], \n        dp[i - 1], \\\n        dp[i - 2] + arr[i] \\\n        )\n\nprint(dp[n - 1])\n```\n알코리즘 DP 연습 문제로 다시 풀어봤다.\n처음에 \n```\narr = []\ndp = [0 for _ in range(n + 1)]\n```\n이런 식으로 선언했다가 `IndexError`가 계속 나와서, n의 최댓값으로 배열 개수를 선언했다.\n```\narr = [0] * 10000\ndp = [0] * 10000\n```\n\n바로 풀긴했지만, 전형적인 DP 문제라서 다시 한 번 더 풀어보면 좋을 듯하다.\ndp를 구할 때 무슨 값들로 `max`를 구할지가 중요하다.\n```\n1. dp[i - 3](연속된 3개에서 벗어나는 dp 인덱스) + arr[i - 1](이전 포도주 양) + arr[i](현재 포도주 양) \n2. dp[i - 1](현재 포도주를 포함하지 않는 이전까지의 포도주 최댓값)\n3. dp[i - 2] + arr[i] (이전 포도주양을 제외하고, 현재 포도주양을 포함한 값)\n```\n\n1번을 비교하기 위해 dp[0] ~ dp[2] 값을 미리 구했다. \n\n그러고 dp[n - 1] (최댓값)을 출력하면 끝!"
        },
        {
            "id": 68,
            "title": "14238. 출근 기록",
            "step": 4,
            "link": "https://www.acmicpc.net/problem/14238",
            "createdDate": "2021-07-31",
            "content": "```python\n## 14238. 출근 기록\nimport sys\n\ns = input()\n\nobj = [s.count(word) for word in ('A', 'B', 'C')] # A, B, C 개수 카운트\n# dp[a 개수][b 개수][c 개수][전전날][전날]\ndp = [[[[[False for _ in range(3)] for _ in range(3)] for _ in range(len(s))] for _ in range(len(s))] for _ in range(len(s))]\n\nanswer = [''] * len(s)\n\ndef dfs(a, b, c, prev):\n  if [a, b, c] == obj:\n    print(''.join(answer))\n    sys.exit()\n\n  if dp[a][b][c][prev[0]][prev[1]]:\n    return False\n\n  dp[a][b][c][prev[0]][prev[1]] = True\n  \n  if a + 1 <= obj[0]:\n    answer[a + b + c] = 'A'\n    if dfs(a + 1, b, c, [prev[1], 0]):\n      return True\n\n  if b + 1 <= obj[1]:\n    answer[a + b + c] = 'B'\n    if prev[1] != 1:\n      if dfs(a, b + 1, c, [prev[1], 1]):\n        return True\n\n  if c + 1 <= obj[2]:\n    answer[a + b + c] = 'C'\n    if prev[0] != 2 and prev[1] != 2:\n      if dfs(a, b, c + 1, [prev[1], 2]):\n        return True\n\n  return False\n\ndfs(0, 0, 0, [0, 0])\nprint(-1)\n```\n\n5차원 배열을 선언하는 DP 문제이다.\nB는 출근한 다음날은 반드시 쉬어야 하고,\nC는 다음, 다음다음날을 반드시 쉬어야 한다.\n\n그렇기 때문에 전날, 전전날 누가 일했는지 알아야 B와 C가 해당 날에 출근할 수 있는지 알 수 있다.\n\n또한 A, B, C가 일할 수 있는 날이 정해져있으므로, 해당 배열에 각 사람이 출근한 날 수를 저장해놓아야 한다.\n\n-> dp[A가 일한 횟수][B가 일한 횟수][C가 일한 횟수][전날 일한 사람][전전날 일한 사람]\n\n내 코드에서는 A를 0, B를 1, C를 2로 두어 전날, 전전날 일한 사람을 확인했다.\n\n```python\n  if dp[a][b][c][prev[0]][prev[1]]:\n    return False\n  dp[a][b][c][prev[0]][prev[1]] = True\n```\n위의 코드를 통해 시간초과를 없앨 수 있다. dp를 이용하는 이유이기도 하다.\n이미 확인된 경우는 다시 확인하지 않는다.\n\n또한 \nS의 모든 순열 중에서 올바른 출근 기록인 것을 하나만 출력하는 문제이므로\ndfs 알고리즘을 이용해서 올바른 출근 기록인 경우 한번만 출력하게 한다.\n\n해당 조건\n```python\n  if [a, b, c] == obj:\n    print(''.join(answer))\n    sys.exit()\n```\n\n요건 복습 필수 문제인 듯하다.\n+ 파일합치기 문제도..\n\n"
        },
        {
            "id": 67,
            "title": "12996. Acka",
            "step": 5,
            "link": "https://www.acmicpc.net/problem/12996",
            "createdDate": "2021-07-31",
            "content": "```python\ns, a, b, c = map(int, input().split())\n\ndp = [[[[-1 for _ in range(51)] for _ in range(51)] for _ in range(51)] for _ in range(51)]\n\ndef solve(n, a, b, c):\n  if n == 0:\n      if a == 0 and b == 0 and c == 0:\n          return 1\n      else:\n          return 0\n\n  if a < 0 or b < 0 or c < 0:\n      return 0\n      \n  if dp[n][a][b][c] != -1:\n      return dp[n][a][b][c]\n\n  dp[n][a][b][c] = 0\n\n  for i in range(2):\n      for j in range(2):\n          for k in range(2):\n              if i + j + k == 0:\n                  continue\n              dp[n][a][b][c] += solve(n - 1, a - i, b - j, c - k)\n              \n  dp[n][a][b][c] %= 1000000007\n\n  return dp[n][a][b][c]\n\nprint(solve(s, a, b, c))\n```\n\nDP 문제 유형\ndp[s][x][y][z] : 곡 s개, a가 x곡, b가 y곡, c가 z곡 남았을 때의 경우의 수\n\n즉 x, y, z 는 각 사람들이 불러야 하는 남은 곡의 수\n\n한 곡을 부를 수 있는 경우의 수는\n(a, b, c, a b, a c, b c, a b)\n\n```python\n  for i in range(2):\n      for j in range(2):\n          for k in range(2):\n              if i + j + k == 0:\n                  continue\n              dp[n][a][b][c] += solve(n - 1, a - i, b - j, c - k)\n```\n이 코드는 다음 코드와 동일하다.\n```python\ndp[n][a][b][c] += solve(n - 1, a - 1, b, c) // a만 부르는 경우\ndp[n][a][b][c] += solve(n - 1, a, b - 1, c) // b만 부르는 경우\ndp[n][a][b][c] += solve(n - 1, a, b, c - 1) // c만 부르는 경우\ndp[n][a][b][c] += solve(n - 1, a - 1, b - 1, c) // a, b가 부르는 경우\ndp[n][a][b][c] += solve(n - 1, a - 1, b, c - 1) // a, c가 부르는 경우\ndp[n][a][b][c] += solve(n - 1, a, b - 1, c - 1) // b, c가 부르는 경우\ndp[n][a][b][c] += solve(n - 1, a - 1, b - 1, c - 1) // a, b, c가 부르는 경우\n```\n\n각각의 경우의 수를 모두 재귀호출한 후, 중복은 메모이제이션으로 없앤다.\n\n어렵다 이해하는 데 엄청 오래 걸렸다\n아직도 헷갈리는 듯하지만\n\n이게 71퍼의 정답률 문제라니 \n,,,"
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




