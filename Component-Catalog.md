# 컴포넌트 카탈로그 · Storybook

## 1. Export 컴포넌트 목록 (`src/index.ts`)

| 구분 | Export 심볼 | 파일 |
|---|---|---|
| 기본 입력 · 액션 | `Button` (`ButtonProps`), `Field`, `Input`, `Textarea`, `Radio` (`RadioProps`), `SegmentedControl` (`SegmentedControlProps`) | `Button.tsx`, `Field.tsx`, `Radio.tsx`, `SegmentedControl.tsx` |
| 레이아웃 · 탐색 | `Card`, `Nav`, `Dialog`, `Table`, `Pagination`, `Timeline` (`TimelineStep`) | `Card.tsx`, `Nav.tsx`, `Dialog.tsx`, `Table.tsx`, `Pagination.tsx`, `Timeline.tsx` |
| 커머스 · 상품 | `ProductCard` (`ProductCardProps`), `ProductGrid` (`ProductGridProps`), `CategoryTiles` (`CategoryTileItem`, `CategoryTilesProps`), `QuickMenu` (`QuickMenuItem`), `WingBanner`, `Gallery` (`GalleryImage`) | `ProductCard.tsx`, `ProductGrid.tsx`, `CategoryTiles.tsx`, `QuickMenu.tsx`, `WingBanner.tsx`, `Gallery.tsx` |
| 상태 · 피드백 · 브랜드 | `Tag`, `Toast`, `EmptyState`, `SkeletonBlock`, `SkeletonCard`, `Logo`, `Figure`, `BlueprintCorners` | `Tag.tsx`, `Toast.tsx`, `EmptyState.tsx`, `Skeleton.tsx`, `Logo.tsx`, `Figure.tsx`, `Blueprint.tsx` |

---

## 2. Storybook 및 테스트 (`package.json`, `.storybook/main.ts`)

- **호스트**: `https://storybook.posselect.com` (`ui.posselect.com` 별칭 유지).
- **원본 목업 보존**: `site/` 디렉터리가 정적 빌드 시 `/mockup/` 경로로 함께 복사됩니다.
- **Storybook Composition**: `.storybook/main.ts` 의 `refs['posselect-shell']` 이 운영 환경에서 `https://storybook.posselect.com/shell` 을 가리킵니다. `gateway` 의 `posselect-shell-storybook-ref` 라우트가 이를 `posselect-shell-service` 의 `/storybook/**` 로 프록시해 동일 출처로 묶어 CORS 차단을 피합니다.
- **Storybook 패키지 버전 고정**: `storybook`, `@storybook/addon-a11y`, `@storybook/addon-docs`, `@storybook/addon-vitest`, `@storybook/react-vite` 는 정확한 동일 버전(`10.6.10`)으로 고정합니다.

```bash
npm run typecheck         # tsc --noEmit
npm test                  # vitest run --project unit
npm run storybook         # 로컬 Storybook (:6006)
npm run build-storybook   # 정적 빌드 -> storybook-static/
npm run test:stories      # vitest run --project storybook (Playwright 브라우저)
```
