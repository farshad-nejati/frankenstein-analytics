# Debug Log — User Analytics Dashboard

## 1. Analytics helpers used local timezone instead of UTC

**Issue:** `totalClicksOnDate`, `peakHour`, and `formatHour` in `frontend/src/lib/analytics.ts` used local-time APIs (`getFullYear`, `getHours`, `toLocaleTimeString`). Tests run under `TZ=America/New_York`, so figures differed from the UTC acceptance criteria (e.g. peak hour showed `18:00` instead of `22:00`).

**Fix:** Switched to UTC accessors (`getUTCFullYear`, `getUTCMonth`, `getUTCDate`, `getUTCHours`, `getUTCMinutes`) and format axis labels as `HH:MM` in UTC.

**AI prompts:** None — identified by running `npm test` and reading the failing assertions.

---

## 2. Backend returned unresolved Promise data

**Issue:** `/api/analytics` called `loadAnalytics()` without `await`, so `total_users` and `history` were read from a Promise object and came back `undefined` in the JSON response.

**Fix:** Added `await` before `loadAnalytics()` in `backend/src/server.ts`.

**AI prompts:** None — found by inspecting the handler and noticing the async function was not awaited.

---

## 3. CORS blocked the frontend origin

**Issue:** Backend CORS was locked to `http://localhost:3000`, but the Next.js dev server runs on port **3001** (see `frontend/package.json`). Browser requests from the dashboard were blocked.

**Fix:** Updated CORS `origin` to `http://localhost:3001`.

**AI prompts:** None — compared backend CORS config with the frontend dev port.

---

## 4. Auth header mismatch (401 Unauthorized)

**Issue:** The frontend sent `Authorization: Bearer …` (per a misleading comment in `api.ts`), while the backend's `requireAuth` middleware expects `X-Auth-Token`. Every analytics request returned 401.

**Fix:** Send the token in the `X-Auth-Token` header to match the backend contract.

**AI prompts:** None — cross-referenced `frontend/src/lib/api.ts` with `backend/src/server.ts` auth middleware.

---

## 5. API response shape mismatch

**Issue:** The backend returns `{ success, total_users, history: [{ time, usage_count }] }`, but the dashboard expects `{ status, data: { summary: { totalActive }, timeline: [{ timestamp, clicks }] } }`. Even with a 200 response, the UI could not render figures.

**Fix:** Mapped the backend payload to the dashboard shape inside `getAnalytics()` in `frontend/src/lib/api.ts`.

**AI prompts:** None — compared TypeScript interfaces and the backend handler response.
