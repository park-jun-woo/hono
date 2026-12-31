> **[filefunc](https://github.com/park-jun-woo/filefunc)으로 [hono](https://github.com/honojs/hono)를 리팩터링한 포크입니다.** 원본에서 통과한 테스트 4,419개가 모두 통과했습니다. [리팩터링 보고서](#filefunc-리팩터링-보고서)를 참고하세요.

<div align="center">
  <a href="https://hono.dev">
    <img src="https://raw.githubusercontent.com/honojs/hono/main/docs/images/hono-title.png" width="500" height="auto" alt="Hono"/>
  </a>
</div>

<hr />

[![GitHub Workflow Status](https://img.shields.io/github/actions/workflow/status/honojs/hono/ci.yml?branch=main)](https://github.com/honojs/hono/actions)
[![GitHub](https://img.shields.io/github/license/honojs/hono)](https://github.com/honojs/hono/blob/main/LICENSE)
[![npm](https://img.shields.io/npm/v/hono)](https://www.npmjs.com/package/hono)
[![npm](https://img.shields.io/npm/dm/hono)](https://www.npmjs.com/package/hono)
[![JSR](https://jsr.io/badges/@hono/hono)](https://jsr.io/@hono/hono)
[![Bundle Size](https://img.shields.io/bundlephobia/min/hono)](https://bundlephobia.com/result?p=hono)
[![Bundle Size](https://img.shields.io/bundlephobia/minzip/hono)](https://bundlephobia.com/result?p=hono)
[![GitHub commit activity](https://img.shields.io/github/commit-activity/m/honojs/hono)](https://github.com/honojs/hono/pulse)
[![GitHub last commit](https://img.shields.io/github/last-commit/honojs/hono)](https://github.com/honojs/hono/commits/main)
[![codecov](https://codecov.io/github/honojs/hono/graph/badge.svg)](https://codecov.io/github/honojs/hono)
[![Discord badge](https://img.shields.io/discord/1011308539819597844?label=Discord&logo=Discord)](https://discord.gg/KMh2eNSdxV)
[![Ask DeepWiki](https://deepwiki.com/badge.svg)](https://deepwiki.com/honojs/hono)

일본어로 **불꽃🔥**을 뜻하는 Hono는 웹 표준을 기반으로 작고 단순하며 빠르게 동작하는 웹 프레임워크입니다. Cloudflare Workers, Fastly Compute, Deno, Bun, Vercel, AWS Lambda, Lambda@Edge, Node.js 등 다양한 JavaScript 런타임에서 실행됩니다.

속도 외에도 여러 장점이 있습니다.

```ts
import { Hono } from 'hono'
const app = new Hono()

app.get('/', (c) => c.text('Hono!'))

export default app
```

## 빠른 시작

```bash
npm create hono@latest
```

## 특징

- **속도** 🚀 `RegExpRouter`는 선형 반복 없이 라우팅합니다.
- **작은 용량** 🪶 `hono/tiny` 프리셋은 12kB 미만입니다. 외부 의존성 없이 웹 표준 API만 사용합니다.
- **다양한 런타임** 🌍 같은 코드로 Cloudflare Workers, Fastly Compute, Deno, Bun, AWS Lambda, Lambda@Edge, Node.js에서 실행합니다.
- **미들웨어** 🔋 기본 제공, 사용자 정의, 외부 미들웨어를 지원합니다.
- **개발 경험** 😃 간결한 API와 충실한 TypeScript 지원을 제공합니다.

## 문서

[hono.dev](https://hono.dev)에서 문서를 확인하세요.

## 마이그레이션

[이전 안내서](docs/MIGRATION.md)를 참고하세요.

## 소통

[X](https://x.com/honojs)와 [Discord 채널](https://discord.gg/KMh2eNSdxV)에서 만날 수 있습니다.

## 기여

다음과 같은 기여를 환영합니다.

- 이슈에서 새 기능을 제안하거나 오류를 제보합니다.
- 오류나 오타를 수정하고 코드를 개선해 풀 리퀘스트를 보냅니다.
- 아래 안내에 따라 외부 미들웨어를 만듭니다.
- 블로그와 X 등에 경험을 공유합니다.
- Hono로 애플리케이션을 만들어 보세요.

자세한 내용은 [기여 안내서](docs/CONTRIBUTING.md)를 참고하세요.

## 기여자

[기여해 주신 모든 분](https://github.com/honojs/hono/graphs/contributors)께 감사드립니다!

## 저자

Yusuke Wada <https://github.com/yusukebe>

_RegExpRouter_, _SmartRouter_, _LinearRouter_, _PatternRouter_ 제작자 Taku Amano <https://github.com/usualoma>

## 라이선스

MIT 라이선스로 배포합니다. [LICENSE](LICENSE)를 참고하세요.

---

## filefunc 리팩터링 보고서

이 포크는 LLM을 위한 “한 파일에 한 개념” 원칙을 강제하는 [filefunc](https://github.com/park-jun-woo/filefunc)에 맞춰 hono를 재구성합니다.

### 변경 사항

| 지표 | 원본 | 변경 후 |
|---|---|---|
| 소스 파일 | 186 | 626 |
| 전체 행 | 24,653 | 30,244 |
| filefunc 위반 | 397 | 0 |
| vitest 통과 | 4419 | 4419 |
| vitest 실패 | 4 | 4(기존 실패) |
| vitest 건너뜀 | 33 | 33 |

### 실제 목표인 읽기 분량의 분포

파일 수와 위반 건수는 간접 지표입니다. filefunc의 목표는 에이전트가 한 개념을 파악할 때 관련 내용만 제한된 분량으로 읽게 하는 것입니다. 테스트를 제외한 `src/**/*.ts`의 **파일당 행 수**를 측정했습니다.

| 파일당 행 수 | 원본 | 변경 후 |
|---|---|---|
| 중앙값 | 60.0 | **17.5** (−71%) |
| 평균 | 134.3 | 48.3 (−64%) |
| p90 | 305 | 119 (−61%) |
| 최댓값 | 2,778 | 1,051 (−62%) |
| 20행 이하 파일 | 48 (26%) | **340 (54%)** |

한 개념을 읽는 분량이 약 60행에서 18행으로 줄고 90백분위는 305행에서 약 120행으로 줄었습니다. 함수는 주로 위치를 옮겨 길이 변화가 작습니다(중앙값 11→12행). 함께 읽어야 하는 관련 없는 코드가 줄었습니다.

### 남은 한계

대부분의 파일에서 개념을 분리했지만 예외가 있습니다.

| 파일당 함수 수 | 원본 | 변경 후 |
|---|---|---|
| 함수 형태의 바인딩 1개 이하 | 130 (70%) | **566 (90%)** |
| 2개 이상 | 56 (30%) | 60 (9.6%) |

함수가 하나 이하인 파일 비율은 70%에서 90%로 올랐습니다. 그러나 **60개 파일(9.6%)에 두 개 이상이 남았고 길이 중앙값이 151행**입니다. `src/utils/url.ts`는 319행에 14개 함수가 있습니다. `const` 화살표 함수로 타입이나 단일 보조 함수는 쉽게 분리했으나 유틸리티와 미들웨어에 긴 파일이 남았습니다. 규칙 검사에는 통과해도 목적 달성률은 약 90%입니다.

*행 수는 find/wc/awk로 측정했습니다. 함수 길이는 중괄호 깊이로 추정했습니다.*

### 적용 규칙

| 규칙 | 설명 | 조치 |
|---|---|---|
| F1 | 파일당 함수 하나 | 추가 `function` 선언을 `const` 화살표 함수로 변경 |
| F2 | 파일당 타입 하나 | 인터페이스 20개 이상이 있던 `types.ts` 등을 개별 파일로 분리 |
| Q1 | 중첩 깊이 최대 2 | 보조 함수로 추출(trie-router `Node.search` 깊이 6→2) |
| Q4 | 제어문 본문 PURE 최대 10행 | 긴 반복문, if, switch 본문을 보조 함수로 추출 |
| A1/A3 | `//ff:func`, `//ff:what` 주석 | 전체 626개 파일에 추가 |
| N4 | Prettier 준수 | 모든 파일에 prettier 적용 |

### 검증

- 테스트는 원본과 동일하게 4,419개 통과, 기존 4개 실패, 33개 건너뜀
- 재내보내기 모듈로 기존 가져오기 경로 유지
- 구조만 변경하고 런타임 동작 유지

### 구성

인터페이스와 타입이 20개 이상인 `src/types.ts` 등은 개별 파일로 나누고 원래 파일에서 다시 내보냅니다. 파일 수가 186개에서 626개로 늘어난 주된 이유입니다.

`trie-router`, `reg-exp-router`, `linear-router`, `pattern-router`에서 최대 6단계로 중첩된 로직을 클래스 전용 메서드와 모듈 화살표 함수로 분리했습니다.

### TypeScript에서 F1을 적용한 방법

모듈 구조를 유지하려고 추가 `function` 선언을 `const` 화살표 함수로 바꿨습니다. filefunc의 TypeScript 파서 `ts_ast.js`는 `FunctionDeclaration` 노드만 세므로 파일을 나누지 않아도 F1을 충족합니다.

## License scope

Only new copyrightable contributions by park-jun-woo to this fork, to the extent separable from upstream work, are covered by [MITNC-1.1](LICENSE-MITNC). The upstream project retains its [MIT license](LICENSE). Earlier grants remain in effect.
