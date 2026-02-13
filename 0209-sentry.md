### Sentry 도입 목적

이전부터 Next.js 기반 웹 서비스 운영 과정에서 다음과 같은 문제를 지속적으로 겪고 있었다. (특히 배포 후 qa)
- 운영 환경에서만 발생하는 에러를 재현하기 어려움
- 사용자 환경별(브라우저, 네트워크 등) 이슈 추적 한계!!
- 배포 이후 발생하는 장애의 원인 분석 지연
- 성능 저하 구간에 대한 가시성 부족과 재현의 한계!

이를 해결하기 위해 다음 목적을 가지고 Sentry를 도입하였다.
- 프론트엔드/서버 에러 자동 수집
- 배포 단위별 에러 추적
- 실제 사용자 환경 기반 디버깅
- 성능 병목 지점 분석
- 장애 대응 시간 단축

### 현재까지 설정한 내용
1) 설치/빌드(소스맵 업로드)

해당 프로젝트에서는 dev / staging / prod 끼리의 에러를 구분하기 위해 다른 Project 에 세팅했다. 
환경 변수는 다음과 같이 구분하였다. 

빌드 시점에 주입되는 환경변수 구조로 통일

dev
```
NEXT_PUBLIC_ENV=development
NEXT_PUBLIC_RELEASE=projectName@dev-<git-sha>
NEXT_PUBLIC_SENTRY_DSN=<dev-dsn>
```

staging
```
NEXT_PUBLIC_ENV=staging
NEXT_PUBLIC_RELEASE=projectName@staging-<git-sha>
NEXT_PUBLIC_SENTRY_DSN=<staging-dsn>
```

prod
```
NEXT_PUBLIC_ENV=production
NEXT_PUBLIC_RELEASE=projectName@prod-<git-sha>
NEXT_PUBLIC_SENTRY_DSN=<prod-dsn>
```

이렇게 Sentry release 값은 Git 커밋 SHA 기반으로 통일했다. 
=> 이렇게 한 이유는 
- 배포 단위별 에러 묶음
- 특정 배포 버전 장애 추적
- 롤백 기준 명확화


현재(0212)까지는 dev에만 올려서 추적중이다. 

- wizard로 `next.config.ts`에 `withSentryConfig`가 추가되었고, 기본적으로 org/project가 하드코딩되어 있었다.
- 운영 상 dev/staging/prod 분기와 보안 관점에서, org/project/authToken은 하드코딩하지 않고 ci 환경변수로 주입하도록 설계했다. (authToken 은 반드시 하드코딩하지 않도록 주의해야 한다!)


#### CI 기반 소스맵 업로드 설정
해당 설정을 통해 소스맵 주입하여 에러 로그를 코드 소스맵 기반으로 확인할 수 있다!!
- `SENTRY_AUTH_TOKEN`은 CI Secrets로만 관리
- `SENTRY_ORG`, `SENTRY_PROJECT`도 CI에서 job별로 주입 가능하도록 전환

로컬 빌드에서 업로드 시도/토큰 누락 오류가 나지 않도록, CI일 때만 sourcemap 업로드가 동작하도록 옵션을 조정했다. (아래 참고.)

```typescript

const isCI = process.env.CI === 'true' || process.env.CI === '1'; //CI 환경인지 감지

export default withSentryConfig(nextConfig, {

  org: process.env.SENTRY_ORG,
  project: process.env.SENTRY_PROJECT,
  authToken: process.env.SENTRY_AUTH_TOKEN,

  // Only print logs for uploading source maps in CI
  silent: !process.env.CI,

  // 로컬 빌드에서는 소스맵 업로드 관련 기능 자체를 꺼버림
  sourcemaps: {
    disable: !isCI,
  },
...
```

참고) dryRun 옵션은 현재 사용중인 Sentry Next SDK 타입(SentryBuildOptions)에 존재하지 않아, sourcemaps.disable 등 정식 옵션을 사용하는 방향으로 변경했다.

2) 런타임 초기화 파일 구성

`cd apps/web` -> `pnpm dlx @sentry/wizard@latest -i nextjs`

<img width="100%" height="auto" alt="image" src="https://github.com/user-attachments/assets/a8675f55-0a2e-466d-9a7b-f90a65c45d3b" />
<img width="100%" height="auto" alt="image" src="https://github.com/user-attachments/assets/aec0a664-b75e-43c3-a39d-20ad70b64352" />
<img width="100%" height="auto" alt="image" src="https://github.com/user-attachments/assets/754cdc2b-b41f-4b84-a62e-f2c1498c7efc" />
<img width="100%" height="auto" alt="image" src="https://github.com/user-attachments/assets/9845e806-7a15-4662-8fda-885f273d7723" />
<img width="100%" height="auto" alt="image" src="https://github.com/user-attachments/assets/05aa58bf-7e16-44e9-86e5-ba4b3f4c9873" />



- wizard로 `sentry.client.config.ts`, `sentry.server.config.ts`, `sentry.edge.config.ts` , `instrumentation-client.ts`, `instrumentation.ts` 등이 생성되었다.

Next.js는 실행 환경이 분리되어 있어 역할을 구분한다. => 이것은 센트리 대시보드에서도 분리되어 확인할 수 있다. 

- client: 브라우저에서 발생하는 에러/브레드크럼/라우트 전환 성능 측정
- server: SSR / API route 처리 중 발생하는 에러 및 성능 측정
- edge: middleware/edge route 등이 있을 경우 해당 영역 에러/성능 측정 (여기서 next 16 버전은 노드 런타임에서 동작하는 proxy.ts를 사용하기 때문에 해당 부분이 어디서 사용될까 ... 했는데, cdn 요청 실패 에러 수집이 가능하다 (proxy.ts 는 server.config.ts 설정으로 수집))


#### 공용 옵션은 tooling 패키지로 분리

```typescript
// packages/tooling/sentry
export function getCommonSentryOptions() {
  return {
    ignoreErrors: [...],
    tracesSampleRate: 0.1,
    beforeSend(event) {
      ...
      return event;
    },
  };
}
```

앱에서는 공용 설정을 불러와 초기화만 수행

#### 발생한 문제
1) 클라이언트에서 `Sentry.init` 중복 실행

- instrumentation-client.ts에서도 Sentry.init()을 수행하고,
- sentry.client.config.ts에서도 Sentry.init()을 수행하여

클라이언트에서 Sentry가 2번 초기화되는 구조가 되었다.

2) Edge/Server 설정이 운영 관점에서 과도함

wizard 기본 설정이 tracesSampleRate: 1, sendDefaultPii: true, enableLogs: true로 되어 있었다.

서버/엣지 영역은 트래픽이 많고(특히 edge/middleware), PII(쿠키, 헤더, 바디와 같은 민감정보!)가 섞일 가능성이 높아서 기본값 그대로 운영 투입은 위험하다고 판단했다.

#### 어떻게 고쳤는가?
1) 이 문제는 wizard 로 만들기 전에 sentry.client.config.ts 에 Init +설정을 추가했던 것이 문제였던 것 같다. 
apps/web/instrumentation-client.ts 만 두고, sentry.client.config.ts는 삭제했다.

2) 런타임별 샘플링/PII/로그 정책 조정

client/server/edge의 특성을 고려해 tracesSampleRate를 환경별로 보수적으로 조정한다.
sendDefaultPii는 운영에서 기본적으로 끄도록 했다. (NEXT_PUBLIC_ENV 값으로 구분)

3) URL 마스킹 처리에서 dummy.base 사용 이유 정리

beforeBreadcrumb에서 URL query의 token 등을 제거하기 위해 new URL()을 사용했고, 상대경로 파싱을 위해 base URL로 https://dummy.base 같은 임시 값을 쓸 수 있음을 확인했다.

실제 breadcrumb에 dummy 도메인이 노출되지 않도록, 클라이언트에서는 가능하면 window.location.origin을 base로 사용하고, fallback 시 pathname 중심으로 반환하는 방식으로 개선했다.

### 향후 운영 계획

#### 에러 이벤트 필터링(beforeSend)

목적: 의미 없는 에러는 이슈로 만들지 않고 노이즈를 줄임

빈번한 브라우저/서드파티 노이즈 케이스를 모니터링하면서 ignore 리스트를 점진적으로 확장
4xx(사용자 입력/권한 등)는 이벤트 대신 breadcrumb 위주로 남기고, 서버 5xx/예상치 못한 예외만 이벤트로 강화하는 방향 검토

#### API 에러 로깅(전역 처리)

목표: 비즈니스 로직 수정 최소화

공용 fetcher(또는 TanStack Query 전역 onError) 한 군데에서 모든 요청은 breadcrumb로 기록
5xx / 네트워크 오류 / 예상치 못한 예외만 captureException으로 이벤트화

