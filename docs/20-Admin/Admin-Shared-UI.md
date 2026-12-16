---
type: note
area: admin
status: active
created: 2026-11-08
updated: 2026-12-13
tags: [admin, ui]
related: ["[[Admin-MOC]]"]
---
# Admin Shared UI & Conventions

## Components `src/components/`
- `admin-shell.tsx` grouped sidebar (Overview/Content/Community/Engagement), role-filtered, red active rail; <lg drawer (Esc/backdrop close) + sticky breadcrumb topbar; logout in user row
- `ui/index.tsx` primitives: `Card` (title/description/icon/actions), `StatCard` (mono value, optional href), `Badge` (neutral/brand/success/warning/info), `Skeleton`, `EmptyState`, `ErrorState`, `Table` (headers + empty row), `ListSkeleton` (page/list loading; spinners only inside busy buttons). Rules: query/mutation errors → `ErrorState` (role=alert), empty lists → `EmptyState`, status pills → `Badge` (+ `BadgeTone` for status→tone maps); `Badge`/`ErrorState`/`EmptyState` take `className`
- `charts.tsx` Recharts wrappers: `AreaTrend`, `BarDistribution`, `DonutBreakdown` (per-slice `color`); `chartColor(i)`; each renders an `sr-only` table
- `channel-form.tsx` shared create/edit channel
- `image-uploader.tsx` file → base64 → `POST /cloudinary/upload` immediately (passes `oldUrl`); remove → delete immediately
- `multi-select-chips.tsx` genres by **name**, not id; trigger styled as `.input` + ChevronDown
- `dailymotion-preview.tsx` embed iframe
- `delete-account-policy-view.tsx`, `delete-account-request-form.tsx`
- `list/` barrel: `SearchInput`, `FilterSelect` (+ `BOOLEAN_FILTER_OPTIONS`, `booleanFilterValue`), `SortableHeader`, `PaginationBar`, `ListToolbar`

## Hooks
- `src/hooks/use-list-params.ts` — `useListParams({prefix, defaultSortBy, defaultSortOrder, defaultLimit=20, filters})` syncs page/limit/q/sort/filters to URL (`router.replace`), 300ms search debounce, `prefix` for multiple lists per page. `useClampPage` steps back when page empties.

## React Query
- Defaults (`src/providers/query-provider.tsx`): `staleTime 60s`, `retry 1`, no refetch on focus; Devtools always mounted.
- Keys: lists `[entity, "list", params]`; single `["manhua", id]`, `["channel", id]`; analytics `["admin-analytics"]`, `["admin-notifications", sub, …]`, `["admin-ad-analytics", …]`; `["progression-config"]`, `["colab-job-logs", id]`. Paginated use `placeholderData: keepPreviousData`.
- Polling: dashboard/notifications/ad-analytics 15s (background too); upload jobs + logs 5s while in flight.

## Style
OLED dark + red brand per [[ADR-008-admin-redesign-red-dark]]: `gray` overridden to zinc neutrals, `brand-500` text / `brand-600` fills, Fira Sans + Fira Code (`font-mono` for numbers). Base styles in `globals.css` (focus-visible ring, cursor-pointer, reduced motion). Component classes (`@layer components`, utilities override them): `.input` `.label` `.checkbox` `.btn` + `.btn-primary|secondary|danger` (+`.btn-sm`) `.card` `.table-head` `.table-body` (row dividers + hover) `.table-empty` (empty cell) `.alert-error|success`; use these, not long inline strings. Accents: brand red only; status colors emerald/amber/sky; no indigo/purple/orange. Page pattern: `mx-auto max-w-* px-4 py-8 sm:px-6 lg:px-8`, `h1 text-2xl font-semibold`. tsconfig strict (`exactOptionalPropertyTypes`, `noUncheckedIndexedAccess`).
