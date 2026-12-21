# 라우터 벤치마크

자주 사용하는 HTTP 라우터의 성능을 비교합니다.

측정 대상

- [find-my-way](https://github.com/delvedor/find-my-way)
- [express](https://www.npmjs.com/package/express)
- [koa-router](https://github.com/alexmingoia/koa-router)
- [koa-tree-router](https://github.com/steambap/koa-tree-router)
- [trek-router](https://www.npmjs.com/package/trek-router)
- [@medley/router](https://www.npmjs.com/package/@medley/router)
- [Hono RegExpRouter](https://github.com/honojs/hono)
- [Hono TrieRouter](https://github.com/honojs/hono)

설치

```
bun install --frozen-lockfile
```

Node.js에서 실행

```
bun run bench:node
```

Bun에서 실행

```
bun run bench:bun
```

[delvedor/router-benchmark](https://github.com/delvedor/router-benchmark)를 많이 참고했습니다.

## 라이선스

MIT
