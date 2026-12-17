# 디자인 토큰 · Tailwind 미러

## 1. 토큰 미러 규율 (`tokens.css` ↔ `tailwind.config.js`)

`@posselect/ui` 의 색상·타이포·간격 토큰은 `src/styles/tokens.css` 와 `tailwind.config.js` 두 파일이 **정확한 미러**여야 합니다.

- **소스 오브 트루스**: 디자인 변경은 `claude.ai/design` 프로젝트(`Industry`, `Posselect design system mockups`)에서 확정한 뒤 두 파일에 동시 반영합니다.
- **자동 검증 (`.claude/hooks/check-token-mirror.sh`)**:
  1. `tokens.css` 와 `tailwind.config.js` 의 16진수 색상 코드(`#xxxxxx`) 차집합 검사 — 한쪽만 수정된 누락을 즉시 탐지합니다.
  2. `src/` 내 `var(--...)` 참조가 `tokens.css` 에 실제 정의되어 있는지 검사합니다(미정의 CSS 변수는 에러 없이 무시되어 배경이 투명해지는 장애를 유발함).

---

## 2. 이미지 CDN 정책 (`docs/image-cdn-policy.md`)

- **Base64 임베드 금지**: Storybook 사이드바 로고(`.storybook/manager.ts`) 등 브랜드 자산은 페이지에 내장하지 않고 `https://image.posselect.com/cdn/...` 로 참조합니다.
- **MinIO 버킷 분리**:
  - `design-assets`: 디자인 툴 원본 미러(스테이징 전용, 서비스 직접 참조 금지)
  - `cdn`: 검토·확정된 프로덕션 전용 버킷 (`logos/`, `favicons/` 구조)
- **예외**: 스토리 픽스처(`src/stories/fixtures.tsx`)의 더미 상품 플레이스홀더만 CDN 가용성 독립성을 위해 인라인 SVG 데이터 URI를 사용합니다.
- 상세 문서: [image-cdn-policy.md](https://github.com/lee-dohyun/posselect-ui/blob/main/docs/image-cdn-policy.md)
