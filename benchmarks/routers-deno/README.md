# 라우터 벤치마크

자주 사용하는 HTTP 라우터의 성능을 비교합니다.

측정 대상

- [find-my-way](https://github.com/delvedor/find-my-way)
- [koa-router](https://github.com/alexmingoia/koa-router)
- [koa-tree-router](https://github.com/steambap/koa-tree-router)
- [trek-router](https://www.npmjs.com/package/trek-router)
- [@medley/router](https://www.npmjs.com/package/@medley/router)
- [Hono RegExpRouter](https://github.com/honojs/hono)
- [Hono TrieRouter](https://github.com/honojs/hono)

Deno에서 실행

```
deno run --allow-read --allow-run src/bench.mts
```

[delvedor/router-benchmark](https://github.com/delvedor/router-benchmark)를 많이 참고했습니다.

## 라이선스

MIT
