# Hono HTTP 벤치마크

main과 현재 버전의 HTTP 성능을 비교합니다.

## 사용법

### 풀 리퀘스트

풀 리퀘스트마다 자동으로 측정하고 결과를 댓글로 남깁니다.

### 로컬 개발

```bash
cd benchmarks/http-server
bun run benchmark.ts
```

## 사전 준비

- Bun v1.0+
- bombardier(macOS에서 `brew install bombardier`)
