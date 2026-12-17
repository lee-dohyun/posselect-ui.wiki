# posselect-ui 위키

`posselect-ui`는 PosSelect 쇼핑몰의 **공통 디자인 시스템 패키지(`@posselect/ui`) 및 Storybook 문서 사이트**입니다(`storybook.posselect.com`, `ui.posselect.com`).

## 핵심 구조

- **git 의존성 배포 (`dist/` 미커밋)**: `store.front`, `customer.front`, `product.front`, `admin.front`, `partner.front`, `posselect-shell` 이 `github:lee-dohyun/posselect-ui` 로 `.ts`/`.tsx` 소스를 직접 참조하며 각 Next.js / Vite 빌드 시 트랜스파일합니다.
- **CSS 별도 임포트**: `src/index.ts` 는 컴포넌트를 re-export 할 뿐 CSS 를 포함하지 않으므로 소비 앱 루트에서 `@posselect/ui/src/styles/tokens.css` 를 임포트해야 합니다.
- **Storybook Composition**: `storybook.posselect.com` 에서 `posselect-shell` 의 Storybook 을 `/shell` 경로로 통합 표시합니다.

## 페이지

- [디자인 토큰 · Tailwind 미러](Design-Tokens-and-Tailwind) — `tokens.css` ↔ `tailwind.config.js` 미러 규율, `check-token-mirror.sh`, 이미지 CDN 정책
- [컴포넌트 카탈로그 · Storybook](Component-Catalog) — `src/index.ts` 전체 컴포넌트·타입 목록, Storybook 테스트 및 Composition
- [배포 · 소비 저장소 전파](Release-and-Propagation) — Storybook CD vs 소비 저장소 재빌드 비대칭성 및 전파 체크리스트

## 관련 링크

- 이미지 CDN 정책: [image-cdn-policy.md](https://github.com/lee-dohyun/posselect-ui/blob/main/docs/image-cdn-policy.md)
- Storybook 허브: [storybook.posselect.com](https://storybook.posselect.com)
