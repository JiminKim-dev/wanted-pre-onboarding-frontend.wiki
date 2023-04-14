# 문제

![화면 기록 2023-04-12 오후 11 53 02](https://user-images.githubusercontent.com/85747667/231836100-f61b3c8d-b410-4ea1-aac6-aeceac52c2a4.gif)

"/"가 아닌 상태에서 새로고침을 했을 때 라우터를 찾지 못하고 404 에러가 뜨는 현상

# 원인

Github Pages가 SPA를 지원하지 않기 때문에 URL을 인식하지 못한다.
- BrowserRouter의 경우 HTML5 pushState history API를 사용하기 때문에 이런 현상이 일어난다.

# 해결
> HashRouter를 사용하는 방법도 있지만 createBrowserRouter를 사용했기 때문에 BrowserRouter를 유지하는 방법으로 시도했다.

- https://github.com/rafgraph/spa-github-pages 를 참고하여 404.html과 index.html의 script 추가해서 리다이렉션을 유도한다.

> When the GitHub Pages server gets a request for a path defined with frontend routes, e.g. example.tld/foo, it returns a custom 404.html page. The [custom 404.html page contains a script](https://github.com/rafgraph/spa-github-pages/blob/gh-pages/404.html) that takes the current url and converts the path and query string into just a query string, and then redirects the browser to the new url with only a query string and hash fragment. For example, example.tld/one/two?a=b&c=d#qwe, becomes example.tld/?/one/two&a=b~and~c=d#qwe.

> The GitHub Pages server receives the new request, e.g. example.tld/?/..., ignores the query string and returns the index.html file, which has a [script that checks for a redirect in the query string](https://github.com/rafgraph/spa-github-pages/blob/gh-pages/index.html#L21-L42) before the single page app is loaded. If a redirect is present it is converted back into the correct url and added to the browser's history with window.history.replaceState(...), but the browser won't attempt to load the new url. When the [single page app is loaded](https://github.com/rafgraph/spa-github-pages/blob/gh-pages/index.html#L49) further down in the index.html file, the correct url will be waiting in the browser's history for the single page app to route accordingly. (Note that these redirects are only needed with fresh page loads, and not when navigating within the single page app once it's loaded).

## 하위 에러
라우터 이동시 `/?/wanted-pre-onboarding-frontend/[route]`로 이동하는 현상

-> https://github.com/rafgraph/spa-github-pages/issues/57 를 참고하여 404.html에 pathSegmentsToKeep의 값을 1로 변경해서 해결했다.

## 참고
- [React BrowserRouter와 HashRouter의 차이점 정리](https://worker-k.tistory.com/entry/React-BrowserRouter%EC%99%80-HashRouter%EC%9D%98-%EC%B0%A8%EC%9D%B4%EC%A0%90-%EC%A0%95%EB%A6%AC)
- [[React] GitHub Pages에 React App(SPA) 호스팅 하기](https://iamsjy17.github.io/react/2018/11/04/githubpage-SPA.html)
- [gh-pages에서 CRA로 빌드한 React App(SPA) 호스팅 하기: BrowserRouter 404 에러](https://velog.io/@summereuna/gh-pages%EC%97%90%EC%84%9C-CRA%EB%A1%9C-%EB%B9%8C%EB%93%9C%ED%95%9C-React-AppSPA-%ED%98%B8%EC%8A%A4%ED%8C%85-%ED%95%98%EA%B8%B0)
