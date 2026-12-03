# EduHub – Lab Angular 28 ngày

Oct 24, 2026 · @Khoa

## Tổng quan

Sau 28 ngày (26/10 – 22/11/2026) bạn có một repo EduHub chạy hoàn toàn trên MSW, gồm shell + 3 micro frontend, catalog SSR, gradebook realtime qua SignalR mock, và bộ test đủ tầng. Mỗi ngày có 4 mục: **Mục tiêu**, **Chú ý**, **Lệnh**, **Xong khi**. Ngày thường khoảng 1–1,5 giờ, thứ Bảy và Chủ nhật 3–4 giờ.

### Phiên bản và công cụ

| Hạng mục | Chọn | Ghi chú |
| --- | --- | --- |
| Angular | v22 (bản mới nhất hiện tại) | App mới từ v21 mặc định zoneless và `ng test` chạy Vitest |
| Workspace | Angular CLI multi-project | Không dùng Nx để schematic của Native Federation chạy thẳng, ít ma sát |
| Node | 22 LTS trở lên | Có `WebSocket` toàn cục, cần cho test SignalR mock |
| Mock API | MSW v2 + `@mswjs/data` | Một bộ handler cho dev, test, SSR, E2E |
| Realtime | `@microsoft/signalr` + MSW `ws.link` | Bọc sau interface `RealtimeClient` |
| State | `@ngrx/signals` (SignalStore) |  |
| Test | Vitest, Testing Library, `TestScheduler`, Playwright, axe |  |
| MFE | `@angular-architects/native-federation` | Cài đúng major với Angular |

### Cấu trúc repo

```text
eduhub/
  projects/
    shell/            host: layout, auth, tenant, routing
    mfe-catalog/      catalog công khai, SSR
    mfe-learning/     khu học sinh
    mfe-admin/        khu giáo viên / admin
    libs/
      ui/ data-access/ auth/ tenant/ util/
      mocks/          handler MSW, db, scenarios, signalr
      testing/        renderWithProviders, helper
  e2e/                Playwright
```

### Kiến trúc tổng

Phần tổng quan có 2 hình, mỗi hình trả lời một câu hỏi. Hình **runtime** cho biết khi app chạy thì ai gọi ai: shell nạp 2 remote qua manifest, catalog là app SSR riêng, mọi HTTP và WebSocket đi vào MSW. Mũi tên vẽ ở mức khối chức năng; chi tiết từng file nằm trong hình của từng ngày.

[![Kiến trúc runtime EduHub](images/eduhub-00-overall.svg)](images/eduhub-00-overall.svg)

Cùng kiến trúc runtime, bản vẽ bằng draw.io (mở file `.drawio.svg` trong draw.io để chỉnh sửa):

[![Kiến trúc tổng EduHub (draw.io)](images/eduhub-00-overall.drawio.svg)](images/eduhub-00-overall.drawio.svg)

### Test & CI

Hình thứ hai nối mỗi công cụ test với phần nó kiểm tra. Đây là kim tự tháp test của dự án dưới dạng sơ đồ, dùng để ôn trước phỏng vấn.

[![Test & CI EduHub](images/eduhub-00-test-ci.svg)](images/eduhub-00-test-ci.svg)

Hình của từng ngày dùng chung một bố cục chi tiết. Khối viền cam là khối thêm trong ngày, nhãn "CẬP NHẬT" và chữ cam là phần mới của khối cũ, còn khối và mũi tên mờ là những thứ đã có từ trước và không đổi trong ngày. Bấm vào hình để xem rõ chữ.

### Quy ước mỗi ngày

- Mở đầu: đọc mục **Mục tiêu** và **Chú ý**, 5 phút.
- Kết thúc: `npm run verify` xanh (lint + test + build), commit theo Conventional Commits.
- Cuối tuần: tag `week-N`, viết 5 dòng retro vào `docs/journal.md`: đã học gì, vấp ở đâu, test nào flaky và vì sao.
- Mọi quyết định có lựa chọn thay thế ghi vào `docs/decisions.md` (ADR ngắn: bối cảnh, lựa chọn, vì sao).

### Ngày 0 – Chuẩn bị (Chủ nhật 25/10, 30 phút)

[![Kiến trúc Ngày 0](images/eduhub-day00.svg)](images/eduhub-day00.svg)

**Mục tiêu:** máy sẵn sàng, workspace rỗng, có script `verify`.

**Lệnh:**

```bash
node -v                      # >= 22
npm i -g @angular/cli@22
ng new eduhub --directory ./ --create-application=false --package-manager=npm
cd eduhub
ng add angular-eslint
npm i -D prettier
mkdir -p docs e2e && touch docs/journal.md docs/decisions.md
```

Thêm vào `package.json`:

```json
"scripts": {
  "verify": "ng lint && ng test --no-watch && ng build"
}
```

**Xong khi:** `git log` có commit đầu tiên, repo đã push lên GitHub.

## Tuần 1 – Standalone, Signals, DI + khung MSW và test (26/10 – 1/11)

Cuối tuần: shell chạy hoàn toàn trên MSW, đổi tenant thì theme và dữ liệu đổi theo, CI chạy `lint + test + build`.

### Ngày 1 – Dựng workspace và shell (Thứ Hai 26/10)

[![Kiến trúc Ngày 1](images/eduhub-day01.svg)](images/eduhub-day01.svg)

**Mục tiêu:** có app `shell` và 7 lib rỗng, import được lib bằng alias.

**Chú ý:**

- `ng g library` mặc định map alias sang `dist/`. Sửa `tsconfig.json` cho alias trỏ thẳng `projects/libs/<lib>/src/public-api.ts` để không phải build lib mỗi lần sửa.
- App mới từ v21 đã zoneless. Kiểm tra `angular.json` không còn `zone.js` trong `polyfills`.
- Đặt prefix khác nhau cho từng lib (`ui`, `auth`…) để lint bắt được selector sai.

**Lệnh:**

```bash
ng g application shell --routing --style=scss --ssr=false
for l in ui data-access auth tenant util mocks testing; do
  ng g library $l --project-root=projects/libs/$l --prefix=$l
done
ng serve shell
```

**Snippet:**

`tsconfig.json` – alias trỏ thẳng vào source (xóa các alias `dist/` do `ng g library` sinh ra):

```json
{
  "compilerOptions": {
    "paths": {
      "@eduhub/ui": ["./projects/libs/ui/src/public-api.ts"],
      "@eduhub/data-access": ["./projects/libs/data-access/src/public-api.ts"],
      "@eduhub/auth": ["./projects/libs/auth/src/public-api.ts"],
      "@eduhub/tenant": ["./projects/libs/tenant/src/public-api.ts"],
      "@eduhub/util": ["./projects/libs/util/src/public-api.ts"],
      "@eduhub/mocks": ["./projects/libs/mocks/src/public-api.ts"],
      "@eduhub/testing": ["./projects/libs/testing/src/public-api.ts"]
    }
  }
}
```

`angular.json` – kiểm tra target build của `shell` không còn `zone.js`:

```json
"polyfills": []
```

`projects/libs/ui/src/lib/ui-button/ui-button.ts` – component mẫu (tạo bằng `ng g component ui-button --project=ui`, selector có prefix `ui`):

```ts
import { ChangeDetectionStrategy, Component, input } from '@angular/core';

@Component({
  selector: 'ui-button',
  template: `<button type="button"><ng-content /> {{ label() }}</button>`,
  changeDetection: ChangeDetectionStrategy.OnPush,
})
export class UiButton {
  label = input('');
}
```

`projects/libs/ui/src/public-api.ts`:

```ts
export * from './lib/ui-button/ui-button';
```

`projects/shell/src/app/app.ts` – import thử từ alias:

```ts
import { Component } from '@angular/core';
import { RouterOutlet } from '@angular/router';
import { UiButton } from '@eduhub/ui';

@Component({
  selector: 'app-root',
  imports: [RouterOutlet, UiButton],
  template: `<ui-button label="Xin chào EduHub" /><router-outlet />`,
})
export class App {}
```

`eslint.config.js` (nếu dùng angular-eslint) – bắt selector sai prefix, ví dụ cho lib `ui`:

```js
{
  files: ['projects/libs/ui/**/*.ts'],
  rules: {
    '@angular-eslint/component-selector': ['error', { type: 'element', prefix: 'ui', style: 'kebab-case' }],
    '@angular-eslint/directive-selector': ['error', { type: 'attribute', prefix: 'ui', style: 'camelCase' }],
  },
}
```

Kiểm tra:

```bash
ng build shell
```

**Xong khi:** `shell` import được một component từ `@eduhub/ui` và `ng build shell` xanh.

### Ngày 2 – MSW: DB giả và handler đầu tiên (Thứ Ba 27/10)

[![Kiến trúc Ngày 2](images/eduhub-day02.svg)](images/eduhub-day02.svg)

**Mục tiêu:** shell gọi `/api/courses` và nhận dữ liệu từ MSW, có 2 tenant `alpha` và `beta`.

**Chú ý:**

- Khởi động worker **trước** `bootstrapApplication` và chỉ khi `isDevMode()`, nếu không request đầu tiên sẽ lọt ra mạng thật.
- Handler đọc `X-Tenant-Id`. Thiếu header thì trả 400 để sau này bắt lỗi interceptor.
- Tách `db/` (dữ liệu) khỏi `handlers/` (HTTP). Seed bằng hàm `seed(db)` để test reset được.
- Đặt `onUnhandledRequest: 'error'` để request chưa mock là lỗi ngay, không âm thầm đi ra ngoài.

**Lệnh:**

```bash
npm i -D msw @mswjs/data @faker-js/faker
npx msw init projects/shell/public --save
# tạo: libs/mocks/src/{db/,handlers/,scenarios/,browser.ts,server.ts}
ng serve shell   # DevTools > Console thấy "[MSW] Mocking enabled"
```

**Snippet:**

`libs/mocks/src/db/index.ts` – DB giả và seed:

```ts
import { factory, primaryKey } from '@mswjs/data';
import { faker } from '@faker-js/faker';

export const db = factory({
  course: {
    id: primaryKey(faker.string.uuid),
    tenantId: String,
    title: String,
  },
});

export function seed(d: typeof db = db) {
  for (const tenantId of ['alpha', 'beta']) {
    for (let i = 0; i < 5; i++) {
      d.course.create({ tenantId, title: `${tenantId} – ${faker.lorem.words(3)}` });
    }
  }
}

export function reset(d: typeof db = db) {
  d.course.deleteMany({ where: {} });
  seed(d);
}
```

`libs/mocks/src/handlers/courses.ts` – handler đọc `X-Tenant-Id`:

```ts
import { http, HttpResponse } from 'msw';
import { db } from '../db';

export const courseHandlers = [
  http.get('/api/courses', ({ request }) => {
    const tenantId = request.headers.get('X-Tenant-Id');
    if (!tenantId) {
      return HttpResponse.json({ message: 'Missing X-Tenant-Id' }, { status: 400 });
    }
    return HttpResponse.json(db.course.findMany({ where: { tenantId: { equals: tenantId } } }));
  }),
];
```

`libs/mocks/src/handlers/index.ts`:

```ts
import { courseHandlers } from './courses';

export const handlers = [...courseHandlers];
```

`libs/mocks/src/browser.ts` và `server.ts`:

```ts
// browser.ts
import { setupWorker } from 'msw/browser';
import { handlers } from './handlers';
export const worker = setupWorker(...handlers);

// server.ts (dùng cho test)
import { setupServer } from 'msw/node';
import { handlers } from './handlers';
export const server = setupServer(...handlers);
```

`libs/mocks/src/public-api.ts`:

```ts
export * from './db';
export * from './handlers';
export { worker } from './browser';
export { server } from './server';
```

`projects/shell/src/main.ts` – khởi động worker trước khi bootstrap:

```ts
import { isDevMode } from '@angular/core';
import { bootstrapApplication } from '@angular/platform-browser';
import { appConfig } from './app/app.config';
import { App } from './app/app';

async function enableMocking(): Promise<void> {
  if (!isDevMode()) return;
  const { worker, seed } = await import('@eduhub/mocks');
  seed();
  await worker.start({ onUnhandledFrame: 'error' });
}

enableMocking()
  .then(() => bootstrapApplication(App, appConfig))
  .catch((err) => console.error(err));
```

`projects/shell/src/app/app.config.ts` – bật `HttpClient`:

```ts
import { provideHttpClient } from '@angular/common/http';

export const appConfig: ApplicationConfig = {
  providers: [provideHttpClient() /* ...providers khác */],
};
```

Gọi thử trong `app.ts` (tạm thời, trước khi có interceptor):

```ts
private http = inject(HttpClient);
courses = toSignal(
  this.http.get<{ id: string; title: string }[]>('/api/courses', {
    headers: { 'X-Tenant-Id': 'alpha' },
  }),
);
```

Template: `@for (c of courses(); track c.id) { <li>{{ c.title }}</li> }`

**Xong khi:** tab Network thấy request `/api/courses` được MSW trả về, đổi header tenant thì dữ liệu khác.

### Ngày 3 – Khung test: Vitest + MSW + Testing Library (Thứ Tư 28/10)

[![Kiến trúc Ngày 3](images/eduhub-day03.svg)](images/eduhub-day03.svg)

**Mục tiêu:** chạy được test component có HTTP thật đi qua MSW `setupServer`.

**Chú ý:**

- `setupFiles` trong target `test` của `angular.json` trỏ tới `test-setup.ts`: `beforeAll(server.listen)`, `afterEach(server.resetHandlers + seed lại db)`, `afterAll(server.close)`.
- `setupFiles` chỉ áp dụng cho từng target `test`. Spec nằm trong lib (ví dụ `libs/auth` có `auth-interceptor.spec.ts` dùng `server.use()`) cũng phải khai báo cùng `setupFiles` trong target `test` của lib đó. Nếu thiếu, MSW server không được `listen`, request ra mạng thật và lỗi `HttpErrorResponse` với `status: 0` thay vì kết quả đã mock.
- Dùng `provideHttpClient()` (mặc định đã dùng Fetch, `withFetch()` đã deprecated) để app và test cùng một đường HTTP.
- `renderWithProviders()` trong `libs/testing` nhận tham số `tenant`, `user`, `routes` để mỗi test chỉ khai báo điều nó quan tâm.

**Lệnh:**

```bash
npm i -D @testing-library/angular @testing-library/user-event @testing-library/jest-dom @vitest/coverage-v8
ng test shell --no-watch
ng test mocks --no-watch
```

**Snippet:**

`angular.json` – target `test` của shell:

```json
"test": {
  "builder": "@angular/build:unit-test",
  "options": {
    "runner": "vitest",
    "setupFiles": ["projects/shell/src/test-setup.ts"]
  }
}
```

`projects/shell/src/test-setup.ts` – vòng đời MSW server:

```ts
import '@testing-library/jest-dom/vitest';
import { afterAll, afterEach, beforeAll } from 'vitest';
import { server, reset, seed } from '@eduhub/mocks';

beforeAll(() => {
    server.listen({ onUnhandledFrame: 'error' });
    seed();
});
afterEach(() => {
  server.resetHandlers();
  reset();
});
afterAll(() => server.close());
```

`libs/testing/src/render-with-providers.ts`:

```ts
import { Type } from '@angular/core';
import { provideHttpClient } from '@angular/common/http';
import { provideRouter, Routes } from '@angular/router';
import { render, RenderResult } from '@testing-library/angular';

export interface RenderOptions {
  tenant?: string;
  user?: { id: string; role: 'student' | 'teacher' };
  routes?: Routes;
}

export async function renderWithProviders<T>(
  component: Type<T>,
  { tenant = 'alpha', user, routes = [] }: RenderOptions = {},
): Promise<RenderResult<T>> {
  return render(component, {
    providers: [
      provideHttpClient(),
      provideRouter(routes),
      // Ngày 6 sẽ thay bằng interceptor đọc tenant từ TenantService
      { provide: 'TEST_TENANT', useValue: tenant },
      { provide: 'TEST_USER', useValue: user ?? null },
    ],
  });
}
```

`projects/shell/src/app/course-list.ts` – component để test:

```ts
import { ChangeDetectionStrategy, Component, inject } from '@angular/core';
import { HttpClient } from '@angular/common/http';
import { toSignal } from '@angular/core/rxjs-interop';
import { catchError, map, of, startWith } from 'rxjs';

type Course = { id: string; title: string };
type State = { courses: Course[]; error: boolean };

@Component({
  selector: 'app-course-list',
  changeDetection: ChangeDetectionStrategy.OnPush,
  template: `
    @if (state().error) {
      <p role="alert">Không tải được danh sách khóa học</p>
    } @else {
      <ul>
        @for (c of state().courses; track c.id) {
          <li>{{ c.title }}</li>
        }
      </ul>
    }
  `,
})
export class CourseList {
  private http = inject(HttpClient);
  state = toSignal(
    this.http.get<Course[]>('/api/courses', { headers: { 'X-Tenant-Id': 'alpha' } }).pipe(
      map((courses): State => ({ courses, error: false })),
      catchError(() => of<State>({ courses: [], error: true })),
      startWith<State>({ courses: [], error: false }),
    ),
    { requireSync: true },
  );
}
```

`projects/shell/src/app/course-list.spec.ts`:

```ts
import { screen } from '@testing-library/angular';
import { http, HttpResponse } from 'msw';
import { server } from '@eduhub/mocks';
import { renderWithProviders } from '@eduhub/testing';
import { CourseList } from './course-list';

describe('CourseList', () => {
  it('render khóa học của tenant alpha từ MSW', async () => {
    await renderWithProviders(CourseList);
    const items = await screen.findAllByRole('listitem');
    expect(items).toHaveLength(5);
    expect(items[0]).toHaveTextContent(/^alpha/);
  });

  it('hiện thông báo lỗi khi API trả 500', async () => {
    server.use(http.get('/api/courses', () => new HttpResponse(null, { status: 500 })));
    await renderWithProviders(CourseList);
    expect(await screen.findByRole('alert')).toBeInTheDocument();
  });
});
```

Lưu ý: URL tương đối `/api/courses` cần base URL trong môi trường test (jsdom/happy-dom). Nếu `fetch` báo invalid URL, dùng handler với `'*/api/courses'` hoặc đặt `url` trong cấu hình môi trường test.

**Xong khi:** 1 test render danh sách khóa học từ MSW xanh, và `server.use(...500)` làm test hiện thông báo lỗi.

### Ngày 4 – Signals cốt lõi + TenantService (Thứ Năm 29/10)

[![Kiến trúc Ngày 4](images/eduhub-day04.svg)](images/eduhub-day04.svg)

**Mục tiêu:** `TenantService` giữ tenant bằng `signal`, theme áp dụng qua `effect`.

**Chú ý:**

- `computed` cho giá trị suy ra (theme, locale, feature flag). `effect` chỉ để đồng bộ ra ngoài (CSS variable, `document.title`), **không** dùng để set signal khác.
- Dùng `input()`, `input.required()`, `model()`, `output()`. Không dùng `@Input()` decorator.
- Control flow `@for` bắt buộc có `track`. Track theo id, không theo `$index`.
- Mọi component đặt `ChangeDetectionStrategy.OnPush`.

**Lệnh:**

```bash
ng g service tenant --project=tenant
ng g component tenant-switcher --project=shell
ng test tenant --no-watch
```

**Snippet:**

`libs/tenant/src/tenant.service.ts`:

```ts
import { computed, effect, Injectable, signal } from '@angular/core';

export type Theme = { primary: string; name: string };

const THEMES: Record<string, Theme> = {
  alpha: { name: 'Alpha', primary: '#1d4ed8' },
  beta: { name: 'Beta', primary: '#15803d' },
};

@Injectable({ providedIn: 'root' })
export class TenantService {
  readonly tenantId = signal('alpha');
  readonly theme = computed(() => THEMES[this.tenantId()] ?? THEMES['alpha']);
  readonly locale = computed(() => (this.tenantId() === 'beta' ? 'en-US' : 'vi-VN'));

  constructor() {
    // effect chỉ đồng bộ ra ngoài (CSS variable, title), không set signal khác
    effect(() => {
      const { primary, name } = this.theme();
      document.documentElement.style.setProperty('--color-primary', primary);
      document.title = `EduHub – ${name}`;
    });
  }

  setTenant(id: string) {
    this.tenantId.set(id);
  }
}
```

`libs/tenant/src/public-api.ts`: `export * from './tenant.service';`

`projects/shell/src/app/tenant-switcher/tenant-switcher.ts`:

```ts
import { ChangeDetectionStrategy, Component, inject, input, output } from '@angular/core';
import { TenantService } from '@eduhub/tenant';

@Component({
  selector: 'app-tenant-switcher',
  changeDetection: ChangeDetectionStrategy.OnPush,
  template: `
    <label>
      {{ label() }}
      <select [value]="tenant.tenantId()" (change)="onChange($any($event.target).value)">
        @for (id of tenants(); track id) {
          <option [value]="id">{{ id }}</option>
        }
      </select>
    </label>
  `,
})
export class TenantSwitcher {
  protected tenant = inject(TenantService);
  tenants = input.required<string[]>();
  label = input('Tenant');
  changed = output<string>();

  onChange(id: string) {
    this.tenant.setTenant(id);
    this.changed.emit(id);
  }
}
```

Dùng trong `app.ts`: `<app-tenant-switcher [tenants]="['alpha', 'beta']" />` và import `TenantSwitcher`.

`libs/tenant/src/tenant.service.spec.ts`:

```ts
import { TestBed } from '@angular/core/testing';
import { TenantService } from './tenant.service';

describe('TenantService', () => {
  it('đổi tenant thì theme và locale đổi', () => {
    const svc = TestBed.inject(TenantService);
    expect(svc.theme().name).toBe('Alpha');
    svc.setTenant('beta');
    expect(svc.theme().name).toBe('Beta');
    expect(svc.locale()).toBe('en-US');
  });

  it('effect ghi CSS variable', () => {
    const svc = TestBed.inject(TenantService);
    svc.setTenant('beta');
    TestBed.tick();
    expect(document.documentElement.style.getPropertyValue('--color-primary')).toBe('#15803d');
  });
});
```

`tenant-switcher.spec.ts` (zoneless, không cần Zone.js):

```ts
import { provideZonelessChangeDetection } from '@angular/core';
import { render, screen } from '@testing-library/angular';
import userEvent from '@testing-library/user-event';
import { TenantService } from '@eduhub/tenant';
import { TenantSwitcher } from './tenant-switcher';

it('chọn beta thì TenantService đổi tenant', async () => {
  const { fixture } = await render(TenantSwitcher, {
    inputs: { tenants: ['alpha', 'beta'] },
    providers: [provideZonelessChangeDetection()],
  });
  await userEvent.selectOptions(screen.getByRole('combobox'), 'beta');
  expect(fixture.debugElement.injector.get(TenantService).tenantId()).toBe('beta');
});
```

**Xong khi:** test chứng minh đổi tenant thì `computed` theme đổi, và component switcher hoạt động mà không có Zone.js.

### Ngày 5 – DI chuyên sâu (Thứ Sáu 30/10)

[![Kiến trúc Ngày 5](images/eduhub-day05.svg)](images/eduhub-day05.svg)

**Mục tiêu:** hiểu và chứng minh được injector nào resolve provider nào.

**Chú ý:**

- `TENANT_CONFIG = new InjectionToken(..., { providedIn: 'root', factory })` cho giá trị mặc định, rồi override trong `providers` của một route con.
- `inject()` chỉ chạy trong injection context. Ngoài context thì dùng `runInInjectionContext` hoặc truyền `Injector`.
- So sánh `providedIn: 'root'`, `providers` ở route, `providers` ở component. Ghi lại vòng đời của từng loại.

**Lệnh:**

```bash
ng test tenant --no-watch
```

**Snippet:**

`libs/tenant/src/tenant.config.ts` – token có default ở root, và helper để override:

```ts
import { inject, InjectionToken, Injector, Provider, runInInjectionContext } from '@angular/core';

export interface TenantConfig {
  tenantId: string;
  currency: string;
  features: { reports: boolean };
}

export const DEFAULT_TENANT_CONFIG: TenantConfig = {
  tenantId: 'alpha',
  currency: 'VND',
  features: { reports: false },
};

// providedIn: 'root' + factory: không cần khai báo ở đâu cả vẫn inject được
export const TENANT_CONFIG = new InjectionToken<TenantConfig>('TENANT_CONFIG', {
  providedIn: 'root',
  factory: () => DEFAULT_TENANT_CONFIG,
});

// Override một phần: lấy config của injector cha (skipSelf) rồi merge
export function provideTenantConfig(override: Partial<TenantConfig>): Provider {
  return {
    provide: TENANT_CONFIG,
    useFactory: (): TenantConfig => ({
      ...(inject(TENANT_CONFIG, { skipSelf: true, optional: true }) ?? DEFAULT_TENANT_CONFIG),
      ...override,
    }),
  };
}

// Ngoài injection context (callback, setTimeout, hàm thường): truyền Injector vào
export function readTenantConfig(injector: Injector): TenantConfig {
  return runInInjectionContext(injector, () => inject(TENANT_CONFIG));
}
```

`libs/tenant/src/public-api.ts`: thêm `export * from './tenant.config';`

`projects/shell/src/app/reports/reports.ts` – component đọc config từ injector gần nhất:

```ts
import { ChangeDetectionStrategy, Component, inject } from '@angular/core';
import { TENANT_CONFIG } from '@eduhub/tenant';

@Component({
  selector: 'app-reports',
  changeDetection: ChangeDetectionStrategy.OnPush,
  template: `
    <h2>Báo cáo – {{ config.tenantId }}</h2>
    @if (config.features.reports) {
      <p>Đơn vị tiền tệ: {{ config.currency }}</p>
    } @else {
      <p role="alert">Tenant này chưa bật báo cáo</p>
    }
  `,
})
export class Reports {
  protected readonly config = inject(TENANT_CONFIG);
}
```

`projects/shell/src/app/app.routes.ts` – override ở `providers` của route cha `t/beta`:

```ts
import { Routes } from '@angular/router';
import { provideTenantConfig } from '@eduhub/tenant';

export const routes: Routes = [
  { path: '', pathMatch: 'full', redirectTo: 'courses' },
  { path: 'courses', loadComponent: () => import('./course-list').then((m) => m.CourseList) },
  { path: 'reports', loadComponent: () => import('./reports/reports').then((m) => m.Reports) },
  {
    path: 't/beta',
    // Route tạo EnvironmentInjector con: mọi route con thấy config này
    providers: [provideTenantConfig({ tenantId: 'beta', currency: 'USD', features: { reports: true } })],
    children: [
      { path: 'reports', loadComponent: () => import('./reports/reports').then((m) => m.Reports) },
    ],
  },
];
```

`libs/tenant/src/tenant.config.spec.ts` – chứng minh injector nào resolve provider nào:

```ts
import { Component, inject, Injector } from '@angular/core';
import { TestBed } from '@angular/core/testing';
import { provideRouter } from '@angular/router';
import { RouterTestingHarness } from '@angular/router/testing';
import { provideTenantConfig, readTenantConfig, TENANT_CONFIG } from './tenant.config';

@Component({ template: `{{ config.tenantId }}` })
class Probe {
  config = inject(TENANT_CONFIG);
}

@Component({
  selector: 'scoped-probe',
  providers: [provideTenantConfig({ tenantId: 'gamma' })],
  template: ``,
})
class ScopedProbe {
  config = inject(TENANT_CONFIG);
}

describe('TENANT_CONFIG', () => {
  beforeEach(() => {
    TestBed.configureTestingModule({
      providers: [
        provideRouter([
          { path: 'reports', component: Probe },
          {
            path: 't/beta',
            providers: [provideTenantConfig({ tenantId: 'beta', features: { reports: true } })],
            children: [{ path: 'reports', component: Probe }],
          },
        ]),
      ],
    });
  });

  it('route /t/beta/reports nhận config override', async () => {
    const harness = await RouterTestingHarness.create();
    const probe = await harness.navigateByUrl('/t/beta/reports', Probe);
    expect(probe.config.tenantId).toBe('beta');
    expect(probe.config.features.reports).toBe(true);
    expect(probe.config.currency).toBe('VND'); // phần không override lấy từ cha
  });

  it('route khác vẫn nhận default', async () => {
    const harness = await RouterTestingHarness.create();
    const probe = await harness.navigateByUrl('/reports', Probe);
    expect(probe.config.tenantId).toBe('alpha');
  });

  it('providers ở component tạo instance riêng cho component đó', () => {
    const fixture = TestBed.createComponent(ScopedProbe);
    expect(fixture.componentInstance.config.tenantId).toBe('gamma');
    expect(TestBed.inject(TENANT_CONFIG).tenantId).toBe('alpha'); // root không bị ảnh hưởng
  });

  it('inject() ngoài injection context ném NG0203, runInInjectionContext thì được', () => {
    expect(() => inject(TENANT_CONFIG)).toThrow(/NG0203/);
    expect(readTenantConfig(TestBed.inject(Injector)).tenantId).toBe('alpha');
  });
});
```

`docs/decisions.md` – ADR:

```md
## ADR-001: Chỗ đặt provider cho cấu hình theo tenant (30/10)

**Bối cảnh:** cần config mặc định cho cả app, nhưng một nhánh route (`/t/beta/...`) cần giá trị khác.

**Quyết định:**
- `TENANT_CONFIG` là `InjectionToken` với `providedIn: 'root'` + `factory` → default, tree-shakable.
- Override bằng `providers` ở route cha (`provideTenantConfig`), không đặt ở component.
- `provideTenantConfig` merge với config của injector cha (`skipSelf`), chỉ ghi đè phần cần đổi.

| Chỗ đặt | Injector | Vòng đời | Dùng khi |
|---|---|---|---|
| `providedIn: 'root'` | Root EnvironmentInjector | Singleton suốt app | Default, service dùng chung |
| `providers` ở route | EnvironmentInjector con của route | Tạo lần đầu vào route, **không** hủy khi rời route | Config/service cho một nhánh route, lazy feature |
| `providers` ở component | NodeInjector của component | Mỗi instance component một bản, hủy theo component | State cục bộ của một cây component |

**Hệ quả:** route con mới dưới `t/beta` tự nhận override. Nếu cần hủy state khi rời route thì dùng provider ở component, không dùng route.
```

**Xong khi:** có test chứng minh route `/t/beta/reports` nhận config override, route khác vẫn nhận default. Có 1 ADR về chỗ đặt provider.

### Ngày 6 – Router functional: interceptor, guard, resolver (Thứ Bảy 31/10, 3–4 giờ)

[![Kiến trúc Ngày 6](images/eduhub-day06.svg)](images/eduhub-day06.svg)

**Mục tiêu:** routing lazy, interceptor gắn tenant/token, refresh token khi 401, guard theo role.

**Chú ý:**

- Refresh token phải **single-flight**: 5 request cùng nhận 401 thì chỉ gọi refresh một lần, rồi cả 5 retry. Dùng một `Observable` chia sẻ bằng `shareReplay({ bufferSize: 1, refCount: true })`.
- Không retry request refresh chính nó, tránh vòng lặp vô hạn.
- Bật `withComponentInputBinding()` để param route thành signal input.
- Thứ tự interceptor quan trọng: tenant → auth → error.
- `setupFiles` ở Ngày 3 chỉ nằm trong target `test` của shell. Spec của `libs/auth` (như `auth-interceptor.spec.ts`, dùng `server.use()`) chạy bằng target `test` riêng, nên phải khai báo `setupFiles` trỏ tới `projects/shell/src/test-setup.ts` trong target `test` của `auth` (và `tenant` nếu có spec dùng MSW). Thiếu bước này, MSW server không được `listen`, request ra mạng thật và test lỗi `HttpErrorResponse` với `status: 0` thay vì 401/dữ liệu đã mock.

**Lệnh:**

```bash
ng g interceptor tenant --project=tenant --functional
ng g interceptor auth --project=auth --functional
ng g guard role --project=auth --functional
ng g resolver tenant --project=tenant --functional
ng test auth --no-watch
```

**Snippet:**

`libs/tenant/src/tenant.interceptor.ts` – gắn `X-Tenant-Id` cho mọi request:

```ts
import { HttpInterceptorFn } from '@angular/common/http';
import { inject } from '@angular/core';
import { TenantService } from './tenant.service';

export const tenantInterceptor: HttpInterceptorFn = (req, next) => {
  const tenantId = inject(TenantService).tenantId(); // đọc signal tại thời điểm gửi
  return next(req.clone({ setHeaders: { 'X-Tenant-Id': tenantId } }));
};
```

`libs/tenant/src/tenant.resolver.ts` – lấy tenant từ param `:tenantId`, nếu không có thì từ `TENANT_CONFIG` của route (Ngày 5):

```ts
import { inject } from '@angular/core';
import { ResolveFn } from '@angular/router';
import { TENANT_CONFIG } from './tenant.config';
import { TenantService } from './tenant.service';

export const tenantResolver: ResolveFn<string> = (route) => {
  // Resolver chạy trong injection context của route → thấy provider override của route
  const id = route.paramMap.get('tenantId') ?? inject(TENANT_CONFIG).tenantId;
  inject(TenantService).setTenant(id);
  return id;
};
```

`libs/tenant/src/public-api.ts`: thêm `export * from './tenant.interceptor';` và `export * from './tenant.resolver';`

`libs/auth/src/auth.service.ts` – token trong signal, refresh **single-flight**:

```ts
import { HttpClient, HttpContext, HttpContextToken } from '@angular/common/http';
import { computed, inject, Injectable, signal } from '@angular/core';
import { finalize, map, Observable, shareReplay, tap } from 'rxjs';

export type Role = 'student' | 'teacher';
export interface User {
  id: string;
  role: Role;
}

/** Đánh dấu request không đi qua auth interceptor (login, refresh) */
export const SKIP_AUTH = new HttpContextToken<boolean>(() => false);

@Injectable({ providedIn: 'root' })
export class AuthService {
  private http = inject(HttpClient);
  private refreshInFlight$: Observable<string> | null = null;

  readonly accessToken = signal<string | null>(null);
  readonly user = signal<User | null>(null);
  readonly role = computed(() => this.user()?.role ?? null);

  setSession(token: string, user: User) {
    this.accessToken.set(token);
    this.user.set(user);
  }

  login(email: string): Observable<User> {
    return this.http
      .post<{ accessToken: string; user: User }>(
        '/auth/login',
        { email },
        { context: new HttpContext().set(SKIP_AUTH, true) },
      )
      .pipe(
        tap(({ accessToken, user }) => this.setSession(accessToken, user)),
        map(({ user }) => user),
      );
  }

  /** N request 401 cùng lúc → chỉ 1 POST /auth/refresh, tất cả dùng chung kết quả */
  refresh(): Observable<string> {
    this.refreshInFlight$ ??= this.http
      .post<{ accessToken: string }>('/auth/refresh', {}, {
        context: new HttpContext().set(SKIP_AUTH, true), // không retry chính nó
      })
      .pipe(
        map(({ accessToken }) => accessToken),
        tap((token) => this.accessToken.set(token)),
        finalize(() => (this.refreshInFlight$ = null)), // đợt 401 sau sẽ refresh lại
        shareReplay({ bufferSize: 1, refCount: true }),
      );
    return this.refreshInFlight$;
  }
}
```

`libs/auth/src/auth.interceptor.ts`:

```ts
import { HttpErrorResponse, HttpInterceptorFn, HttpRequest } from '@angular/common/http';
import { inject } from '@angular/core';
import { catchError, switchMap, throwError } from 'rxjs';
import { AuthService, SKIP_AUTH } from './auth.service';

const withToken = (req: HttpRequest<unknown>, token: string | null) =>
  token ? req.clone({ setHeaders: { Authorization: `Bearer ${token}` } }) : req;

export const authInterceptor: HttpInterceptorFn = (req, next) => {
  if (req.context.get(SKIP_AUTH)) return next(req);

  // inject() ngay đầu hàm: trong catchError đã ra khỏi injection context
  const auth = inject(AuthService);

  return next(withToken(req, auth.accessToken())).pipe(
    catchError((err: unknown) => {
      if (!(err instanceof HttpErrorResponse) || err.status !== 401) {
        return throwError(() => err);
      }
      // Retry đúng 1 lần; nếu vẫn 401 thì lỗi đi tiếp, không lặp
      return auth.refresh().pipe(switchMap((token) => next(withToken(req, token))));
    }),
  );
};
```

`libs/auth/src/role.guard.ts` – `CanMatchFn` để student không tải luôn chunk lazy của `/admin`:

```ts
import { inject } from '@angular/core';
import { CanMatchFn, Router } from '@angular/router';
import { AuthService, Role } from './auth.service';

export const roleGuard =
  (...allowed: Role[]): CanMatchFn =>
  () => {
    const role = inject(AuthService).role();
    return role !== null && allowed.includes(role)
      ? true
      : inject(Router).createUrlTree(['/forbidden']);
  };
```

`libs/auth/src/public-api.ts`:

```ts
export * from './auth.service';
export * from './auth.interceptor';
export * from './role.guard';
```

`projects/shell/src/app/core/error.interceptor.ts` – đứng **trong cùng** nên thấy lỗi trước auth; không nuốt 401:

```ts
import { HttpErrorResponse, HttpInterceptorFn } from '@angular/common/http';
import { tap } from 'rxjs';

export const errorInterceptor: HttpInterceptorFn = (req, next) =>
  next(req).pipe(
    tap({
      error: (err: unknown) => {
        if (err instanceof HttpErrorResponse && err.status >= 500) {
          console.error(`[HTTP ${err.status}] ${req.method} ${req.urlWithParams}`);
        }
      },
    }),
  );
```

`projects/shell/src/app/app.config.ts` – thứ tự mảng = thứ tự request đi qua (tenant → auth → error → backend):

```ts
import { ApplicationConfig, provideBrowserGlobalErrorListeners } from '@angular/core';
import { provideHttpClient, withInterceptors } from '@angular/common/http';
import { provideRouter, withComponentInputBinding, withRouterConfig } from '@angular/router';
import { authInterceptor } from '@eduhub/auth';
import { tenantInterceptor } from '@eduhub/tenant';
import { errorInterceptor } from './core/error.interceptor';
import { routes } from './app.routes';

export const appConfig: ApplicationConfig = {
  providers: [
    provideBrowserGlobalErrorListeners(),
    provideRouter(
      routes,
      withComponentInputBinding(),
      // route con nhận được param/resolve data của route cha qua input()
      withRouterConfig({ paramsInheritanceStrategy: 'always' }),
    ),
    provideHttpClient(withInterceptors([tenantInterceptor, authInterceptor, errorInterceptor])),
  ],
};
```
`projects/shell/src/app/features/admin/admin-home.ts`:

```ts
import { ChangeDetectionStrategy, Component, inject } from '@angular/core';
import { AuthService } from '@eduhub/auth';

@Component({
  selector: 'app-admin-home',
  changeDetection: ChangeDetectionStrategy.OnPush,
  template: `
    <h1>Admin</h1>
    <p>Xin chào, {{ auth.user()?.id }} ({{ auth.role() }})</p>
  `,
})
export class AdminHome {
  protected readonly auth = inject(AuthService);
}
```

`projects/shell/src/app/forbidden.ts`:

```ts
import { ChangeDetectionStrategy, Component } from '@angular/core';
import { RouterLink } from '@angular/router';

@Component({
  selector: 'app-forbidden',
  imports: [RouterLink],
  changeDetection: ChangeDetectionStrategy.OnPush,
  template: `
    <h1>403 – Forbidden</h1>
    <p>Bạn không có quyền truy cập trang này.</p>
    <a routerLink="/courses">Về danh sách khoá học</a>
  `,
})
export class Forbidden {}
```

`projects/shell/src/app/app.routes.ts` – lazy, resolver, guard:

```ts
import { Routes } from '@angular/router';
import { roleGuard } from '@eduhub/auth';
import { provideTenantConfig, tenantResolver } from '@eduhub/tenant';

const tenantChildren: Routes = [
  { path: '', pathMatch: 'full', redirectTo: 'courses' },
  { path: 'courses', loadComponent: () => import('./course-list').then((m) => m.CourseList) },
  { path: 'reports', loadComponent: () => import('./reports/reports').then((m) => m.Reports) },
];

export const routes: Routes = [
  { path: '', pathMatch: 'full', redirectTo: 'courses' },
  { path: 'courses', loadComponent: () => import('./course-list').then((m) => m.CourseList) },
  {
    path: 't/beta', // đứng trước t/:tenantId để giữ override của Ngày 5
    providers: [provideTenantConfig({ tenantId: 'beta', currency: 'USD', features: { reports: true } })],
    resolve: { tenant: tenantResolver },
    children: tenantChildren,
  },
  { path: 't/:tenantId', resolve: { tenant: tenantResolver }, children: tenantChildren },
  {
    path: 'admin',
    canMatch: [roleGuard('teacher')],
    loadComponent: () => import('./features/admin/admin-home').then((m) => m.AdminHome),
  },
  { path: 'forbidden', loadComponent: () => import('./forbidden').then((m) => m.Forbidden) },
];
```

`projects/shell/src/app/reports/reports.ts` – resolve data thành signal input:

```ts
export class Reports {
  protected readonly config = inject(TENANT_CONFIG);
  readonly tenant = input<string>(); // từ resolve: { tenant: tenantResolver }
}
```

`projects/shell/src/app/course-list.ts` – bỏ header cứng, interceptor lo việc này:

```ts
state = toSignal(
  this.http.get<Course[]>('/api/courses').pipe(
    map((courses): State => ({ courses, error: false })),
    catchError(() => of<State>({ courses: [], error: true })),
    startWith<State>({ courses: [], error: false }),
  ),
  { requireSync: true },
);
```

Trong `app.ts` xóa luôn đoạn gọi `/api/courses` tạm thời của Ngày 2, thay `@for` trong `app.html` bằng `<router-outlet />`.

`libs/mocks/src/handlers/auth.ts`:

```ts
import { delay, http, HttpResponse } from 'msw';

let seq = 0;

export const authHandlers = [
  http.post('/auth/login', async ({ request }) => {
    const { email } = (await request.json()) as { email: string };
    const role = email.startsWith('teacher') ? 'teacher' : 'student';
    return HttpResponse.json({ accessToken: `token-${++seq}`, user: { id: email, role } });
  }),
  http.post('/auth/refresh', async () => {
    await delay(50); // mô phỏng độ trễ mạng để thấy single-flight
    return HttpResponse.json({ accessToken: `token-${++seq}` });
  }),
];
```

`libs/mocks/src/handlers/index.ts`: `export const handlers = [...coursesHandler, ...authHandlers];`

`libs/testing/src/render-with-providers.ts` – thay token giả `TEST_TENANT`/`TEST_USER` bằng interceptor thật:

```ts
import { Type } from '@angular/core';
import { provideHttpClient, withInterceptors } from '@angular/common/http';
import { provideRouter, Routes, withComponentInputBinding } from '@angular/router';
import { render, RenderResult } from '@testing-library/angular';
import { AuthService, authInterceptor, User } from '@eduhub/auth';
import { TenantService, tenantInterceptor } from '@eduhub/tenant';

export interface RenderOptions {
  tenant?: string;
  user?: User;
  routes?: Routes;
}

export async function renderWithProviders<T>(
  component: Type<T>,
  { tenant = 'alpha', user, routes = [] }: RenderOptions = {},
): Promise<RenderResult<T>> {
  return render(component, {
    providers: [
      provideHttpClient(withInterceptors([tenantInterceptor, authInterceptor])),
      provideRouter(routes, withComponentInputBinding()),
      {
        provide: TenantService,
        useFactory: () => {
          const svc = new TenantService(); // factory là injection context → effect() chạy được
          svc.setTenant(tenant);
          return svc;
        },
      },
      {
        provide: AuthService,
        useFactory: () => {
          const svc = new AuthService();
          if (user) svc.setSession('test-token', user);
          return svc;
        },
      },
    ],
  });
}
```

`libs/auth/src/auth.interceptor.spec.ts` – điều kiện (1) và (2):

```ts
import { HttpClient, provideHttpClient, withInterceptors } from '@angular/common/http';
import { TestBed } from '@angular/core/testing';
import { delay, http, HttpResponse } from 'msw';
import { firstValueFrom } from 'rxjs';
import { server } from '@eduhub/mocks/node';
import { TenantService, tenantInterceptor } from '@eduhub/tenant';
import { authInterceptor } from './auth.interceptor';
import { AuthService } from './auth.service';

describe('tenant + auth interceptor', () => {
  let httpClient: HttpClient;

  beforeEach(() => {
    TestBed.configureTestingModule({
      providers: [provideHttpClient(withInterceptors([tenantInterceptor, authInterceptor]))],
    });
    httpClient = TestBed.inject(HttpClient);
  });

  it('mọi request có X-Tenant-Id, kể cả request bỏ qua auth', async () => {
    const seen: (string | null)[] = [];
    // handler không trả gì → MSW chuyển tiếp xuống handler thật
    server.use(http.all('*', ({ request }) => void seen.push(request.headers.get('X-Tenant-Id'))));

    TestBed.inject(TenantService).setTenant('beta');
    await firstValueFrom(httpClient.get('/api/courses'));
    await firstValueFrom(TestBed.inject(AuthService).login('student@eduhub.dev'));

    expect(seen).toEqual(['beta', 'beta']);
  });

  it('3 request đồng thời nhận 401 → đúng 1 lần /auth/refresh, cả 3 retry thành công', async () => {
    let refreshCalls = 0;
    server.use(
      http.get('/api/courses', ({ request }) =>
        request.headers.get('Authorization') === 'Bearer fresh'
          ? HttpResponse.json([])
          : new HttpResponse(null, { status: 401 }),
      ),
      http.post('/auth/refresh', async () => {
        refreshCalls++;
        await delay(50);
        return HttpResponse.json({ accessToken: 'fresh' });
      }),
    );
    TestBed.inject(AuthService).setSession('expired', { id: 'u1', role: 'student' });

    const results = await Promise.all(
      [1, 2, 3].map(() => firstValueFrom(httpClient.get('/api/courses'))),
    );

    expect(results).toEqual([[], [], []]);
    expect(refreshCalls).toBe(1);
  });

  it('refresh lỗi thì báo lỗi, không lặp vô hạn', async () => {
    let refreshCalls = 0;
    server.use(
      http.get('/api/courses', () => new HttpResponse(null, { status: 401 })),
      http.post('/auth/refresh', () => {
        refreshCalls++;
        return new HttpResponse(null, { status: 401 });
      }),
    );

    await expect(firstValueFrom(httpClient.get('/api/courses'))).rejects.toMatchObject({ status: 401 });
    expect(refreshCalls).toBe(1);
  });
});
```

`angular.json` – target `test` của auth:

```json
"test": {
  "builder": "@angular/build:unit-test",
  "options": {
    "runner": "vitest",
    "setupFiles": ["projects/shell/src/test-setup.ts"]
  }
}
```

`libs/auth/src/role.guard.spec.ts` – điều kiện (3):

```ts
import { Component } from '@angular/core';
import { provideHttpClient } from '@angular/common/http';
import { TestBed } from '@angular/core/testing';
import { provideRouter, Router } from '@angular/router';
import { RouterTestingHarness } from '@angular/router/testing';
import { AuthService, Role } from './auth.service';
import { roleGuard } from './role.guard';

@Component({ template: `Admin` })
class AdminPage {}

@Component({ template: `Forbidden` })
class ForbiddenPage {}

async function navigateAs(role: Role, url: string) {
  TestBed.configureTestingModule({
    providers: [
      provideHttpClient(),
      provideRouter([
        { path: 'admin', canMatch: [roleGuard('teacher')], component: AdminPage },
        { path: 'forbidden', component: ForbiddenPage },
      ]),
    ],
  });
  TestBed.inject(AuthService).setSession('t', { id: 'u1', role });
  const harness = await RouterTestingHarness.create();
  await harness.navigateByUrl(url);
  return harness;
}

describe('roleGuard', () => {
  it('chặn student vào /admin', async () => {
    const harness = await navigateAs('student', '/admin');
    expect(TestBed.inject(Router).url).toBe('/forbidden');
    expect(harness.routeNativeElement?.textContent).toContain('Forbidden');
  });

  it('cho teacher vào /admin', async () => {
    const harness = await navigateAs('teacher', '/admin');
    expect(TestBed.inject(Router).url).toBe('/admin');
    expect(harness.routeNativeElement?.textContent).toContain('Admin');
  });
});
```

**Xong khi:** test MSW: (1) mọi request có `X-Tenant-Id`; (2) 3 request đồng thời nhận 401 → đúng 1 lần gọi `/auth/refresh`; (3) guard chặn student vào `/admin`.

### Ngày 7 – UI lib, CI, tổng kết tuần (Chủ nhật 1/11, 3–4 giờ)

[![Kiến trúc Ngày 7](images/eduhub-day07.svg)](images/eduhub-day07.svg)

**Mục tiêu:** `DataTable`, `Modal`, `FormField` có test, CI chạy trên GitHub Actions.

**Chú ý:**

- `DataTable`: sort, empty state, loading state. Test bằng `getByRole('columnheader')`, không dùng class CSS.
- `libs/ui` có target `test` riêng, cần `test-setup.ts` với jest-dom (xem snippet), nếu không `toHaveAttribute` lỗi `Invalid Chai property`.
- `Modal` dùng CDK Overlay: focus trap, `Esc` để đóng, trả focus về nút mở.
- `FormField`: test label gắn đúng control (`getByLabelText`) và lỗi hiện qua `role="alert"`, không dùng class CSS.
- CI chỉ cần `npm ci` → `npm run verify`. E2E thêm từ Tuần 3.

**Lệnh:**

```bash
ng add @angular/cdk
ng g component data-table --project=ui
ng g component modal --project=ui
ng g component form-field --project=ui
ng test ui --no-watch --coverage
mkdir -p .github/workflows   # tạo ci.yml
git tag week-1 && git push --tags
```

**Snippet:**

`projects/libs/ui/src/test-setup.ts` – matcher jest-dom cho spec của `ui` (không cần MSW):

```ts
import '@testing-library/jest-dom/vitest';
```

`angular.json` – target `test` của `ui`:

```json
"test": {
  "builder": "@angular/build:unit-test",
  "options": {
    "tsConfig": "projects/libs/ui/tsconfig.spec.json",
    "setupFiles": ["projects/libs/ui/src/test-setup.ts"]
  }
}
```

`projects/libs/ui/tsconfig.spec.json` – thêm `test-setup.ts` vào `include`:

```json
"include": ["src/**/*.d.ts", "src/**/*.spec.ts", "src/test-setup.ts"]
```

`libs/ui/src/lib/data-table/data-table.ts` – sort, loading, empty state:

```ts
import { ChangeDetectionStrategy, Component, computed, input, signal } from '@angular/core';

export interface Column<T> {
  key: keyof T & string;
  header: string;
}

@Component({
  selector: 'eh-data-table',
  changeDetection: ChangeDetectionStrategy.OnPush,
  template: `
    @if (loading()) {
      <p role="status">Đang tải...</p>
    } @else if (rows().length === 0) {
      <p role="status">Không có dữ liệu</p>
    } @else {
      <table>
        <thead>
          <tr>
            @for (col of columns(); track col.key) {
              <th
                scope="col"
                role="columnheader"
                [attr.aria-sort]="ariaSort(col.key)"
              >
                <button type="button" (click)="toggleSort(col.key)">{{ col.header }}</button>
              </th>
            }
          </tr>
        </thead>
        <tbody>
          @for (row of sorted(); track $index) {
            <tr>
              @for (col of columns(); track col.key) {
                <td>{{ row[col.key] }}</td>
              }
            </tr>
          }
        </tbody>
      </table>
    }
  `,
})
export class DataTable<T extends Record<string, unknown>> {
  readonly columns = input.required<Column<T>[]>();
  readonly rows = input<T[]>([]);
  readonly loading = input(false);

  protected readonly sortKey = signal<string | null>(null);
  protected readonly sortDir = signal<'asc' | 'desc'>('asc');

  protected readonly sorted = computed(() => {
    const key = this.sortKey();
    const rows = [...this.rows()];
    if (!key) return rows;
    const dir = this.sortDir() === 'asc' ? 1 : -1;
    return rows.sort((a, b) => String(a[key]).localeCompare(String(b[key]), 'vi') * dir);
  });

  protected toggleSort(key: string) {
    if (this.sortKey() === key) {
      this.sortDir.update((d) => (d === 'asc' ? 'desc' : 'asc'));
    } else {
      this.sortKey.set(key);
      this.sortDir.set('asc');
    }
  }

  protected ariaSort(key: string) {
    if (this.sortKey() !== key) return 'none';
    return this.sortDir() === 'asc' ? 'ascending' : 'descending';
  }
}
```

`libs/ui/src/lib/data-table/data-table.spec.ts` – truy vấn theo role, không theo class:

```ts
import { render, screen } from '@testing-library/angular';
import userEvent from '@testing-library/user-event';
import { DataTable } from './data-table';

const columns = [{ key: 'name', header: 'Tên' }];
const rows = [{ name: 'Toán' }, { name: 'Anh' }, { name: 'Lý' }];

const names = () =>
  screen.getAllByRole('row').slice(1).map((r) => r.textContent?.trim());

describe('DataTable', () => {
  it('sắp xếp tăng rồi giảm khi bấm header', async () => {
    await render(DataTable, { inputs: { columns, rows } });
    const header = screen.getByRole('columnheader', { name: 'Tên' });

    await userEvent.click(screen.getByRole('button', { name: 'Tên' }));
    expect(header).toHaveAttribute('aria-sort', 'ascending');
    expect(names()).toEqual(['Anh', 'Lý', 'Toán']);

    await userEvent.click(screen.getByRole('button', { name: 'Tên' }));
    expect(header).toHaveAttribute('aria-sort', 'descending');
    expect(names()).toEqual(['Toán', 'Lý', 'Anh']);
  });

  it('hiện empty state', async () => {
    await render(DataTable, { inputs: { columns, rows: [] } });
    expect(screen.getByRole('status')).toHaveTextContent('Không có dữ liệu');
    expect(screen.queryByRole('table')).toBeNull();
  });

  it('hiện loading state', async () => {
    await render(DataTable, { inputs: { columns, rows, loading: true } });
    expect(screen.getByRole('status')).toHaveTextContent('Đang tải');
    expect(screen.queryByRole('table')).toBeNull();
  });
});
```

`libs/ui/src/lib/modal/modal.ts` – CDK Dialog lo focus trap, `Esc` và trả focus về nút mở:

```ts
import { Component, inject, input } from '@angular/core';
import { DialogRef } from '@angular/cdk/dialog';

@Component({
  selector: 'eh-modal',
  template: `
    <div class="modal" role="dialog" aria-modal="true" [attr.aria-label]="title()">
      <h2>{{ title() }}</h2>
      <ng-content />
      <button type="button" (click)="close()">Đóng</button>
    </div>
  `,
})
export class Modal {
  readonly title = input.required<string>();
  private readonly ref = inject(DialogRef, { optional: true });

  protected close() {
    this.ref?.close();
  }
}
```

`libs/ui/src/lib/modal/modal.service.ts`:

```ts
import { Dialog } from '@angular/cdk/dialog';
import { ComponentType } from '@angular/cdk/portal';
import { Injectable, inject } from '@angular/core';

@Injectable({ providedIn: 'root' })
export class ModalService {
  private readonly dialog = inject(Dialog);

  open<T>(component: ComponentType<T>, data?: unknown) {
    return this.dialog.open(component, {
      data,
      hasBackdrop: true,
      autoFocus: 'first-tabbable',
      restoreFocus: true,
      closeOnNavigation: true,
    });
  }
}
```

`libs/ui/src/lib/modal/modal.spec.ts` – `Esc` đóng và focus về nút mở:

```ts
import { Component, inject } from '@angular/core';
import { fireEvent, render, screen, waitFor } from "@testing-library/angular";
import userEvent from '@testing-library/user-event';
import { Modal } from './modal';
import { ModalService } from './modal.service';

@Component({
  imports: [Modal],
  template: `<eh-modal title="Xác nhận"><p>Bạn chắc chứ?</p></eh-modal>`,
})
class ConfirmContent {}

@Component({
  template: `<button type="button" (click)="open()">Mở</button>`,
})
class Host {
  private readonly modal = inject(ModalService);
  open() {
    this.modal.open(ConfirmContent);
  }
}

describe('Modal', () => {
  it("Esc đóng modal và trả focus về nút mở", async () => {
		await render(Host);
		const opener = screen.getByRole("button", { name: "Mở" });

		await userEvent.click(opener);
		expect(
			await screen.findByRole("dialog", { name: "Xác nhận" }),
		).toBeVisible();

		fireEvent.keyDown(document.activeElement ?? document.body, {
			key: "Escape",
			code: "Escape",
			keyCode: 27,
		});
		await waitFor(() => expect(screen.queryByRole("dialog")).toBeNull());
		expect(opener).toHaveFocus();
	});

	it("nút Đóng đóng modal và trả focus về nút mở", async () => {
		await render(Host);
		const opener = screen.getByRole("button", { name: "Mở" });

		await userEvent.click(opener);
		expect(
			await screen.findByRole("dialog", { name: "Xác nhận" }),
		).toBeVisible();

		await userEvent.click(screen.getByRole("button", { name: "Đóng" }));
		expect(screen.queryByRole("dialog")).toBeNull();
		expect(opener).toHaveFocus();
	});
});
```

`libs/ui/src/lib/form-field/form-field.ts` – nối label, hint, lỗi bằng `aria-*`:

```ts
import { Component, input } from '@angular/core';

@Component({
  selector: 'eh-form-field',
  template: `
    <label [for]="controlId()">{{ label() }}</label>
    <ng-content />
    @if (error(); as message) {
      <p [id]="controlId() + '-error'" role="alert">{{ message }}</p>
    }
  `,
})
export class FormField {
  readonly label = input.required<string>();
  readonly controlId = input.required<string>();
  readonly error = input<string | null>(null);
}
```

`libs/ui/src/lib/form-field/form-field.spec.ts` – label gắn với control, lỗi chỉ hiện khi có `error`:

```ts
import { render, screen } from '@testing-library/angular';
import { FormField } from './form-field';

const template = `
  <eh-form-field label="Email" controlId="email" [error]="error">
    <input id="email" type="email" />
  </eh-form-field>
`;

describe('FormField', () => {
  it('gắn label với control được project vào', async () => {
    await render(template, { imports: [FormField], componentProperties: { error: null } });
    expect(screen.getByLabelText('Email')).toHaveAttribute('id', 'email');
  });

  it('không hiện lỗi khi error rỗng', async () => {
    await render(template, { imports: [FormField], componentProperties: { error: null } });
    expect(screen.queryByRole('alert')).toBeNull();
  });

  it('hiện lỗi với role alert và id theo controlId', async () => {
    await render(template, {
      imports: [FormField],
      componentProperties: { error: 'Email không hợp lệ' },
    });
    const alert = screen.getByRole('alert');
    expect(alert).toHaveTextContent('Email không hợp lệ');
    expect(alert).toHaveAttribute('id', 'email-error');
  });
});
```

`.github/workflows/ci.yml`:

```yaml
name: ci
on:
  push:
    branches: [main]
  pull_request:

concurrency:
  group: ci-${{ github.ref }}
  cancel-in-progress: true

jobs:
  verify:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - uses: actions/setup-node@v4
        with:
          node-version: 22
          cache: npm
      - run: npm ci
      - run: npm run verify
      - run: npx ng test ui --no-watch --coverage
```

Đặt ngưỡng coverage trong `angular.json` (target `test` của `ui`) để CI tự fail khi dưới 80%:

```json
"options": {
  "tsConfig": "projects/libs/ui/tsconfig.spec.json",
  "setupFiles": ["projects/shell/src/test-setup.ts"],
  "coverageThresholds": { "statements": 80, "branches": 80, "functions": 80, "lines": 80 }
}
```

**Xong khi:** CI xanh, coverage `ui` ≥ 80%, đã viết retro tuần 1.

## Tuần 2 – RxJS, Signals, SignalStore, SignalR mock (2/11 – 8/11)

Cuối tuần: học sinh nhận điểm realtime qua SignalR (mock bằng MSW), giáo viên sửa điểm có optimistic update và rollback, không còn `subscribe()` thủ công trong component.

Từ tuần này đến hết Tuần 3, feature đặt trong `projects/shell/src/app/features/<khu>` (catalog, learning, admin), logic dùng chung đặt trong `libs/`. Tuần 4 sẽ tách mỗi thư mục `features/<khu>` thành một remote, nên giữ chúng không import chéo nhau ngay từ đầu.

### Ngày 8 – Ôn flattening operators bằng marble (Thứ Hai 2/11)

[![Kiến trúc Ngày 8](images/eduhub-day08.svg)](images/eduhub-day08.svg)

**Mục tiêu:** tự giải thích được khác biệt `switchMap`, `mergeMap`, `concatMap`, `exhaustMap` bằng 4 marble test.

**Chú ý:**

- Dùng cùng một input marble cho cả 4 operator, chỉ đổi operator. Nhìn output khác nhau là hiểu ngay.
- `TestScheduler` chạy virtual time. Đừng dùng `setTimeout` hay `fakeAsync` trong marble test.
- Ghi bảng "operator → khi nào dùng → ví dụ trong EduHub" vào `docs/journal.md`.

**Lệnh:**

```bash
# libs/util/src/rx/flattening.spec.ts
ng test util --no-watch
```

**Snippet:**

`libs/util/src/rx/flattening.spec.ts` – cùng một input marble, chỉ đổi operator:

```ts
import { concatMap, exhaustMap, mergeMap, Observable, switchMap } from 'rxjs';
import { TestScheduler } from 'rxjs/testing';

describe('flattening operators', () => {
  let scheduler: TestScheduler;

  beforeEach(() => {
    scheduler = new TestScheduler((actual, expected) => expect(actual).toEqual(expected));
  });

  // outer phát 'a' ở frame 0 và 'b' ở frame 4; mỗi inner phát x ở +2, y ở +5, xong ở +6
  const cases: [string, (project: () => Observable<string>) => (o: Observable<string>) => Observable<string>, string][] = [
    ['mergeMap: chạy song song, kết quả xen kẽ', (p) => mergeMap(p), '--x--yx--y|'],
    ['switchMap: b hủy inner của a, mất y của a', (p) => switchMap(p), '--x---x--y|'],
    ['concatMap: b chờ a xong rồi mới chạy', (p) => concatMap(p), '--x--y--x--y|'],
    ['exhaustMap: b bị bỏ qua vì a còn đang chạy', (p) => exhaustMap(p), '--x--y|'],
  ];

  it.each(cases)('%s', (_name, operator, expected) => {
    scheduler.run(({ cold, expectObservable }) => {
      const outer = cold('a---b|');
      const inner = () => cold('--x--y|');
      expectObservable(outer.pipe(operator(inner))).toBe(expected);
    });
  });
});
```

Bảng ghi vào `docs/journal.md`:

| Operator | Khi nào dùng | Ví dụ trong EduHub |
| --- | --- | --- |
| `switchMap` | chỉ cần kết quả mới nhất, hủy cái cũ | tìm kiếm khóa học |
| `mergeMap` | song song, thứ tự không quan trọng | upload nhiều file (giới hạn `concurrent`) |
| `concatMap` | tuần tự, giữ đúng thứ tự | lưu điểm từng học sinh |
| `exhaustMap` | bỏ qua khi đang xử lý | nút nộp bài (chống double-submit) |

**Xong khi:** 4 marble test xanh và bảng so sánh có ví dụ thật: tìm kiếm, upload, lưu theo thứ tự, nộp bài.

### Ngày 9 – Typeahead tìm khóa học (Thứ Ba 3/11)

[![Kiến trúc Ngày 9](images/eduhub-day09.svg)](images/eduhub-day09.svg)

**Mục tiêu:** ô tìm kiếm có `debounceTime` → `distinctUntilChanged` → `switchMap`, đủ 4 trạng thái loading/error/empty/data.

**Chú ý:**

- `catchError` phải đặt **bên trong** `switchMap`. Đặt bên ngoài thì một lỗi sẽ giết cả stream, ô tìm kiếm chết luôn.
- Gom trạng thái thành một kiểu `{ status, data, error }` rồi `toSignal`, template chỉ đọc signal.
- Handler MSW dùng `delay()` theo từ khóa để dựng race condition có chủ đích.

**Lệnh:**

```bash
ng g component features/catalog/course-search --project=shell
ng test data-access --no-watch
```

**Snippet:**

`libs/mocks/src/handlers/courses.ts` – thêm handler tìm kiếm, từ khóa "ang" cố tình chậm:

```ts
import { delay } from 'msw';

http.get('/api/courses/search', async ({ request }) => {
  const q = new URL(request.url).searchParams.get('q') ?? '';
  await delay(q.startsWith('ang') ? 800 : 100);
  const tenantId = request.headers.get('X-Tenant-Id') ?? '';
  return HttpResponse.json(
    db.course.findMany({
      where: { tenantId: { equals: tenantId }, title: { contains: q } },
    }),
  );
}),
```

`libs/data-access/src/lib/course-search.ts` – `catchError` nằm **trong** `switchMap`:

```ts
import { Observable, catchError, debounceTime, distinctUntilChanged, map, of, startWith, switchMap } from 'rxjs';

export interface Course {
  id: string;
  title: string;
}

export interface SearchState {
  status: 'idle' | 'loading' | 'success' | 'empty' | 'error';
  data: Course[];
  error: string | null;
}

export const IDLE: SearchState = { status: 'idle', data: [], error: null };
const LOADING: SearchState = { status: 'loading', data: [], error: null };

export function searchCourses(
  term$: Observable<string>,
  fetchCourses: (q: string) => Observable<Course[]>,
  debounceMs = 300,
): Observable<SearchState> {
  return term$.pipe(
    map((t) => t.trim()),
    debounceTime(debounceMs),
    distinctUntilChanged(),
    switchMap((term) =>
      term.length < 2
        ? of(IDLE)
        : fetchCourses(term).pipe(
            map((data): SearchState => ({ status: data.length ? 'success' : 'empty', data, error: null })),
            startWith(LOADING),
            catchError(() => of<SearchState>({ status: 'error', data: [], error: 'Không tìm được, thử lại' })),
          ),
    ),
  );
}
```

`libs/data-access/src/lib/course-search.spec.ts` – marble test debounce và hủy request cũ:

```ts
import { TestScheduler } from 'rxjs/testing';
import { Course, SearchState, searchCourses } from './course-search';

describe('searchCourses', () => {
  let scheduler: TestScheduler;
  const loading: SearchState = { status: 'loading', data: [], error: null };
  const result = (title: string): SearchState => ({
    status: 'success',
    data: [{ id: title, title }],
    error: null,
  });

  beforeEach(() => {
    scheduler = new TestScheduler((actual, expected) => expect(actual).toEqual(expected));
  });

  it('debounce: chỉ từ khóa cuối được gửi đi', () => {
    scheduler.run(({ hot, cold, expectObservable }) => {
      const term$ = hot('a 100ms b', { a: 'ang', b: 'rxjs' });
      const fetch = () => cold<Course[]>('50ms r|', { r: [{ id: 'rxjs', title: 'rxjs' }] });

      expectObservable(searchCourses(term$, fetch)).toBe('401ms l 49ms s', {
        l: loading,
        s: result('rxjs'),
      });
    });
  });

  it('switchMap: request cũ bị hủy, kết quả muộn không ghi đè', () => {
    scheduler.run(({ hot, cold, expectObservable }) => {
      const term$ = hot('a 400ms b', { a: 'ang', b: 'rxjs' });
      const fetch = (q: string) =>
        q === 'ang'
          ? cold<Course[]>('1000ms s|', { s: [{ id: 'ang', title: 'ang' }] })
          : cold<Course[]>('50ms r|', { r: [{ id: 'rxjs', title: 'rxjs' }] });

      expectObservable(searchCourses(term$, fetch)).toBe('300ms l 400ms l 49ms s', {
        l: loading,
        s: result('rxjs'),
      });
    });
  });
});
```

`projects/shell/src/app/features/catalog/course-search/course-search.ts`:

```ts
import { HttpClient } from '@angular/common/http';
import { ChangeDetectionStrategy, Component, inject, signal } from '@angular/core';
import { toObservable, toSignal } from '@angular/core/rxjs-interop';
import { Course, IDLE, searchCourses } from '@eduhub/data-access';

@Component({
  selector: 'app-course-search',
  changeDetection: ChangeDetectionStrategy.OnPush,
  template: `
    <label for="q">Tìm khóa học</label>
    <input id="q" #q type="search" [value]="term()" (input)="term.set(q.value)" />

    @switch (state().status) {
      @case ('loading') { <p role="status">Đang tìm...</p> }
      @case ('error') { <p role="alert">{{ state().error }}</p> }
      @case ('empty') { <p role="status">Không có khóa học phù hợp</p> }
      @case ('success') {
        <ul>
          @for (c of state().data; track c.id) {
            <li>{{ c.title }}</li>
          }
        </ul>
      }
    }
  `,
})
export class CourseSearch {
  private readonly http = inject(HttpClient);
  protected readonly term = signal('');
  protected readonly state = toSignal(
    searchCourses(toObservable(this.term), (q) =>
      this.http.get<Course[]>('/api/courses/search', { params: { q } }),
    ),
    { initialValue: IDLE },
  );
}
```

`course-search.spec.ts` – test MSW: race condition và phục hồi sau lỗi 500:

```ts
import { provideHttpClient } from '@angular/common/http';
import { render, screen } from '@testing-library/angular';
import userEvent from '@testing-library/user-event';
import { delay, http, HttpResponse } from 'msw';
import { server } from '@eduhub/mocks/node';
import { CourseSearch } from './course-search';

const setup = () => render(CourseSearch, { providers: [provideHttpClient()] });

it('gõ "ang" (chậm) rồi "rxjs" (nhanh): kết quả cuối là rxjs', async () => {
  server.use(
    http.get('/api/courses/search', async ({ request }) => {
      const q = new URL(request.url).searchParams.get('q');
      await delay(q === 'ang' ? 800 : 100);
      return HttpResponse.json([{ id: q, title: `kết quả ${q}` }]);
    }),
  );
  await setup();
  const box = screen.getByRole('searchbox');

  await userEvent.type(box, 'ang');
  await new Promise((r) => setTimeout(r, 400)); // request "ang" đã bay đi
  await userEvent.clear(box);
  await userEvent.type(box, 'rxjs');

  expect(await screen.findByText('kết quả rxjs')).toBeVisible();
  await new Promise((r) => setTimeout(r, 1000)); // đợi "ang" về muộn
  expect(screen.queryByText('kết quả ang')).toBeNull();
  expect(screen.getByText('kết quả rxjs')).toBeVisible();
});

it('server trả 500 một lần, gõ tiếp vẫn tìm được', async () => {
  server.use(
    http.get('/api/courses/search', () => new HttpResponse(null, { status: 500 }), { once: true }),
    http.get('/api/courses/search', () => HttpResponse.json([{ id: '1', title: 'ổn rồi' }])),
  );
  await setup();
  const box = screen.getByRole('searchbox');

  await userEvent.type(box, 'abc');
  expect(await screen.findByRole('alert')).toHaveTextContent('Không tìm được');

  await userEvent.type(box, 'd');
  expect(await screen.findByText('ổn rồi')).toBeVisible();
});
```

**Xong khi:** (1) marble test debounce + hủy request cũ; (2) test MSW gõ "ang" (chậm 800ms) rồi "rxjs" (nhanh 100ms), kết quả cuối là "rxjs"; (3) server trả 500 một lần, gõ tiếp vẫn tìm được.

### Ngày 10 – Nộp bài và upload (Thứ Tư 4/11)

[![Kiến trúc Ngày 10](images/eduhub-day10.svg)](images/eduhub-day10.svg)

**Mục tiêu:** nộp bài chống double-submit bằng `exhaustMap`, upload nhiều file song song tối đa 3.

**Chú ý:**

- `mergeMap(fn, 3)` giới hạn concurrency. Kiểm tra bằng cách đếm request đang chạy trong handler MSW.
- Không `subscribe()` trong component: dùng `rxMethod` của `@ngrx/signals` hoặc `outputToObservable` + `toSignal`.
- `takeUntilDestroyed()` chỉ cần khi buộc phải subscribe tay, ghi lý do vào code.

**Lệnh:**

```bash
npm i @ngrx/signals
ng g component features/learning/assignment-submit --project=shell
ng test --no-watch
```

**Xong khi:** test click "Nộp" 5 lần nhanh → đúng 1 POST; upload 7 file → không lúc nào có quá 3 request đồng thời.

### Ngày 11 – Interop Signals ↔ RxJS (Thứ Năm 5/11)

[![Kiến trúc Ngày 11](images/eduhub-day11.svg)](images/eduhub-day11.svg)

**Mục tiêu:** làm cùng một màn danh sách lớp học theo 2 cách và viết được khi nào chọn cách nào.

**Chú ý:**

- Cách A: `HttpClient` + RxJS + `toSignal`. Cách B: `httpResource` (reactive theo signal params) + `linkedSignal` cho trang hiện tại.
- `toSignal` cần `initialValue` hoặc chấp nhận `undefined`. `requireSync` chỉ dùng khi source phát đồng bộ.
- `linkedSignal`: reset trang về 1 khi đổi bộ lọc, nhưng người dùng vẫn đổi trang được.
- `httpResource` hợp với GET phụ thuộc tham số; RxJS vẫn mạnh hơn cho luồng phức tạp (retry, debounce, websocket).

**Lệnh:**

```bash
ng test data-access --no-watch
```

**Xong khi:** cả 2 cách có test giống nhau và cùng xanh; có 1 ADR "httpResource vs RxJS".

### Ngày 12 – Gradebook SignalStore (Thứ Sáu 6/11)

[![Kiến trúc Ngày 12](images/eduhub-day12.svg)](images/eduhub-day12.svg)

**Mục tiêu:** store điểm có `withState`, `withComputed`, `withMethods`, optimistic update và rollback.

**Chú ý:**

- Optimistic: `patchState` ngay, giữ snapshot cũ, gọi API; lỗi thì `patchState(snapshot)` và báo lỗi.
- Hai lần sửa cùng một ô liên tiếp: lần 1 lỗi không được ghi đè kết quả lần 2. Dùng `concatMap` theo từng ô hoặc so version.
- Store nhận API qua DI để test có thể thay bằng MSW, không mock service.

**Lệnh:**

```bash
# libs/data-access/src/gradebook/gradebook.store.ts
ng test data-access --no-watch --coverage
```

**Xong khi:** test (1) sửa điểm → UI đổi ngay trước khi API trả; (2) `server.use(http.patch(..., () => HttpResponse.error()))` → điểm quay lại giá trị cũ và có thông báo.

### Ngày 13 – SignalR mock bằng MSW (Thứ Bảy 7/11, 3–4 giờ)

[![Kiến trúc Ngày 13](images/eduhub-day13.svg)](images/eduhub-day13.svg)

**Mục tiêu:** `@microsoft/signalr` kết nối được tới hub giả trong MSW, đi qua cả negotiate và handshake.

**Chú ý:**

- Negotiate: `http.post('*/hubs/grades/negotiate')` trả `connectionToken` và transport `WebSockets`.
- Hub: `ws.link('ws://*/hubs/grades')`. Mỗi message kết thúc bằng `\u001e`. Trả `{}` khi nhận handshake, ping `{"type":6}` định kỳ.
- Export helper `pushEvent(target, payload)` và `dropConnections()` cho test và dev panel.
- Chỉ dùng JSON protocol, không MessagePack. Đối chiếu API `ws.link` (`broadcast`, `clients`) với bản MSW đã cài.
- `RealtimeClient` là interface trả `Observable<GradeEvent>`. Component và store chỉ biết interface này.

**Lệnh:**

```bash
npm i @microsoft/signalr
# libs/mocks/src/handlers/signalr.ts
# libs/data-access/src/realtime/{realtime-client.ts,signalr-realtime-client.ts}
ng serve shell   # DevTools > Network > WS: thấy frame handshake và ping
```

**Xong khi:** gọi `pushEvent('gradeUpdated', …)` từ dev panel thì console của app log được event.

### Ngày 14 – Realtime vào store, reconnect, tổng kết (Chủ nhật 8/11, 3–4 giờ)

[![Kiến trúc Ngày 14](images/eduhub-day14.svg)](images/eduhub-day14.svg)

**Mục tiêu:** điểm cập nhật realtime trong UI, đứt kết nối thì tự nối lại với exponential backoff.

**Chú ý:**

- Chọn **một** nơi lo reconnect. Khuyên tắt `withAutomaticReconnect` và tự làm bằng RxJS `retry({ delay: (err, n) => timer(min(1000 * 2 ** n, 30000)) })` để test được bằng marble.
- Sau khi nối lại phải tải lại snapshot điểm, vì có thể đã lỡ event trong lúc mất kết nối.
- Không kết nối hub khi chạy trên server (để dành cho tuần 3): bọc bằng `isPlatformBrowser`.
- Kiểm tra leak: mở/đóng trang gradebook 10 lần, heap snapshot không tăng số `HubConnection`.

**Lệnh:**

```bash
ng test data-access --no-watch --coverage
git tag week-2 && git push --tags
```

**Xong khi:** (1) test `pushEvent` → ô điểm trên UI đổi; (2) `dropConnections()` → kết nối lại và nhận event tiếp; (3) marble test lịch backoff 1s, 2s, 4s… tối đa 30s; retro tuần 2.

## Tuần 3 – SSR, Hydration, Forms, Performance (9/11 – 15/11)

Cuối tuần: catalog SSR trả HTML có nội dung thật, không double-fetch, có số liệu Lighthouse trước/sau, form tạo bài kiểm tra có test và không lỗi a11y nghiêm trọng.

### Ngày 15 – App catalog SSR + MSW phía server (Thứ Hai 9/11)

[![Kiến trúc Ngày 15](images/eduhub-day15.svg)](images/eduhub-day15.svg)

**Mục tiêu:** `mfe-catalog` chạy SSR, render danh sách khóa học từ MSW ngay trên server.

**Chú ý:**

- Request phía server không đi qua Service Worker. Gọi `server.listen()` của MSW trong `server.ts` khi chạy dev, tắt hẳn ở production build.
- `HttpClient` trên server cần URL tuyệt đối. Thêm interceptor nối base URL khi `isPlatformServer`.
- Khai báo render mode trong `app.routes.server.ts`: `/courses` dùng `Prerender`, `/courses/:slug` dùng `Server`, `/my` dùng `Client`.
- Chuyển feature catalog từ shell sang app này (đã tách thư mục từ tuần 2 nên chỉ là di chuyển).

**Lệnh:**

```bash
ng g application mfe-catalog --routing --style=scss --ssr
npx msw init projects/mfe-catalog/public --save
ng serve mfe-catalog
ng build mfe-catalog && node dist/mfe-catalog/server/server.mjs
curl -s http://localhost:4000/courses | grep -c "course-card"
```

**Xong khi:** `curl` (không chạy JS) trả về HTML có danh sách khóa học.

### Ngày 16 – Transfer cache, chống double-fetch (Thứ Ba 10/11)

[![Kiến trúc Ngày 16](images/eduhub-day16.svg)](images/eduhub-day16.svg)

**Mục tiêu:** trang SSR chỉ gọi API **một lần**, client hydrate xong không gọi lại.

**Chú ý:**

- `provideClientHydration(withHttpTransferCacheOptions({ includeHeaders: [...] }))`. Mặc định chỉ cache GET/HEAD và bỏ qua request có header `Authorization`.
- Header `X-Tenant-Id` phải giống nhau giữa server và client, nếu không key cache lệch và client gọi lại.
- Kiểm tra thủ công: tab Network sau khi load trang không có request `/api/courses` nào.

**Lệnh:**

```bash
npm i -D @playwright/test && npx playwright install chromium
# e2e/catalog/transfer-cache.spec.ts: đếm request /api/* sau khi trang hydrate
npx playwright test e2e/catalog
```

**Xong khi:** test Playwright xác nhận 0 request `/api/courses` từ trình duyệt khi mở trang chi tiết lần đầu.

### Ngày 17 – SEO, meta, ảnh (Thứ Tư 11/11)

[![Kiến trúc Ngày 17](images/eduhub-day17.svg)](images/eduhub-day17.svg)

**Mục tiêu:** trang chi tiết khóa học có `<title>`, meta description, OG tag, canonical và JSON-LD `Course` động.

**Chú ý:**

- Dùng `Title`, `Meta` service và inject `DOCUMENT` để chèn `<script type="application/ld+json">`. Không đụng `window` trực tiếp.
- Ảnh dùng `NgOptimizedImage`, ảnh LCP đặt `priority`.
- Test SSR bằng Playwright với `javaScriptEnabled: false` để chắc chắn nội dung có sẵn trong HTML thô.

**Lệnh:**

```bash
npx playwright test e2e/catalog/seo.spec.ts
curl -s http://localhost:4000/courses/angular-signals | grep -E "<title>|og:title|ld\+json"
```

**Xong khi:** test SEO xanh với JS tắt, `curl` thấy đủ title, OG và JSON-LD.

### Ngày 18 – Hydration và `@defer` (Thứ Năm 12/11)

[![Kiến trúc Ngày 18](images/eduhub-day18.svg)](images/eduhub-day18.svg)

**Mục tiêu:** dùng incremental hydration cho phần review và khóa học liên quan, không còn lỗi hydration mismatch.

**Chú ý:**

- `provideClientHydration(withIncrementalHydration())`, rồi `@defer (on viewport; hydrate on viewport)` cho khối dưới màn hình đầu tiên.
- Code chỉ chạy trên trình duyệt (đo kích thước, `localStorage`, kết nối SignalR) đặt trong `afterNextRender`.
- Lỗi `NG0500`… trong console là mismatch giữa HTML server và DOM client. Nguyên nhân thường gặp: `Date.now()`, random, HTML không hợp lệ.

**Lệnh:**

```bash
npx playwright test e2e/catalog/defer.spec.ts
```

**Xong khi:** test Playwright: khối review chưa có trước khi cuộn, có sau khi cuộn; console không có lỗi `NG05xx`.

### Ngày 19 – Typed reactive forms (Thứ Sáu 13/11)

[![Kiến trúc Ngày 19](images/eduhub-day19.svg)](images/eduhub-day19.svg)

**Mục tiêu:** form tạo bài kiểm tra có `FormArray` câu hỏi động, validator chéo và async validator.

**Chú ý:**

- Dùng `NonNullableFormBuilder` để form có kiểu chặt, `getRawValue()` trả đúng type.
- Validator chéo: ngày hết hạn phải sau ngày mở, tổng điểm các câu bằng 100.
- Async validator kiểm tra trùng tên: MSW trả 409. Thêm `debounce` để không gọi API mỗi phím.
- Nếu muốn mở rộng: đọc Signal Forms (API mới, còn thử nghiệm) và ghi so sánh ngắn, không bắt buộc dùng.

**Lệnh:**

```bash
ng g component features/admin/quiz-editor --project=shell
ng test shell --no-watch
```

**Xong khi:** test: thêm/xóa câu hỏi, tổng điểm sai thì nút lưu bị khóa, tên trùng thì hiện lỗi từ async validator.

### Ngày 20 – ControlValueAccessor và a11y (Thứ Bảy 14/11, 3–4 giờ)

[![Kiến trúc Ngày 20](images/eduhub-day20.svg)](images/eduhub-day20.svg)

**Mục tiêu:** một control `Rating` (hoặc rich-text) dùng được với `formControl` lẫn `ngModel`, không lỗi a11y nghiêm trọng.

**Chú ý:**

- CVA cài đủ `writeValue`, `registerOnChange`, `registerOnTouched`, `setDisabledState`. Hay quên cái cuối.
- Dùng phím mũi tên để đổi giá trị, có `role="slider"` hoặc nhóm radio, có `aria-valuenow`.
- axe chạy ở cả 2 nơi: component test và Playwright.

**Lệnh:**

```bash
npm i -D vitest-axe @axe-core/playwright
ng g component rating --project=ui
ng test ui --no-watch
npx playwright test e2e/a11y
```

**Xong khi:** CVA có test với cả 2 kiểu form; axe không có lỗi `serious`/`critical` trên form và trang catalog.

### Ngày 21 – Performance và tổng kết (Chủ nhật 15/11, 3–4 giờ)

[![Kiến trúc Ngày 21](images/eduhub-day21.svg)](images/eduhub-day21.svg)

**Mục tiêu:** có số liệu trước/sau tối ưu cho catalog và shell.

**Chú ý:**

- Đo bản **production build**, mỗi lần đo 3 lần lấy trung vị, ghi LCP, CLS, INP, TBT và kích thước bundle ban đầu.
- Tối ưu theo thứ tự: lazy route → `@defer` → ảnh → bỏ thư viện nặng.
- Đặt `budgets` trong `angular.json` để build fail nếu bundle phình.

**Lệnh:**

```bash
ng build mfe-catalog --stats-json
npx esbuild-visualizer --metadata dist/mfe-catalog/stats.json --open
npx lighthouse http://localhost:4000/courses --preset=desktop --view
npx playwright test
git tag week-3 && git push --tags
```

**Xong khi:** `docs/perf.md` có bảng số liệu trước/sau và lý do của từng thay đổi; thêm Playwright vào CI; retro tuần 3.

## Tuần 4 – Micro Frontend + Capstone (16/11 – 22/11)

Cuối tuần: shell + 3 remote deploy độc lập, capstone "Live Gradebook & Course Catalog" chạy đủ luồng, CI xanh, README có quyết định thiết kế.

### Ngày 22 – Native Federation: shell và 2 remote (Thứ Hai 16/11)

[![Kiến trúc Ngày 22](images/eduhub-day22.svg)](images/eduhub-day22.svg)

**Mục tiêu:** shell là dynamic host, `mfe-learning` và `mfe-admin` là remote, load qua manifest.

**Chú ý:**

- Tag `pre-mfe` trước khi chạy schematic, vì nó sửa `angular.json`, `main.ts` và thêm `bootstrap.ts`.
- Cài đúng major của Native Federation khớp với Angular.
- Remote expose **routes** (`./routes`), không expose từng component. Shell dùng `loadChildren` + `loadRemoteModule`.
- Chuyển `features/learning` và `features/admin` từ shell sang 2 app mới.

**Lệnh:**

```bash
ng g application mfe-learning --routing --style=scss --ssr=false
ng g application mfe-admin --routing --style=scss --ssr=false
npm i -D @angular-architects/native-federation
ng g @angular-architects/native-federation:init --project shell --port 4200 --type dynamic-host
ng g @angular-architects/native-federation:init --project mfe-learning --port 4201 --type remote
ng g @angular-architects/native-federation:init --project mfe-admin --port 4202 --type remote
# chạy 3 terminal
ng serve mfe-learning
ng serve mfe-admin
ng serve shell
```

**Xong khi:** từ `localhost:4200` điều hướng được sang `/learning` và `/admin`, tab Network thấy `remoteEntry.json` của từng remote.

### Ngày 23 – Shared dependencies và state dùng chung (Thứ Ba 17/11)

[![Kiến trúc Ngày 23](images/eduhub-day23.svg)](images/eduhub-day23.svg)

**Mục tiêu:** Angular, RxJS, `@eduhub/auth`, `@eduhub/tenant` chỉ tải **một lần**; đổi tenant ở shell thì remote cập nhật.

**Chú ý:**

- `shareAll({ singleton: true, strictVersion: true, requiredVersion: 'auto' })`. Lib nội bộ được share qua path mapping trong `tsconfig`.
- Service phải là singleton thật trên toàn trang. Nếu thấy 2 instance `TenantService`, kiểm tra lib đã được share chưa.
- Thử cố ý lệch version một package giữa shell và remote, ghi lại lỗi và cách nhận ra.
- So sánh 2 cách chia sẻ state: signal service trong shared lib và `CustomEvent` trên `window`. Ghi ADR.

**Lệnh:**

```bash
ng build shell && ng build mfe-learning
# kiểm tra trong DevTools > Network: chỉ 1 file @angular/core
```

**Xong khi:** Playwright test: đổi tenant `alpha` → `beta` ở shell, header và dữ liệu trong `mfe-learning` đổi theo.

### Ngày 24 – Cô lập lỗi và deploy độc lập (Thứ Tư 18/11)

[![Kiến trúc Ngày 24](images/eduhub-day24.svg)](images/eduhub-day24.svg)

**Mục tiêu:** một remote chết thì shell hiện fallback; đổi version remote chỉ bằng cách sửa manifest.

**Chú ý:**

- Bọc `loadRemoteModule` bằng `catch` trả về route fallback. Đặt thêm timeout để remote treo không làm shell treo.
- Remote chạy **standalone** (ngoài shell) là origin khác nên tự đăng ký MSW worker. Chạy trong shell thì worker của shell bắt request.
- Manifest (`public/federation.manifest.json`) đọc lúc chạy, không đóng gói vào bundle của shell.

**Lệnh:**

```bash
ng build mfe-learning --output-path=dist/releases/learning-v1
ng build mfe-learning --output-path=dist/releases/learning-v2   # sau khi sửa 1 dòng UI
npx serve dist/releases/learning-v1/browser -l 5001 --cors
npx serve dist/releases/learning-v2/browser -l 5002 --cors
# sửa manifest của shell: learning -> http://localhost:5002/remoteEntry.json, reload
npx playwright test e2e/mfe
```

**Xong khi:** test (1) `page.route('**/4202/**', r => r.abort())` → shell hiện fallback, `/learning` vẫn dùng được; (2) đổi manifest sang v2 thì thấy UI mới mà không build lại shell.

Nếu `mfe-catalog` (SSR) gây xung đột khi gắn Native Federation, giữ nó là app SSR độc lập. Thực tế site công khai cần SEO thường tách khỏi app sau đăng nhập; ghi điều này vào ADR.

### Ngày 25 – Capstone 1: luồng realtime xuyên MFE (Thứ Năm 19/11)

[![Kiến trúc Ngày 25](images/eduhub-day25.svg)](images/eduhub-day25.svg)

**Mục tiêu:** giáo viên sửa điểm trong `mfe-admin`, học sinh thấy điểm mới trong `mfe-learning` mà không reload.

**Chú ý:**

- MSW hub: khi `PATCH /grades/:id` thành công thì handler gọi `pushEvent('gradeUpdated', …)`. Đây là chỗ MSW đóng vai backend thật.
- 2 tenant phải khác nhau về theme, locale (`vi` và `en`) và ít nhất 1 feature flag.
- Chỉ một `HubConnection` cho cả trang, đặt trong shared lib.

**Lệnh:**

```bash
npm run start:all   # script chạy song song shell + 3 remote (dùng concurrently)
```

**Xong khi:** mở 2 cửa sổ (giáo viên, học sinh), sửa điểm ở cửa sổ 1 thì cửa sổ 2 đổi trong dưới 1 giây.

### Ngày 26 – Capstone 2: E2E luồng chính và luồng lỗi (Thứ Sáu 20/11)

[![Kiến trúc Ngày 26](images/eduhub-day26.svg)](images/eduhub-day26.svg)

**Mục tiêu:** E2E chứng minh luồng realtime và hai kịch bản lỗi.

**Chú ý:**

- Dùng 2 `browser.newContext()` trong cùng một test để có giáo viên và học sinh song song.
- Kịch bản lỗi dùng scenario MSW (`?scenario=flaky`) hoặc `worker.use(...)` qua `page.evaluate`.
- Không `waitForTimeout`. Chờ theo trạng thái UI (`expect(locator).toHaveText`).

**Lệnh:**

```bash
npx playwright test e2e/capstone --repeat-each=5   # bắt test flaky
npx playwright show-report
```

**Xong khi:** 3 test xanh 5/5 lần: sửa điểm → học sinh thấy; hub đứt → nối lại → nhận event tiếp; PATCH 500 → rollback + thông báo.

### Ngày 27 – Capstone 3: chất lượng (Thứ Bảy 21/11, 3–4 giờ)

[![Kiến trúc Ngày 27](images/eduhub-day27.svg)](images/eduhub-day27.svg)

**Mục tiêu:** đạt toàn bộ ngưỡng chất lượng bắt buộc.

**Chú ý:**

- Coverage chỉ ép cho `libs/*`, không ép cho app.
- Tự làm mutation test bằng tay: đổi `exhaustMap` thành `mergeMap`, bỏ rollback, bỏ `track`. Test phải đỏ; nếu vẫn xanh thì test đó chưa đủ.
- CI đầy đủ: lint → unit + coverage → build tất cả → Playwright smoke.

**Lệnh:**

```bash
ng test --no-watch --coverage
npx playwright test
npx lighthouse http://localhost:4000/courses --preset=desktop --view
npm run verify
```

**Xong khi:** checklist trong Phụ lục "Definition of Done của capstone" được tick hết.

### Ngày 28 – Tài liệu, tự chấm, demo (Chủ nhật 22/11, 3–4 giờ)

[![Kiến trúc Ngày 28](images/eduhub-day28.svg)](images/eduhub-day28.svg)

**Mục tiêu:** README đủ để người khác clone và chạy trong 5 phút, và bạn tự trình bày được kiến trúc trong 10 phút.

**Chú ý:**

- README: sơ đồ kiến trúc, cách chạy, danh sách scenario MSW, link tới `docs/decisions.md` và `docs/perf.md`.
- Quay video demo 3 phút hoặc tập nói thành tiếng 1 lần, như đang trình bày trong phỏng vấn.
- Chấm điểm theo bảng tự chấm, mục nào dưới 3 thì ghi việc cần làm tiếp.

**Lệnh:**

```bash
git tag v1.0 && git push --tags
```

**Xong khi:** đã tag `v1.0`, có bảng tự chấm và retro cả tháng.

## Phụ lục

### Lệnh hay dùng

| Việc | Lệnh |
| --- | --- |
| Chạy shell | `ng serve shell` |
| Chạy tất cả (Tuần 4) | `npm run start:all` |
| Test một project | `ng test <project> --no-watch` |
| Test + coverage | `ng test <project> --no-watch --coverage` |
| Test chỉ một file | `ng test <project> --include=**/gradebook.store.spec.ts` |
| E2E | `npx playwright test` · `npx playwright test --ui` |
| E2E tìm flaky | `npx playwright test --repeat-each=5` |
| Build SSR và chạy | `ng build mfe-catalog && node dist/mfe-catalog/server/server.mjs` |
| Xem bundle | `ng build <app> --stats-json` rồi `npx esbuild-visualizer --metadata dist/<app>/stats.json --open` |
| Lighthouse | `npx lighthouse <url> --preset=desktop --view` |
| Cập nhật Angular | `ng update @angular/core @angular/cli` |
| Kiểm tra trước commit | `npm run verify` |

### Scenario MSW

| Scenario | Bật bằng | Dùng để kiểm tra |
| --- | --- | --- |
| `happy` | mặc định | Luồng bình thường |
| `slow` | `?scenario=slow` | Loading state, race condition, timeout |
| `flaky` | `?scenario=flaky` | Retry, rollback, thông báo lỗi |
| `unauthorized` | `?scenario=unauthorized` | Refresh token, chuyển về trang đăng nhập |
| `empty` | `?scenario=empty` | Empty state |
| Hub đứt | `dropConnections()` | Reconnect, tải lại snapshot |

### Definition of Done của capstone

- [ ] Shell + 3 remote, mỗi remote build và deploy độc lập, đổi version bằng manifest
- [ ] 2 tenant khác nhau về theme, locale và feature flag
- [ ] Catalog SSR: HTML thô có nội dung, title, OG, JSON-LD; không double-fetch
- [ ] Gradebook realtime qua SignalR mock, có reconnect + backoff và tải lại snapshot
- [ ] SignalStore, không `subscribe()` thủ công trong component, không NgModule, zoneless
- [ ] Form tạo bài kiểm tra: `FormArray`, validator chéo, async validator, CVA
- [ ] Ít nhất 2 marble test (typeahead, backoff)
- [ ] E2E: luồng realtime 2 người dùng, hub đứt, API 500 rollback; xanh 5/5 lần
- [ ] E2E MFE: remote chết, shell không sập
- [ ] axe: không lỗi `serious`/`critical` trên các trang chính
- [ ] Coverage `libs/*` ≥ 80%, CI xanh
- [ ] README, `docs/decisions.md`, `docs/perf.md`, `docs/journal.md` đầy đủ

### Bảng tự chấm (1–5)

| Tiêu chí | 5 điểm khi | Điểm |
| --- | --- | --- |
| Kiến trúc | Ranh giới MFE rõ, không import chéo giữa remote, shared lib có lý do |  |
| RxJS/Signals | Chọn operator giải thích được, không leak, không subscribe tay |  |
| SSR/hydration | Không mismatch, không double-fetch, render mode hợp lý theo route |  |
| Chiến lược test | Đúng tầng, test hành vi, mutation tay làm test đỏ, không flaky |  |
| Độ tin cậy của mock | Một nguồn handler, có scenario lỗi/chậm, hub mock đi qua negotiate + handshake |  |
| Performance | Có số liệu trước/sau, có budget trong build |  |
| Tài liệu | ADR nêu rõ vì sao chọn cách này thay vì cách kia |  |

### Nguồn tham khảo

- [Native Federation trên npm](https://npmjs.com/package/@angular-architects/native-federation): lệnh `init` cho host và remote
- [Micro Frontends with Modern Angular – Angular In Depth](https://angularindepth.com/article/micro-frontends-with-modern-angular-part-1-standalone-and-esbuild/)
- [Lịch phát hành Angular](https://versionlog.com/angular/): v22 là bản major hiện hành
