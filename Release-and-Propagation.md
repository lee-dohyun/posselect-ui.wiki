# 배포 · 소비 저장소 전파

## 1. Storybook CD 와 서비스 반영의 비대칭성

`posselect-ui` 의 `main` 브랜치에 push 하면 GitHub Actions(`.github/workflows/ci.yml`)가 **Storybook 정적 사이트(`storybook.posselect.com`)만** 자동 배포합니다. 실제 서비스 화면에는 소비 저장소가 패키지를 갱신해 재빌드될 때까지 반영되지 않습니다(posselect #197).

---

## 2. 소비 저장소 전파 절차

`@posselect/ui` 의 토큰·컴포넌트·로고 등을 변경한 뒤에는 아래 소비 저장소들을 확인하고 재빌드·배포해야 화면 간 불일치(예: 헤더와 푸터 로고 불일치, `posselect-shell#78`)를 막을 수 있습니다.

1. **`posselect-shell`** (`shell.posselect.com` 공통 헤더/푸터 — `github:lee-dohyun/posselect-ui#main`)
2. **`store.front`** (`www.posselect.com`)
3. **`customer.front`** (`customer.posselect.com`)
4. **`product.front`** (`product.posselect.com`)
5. **`admin.front`** (`admin.posselect.com`)
6. **`partner.front`** (`partner.posselect.com` — 동일하게 `@posselect/ui` 의존)

### 전파 방법
- 각 소비 저장소의 `package-lock.json` 이 구 커밋을 고정하고 있는 경우 `npm update @posselect/ui` (또는 lockfile 갱신 커밋) 또는 새 빌드 워크플로 트리거로 최신 커밋을 반영합니다.
- 새 컴포넌트나 props 를 추가할 경우 `src/index.ts` 배럴 export 누락 여부와 소비 측 `tokens.css` 임포트 정합성을 함께 검증합니다.
