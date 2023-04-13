# 문제

![화면 기록 2023-04-14 오전 1 43 08](https://user-images.githubusercontent.com/85747667/231831121-550b4e54-ea3b-40f1-a580-7e2fd4978c5f.gif)

버그 발생 조건: 
주소창에 `/signin` 또는 `/signup` path로 라우터 변경을 시도하면 authLoader로 인해 `/todo`로 돌아온다.
이 상태에서 로그아웃 버튼을 통해 `navigate("/")`를 시도하면 라우터가 이동하지 않고 무한 로딩 상태가 된다.
- `[Violation] click handler took n ms` 이라는 경고 문구가 나타난다.

# 원인
```
const getAccessToken = localStorage.getItem(LOCAL_STORAGE_KEY);

const authLoader = () => {
  return getAccessToken ? redirect(ROUTER_PATH.TODO) : null;
};

```


accessToken을 검증하는 로직(getAccessToken)이 authLoader 외부에 있어서 생긴 문제
- 정확한 원인은 모르겠다. 해당하는 사례가 없는 듯 하다.

# 해결

```
const authLoader = () => {
  const getAccessToken = localStorage.getItem(LOCAL_STORAGE_KEY);
  return getAccessToken ? redirect(ROUTER_PATH.TODO) : null;
};
```
getAccessToken 함수를 authLoader 내부로 이동시켰다.

![화면 기록 2023-04-14 오전 2 06 13](https://user-images.githubusercontent.com/85747667/231835021-ffe1604b-4d8d-4eaf-ad04-b634eec2420f.gif)
