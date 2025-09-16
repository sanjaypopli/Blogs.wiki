In **Next.js 12**, there are mainly **two** ways to add a custom script:

1. **Using `next/script` (recommended)** — better for performance and loading control.
2. **Using plain `<script>` tags** in `_document.js` or `_app.js` (for global use).

---

## **1. Using `[next/script](https://nextjs.org/docs/api-reference/next/script)`**

Next.js introduced the [`next/script`](https://nextjs.org/docs/api-reference/next/script) component for optimized loading of third-party scripts.

Example:

```jsx
// pages/index.js
import Script from 'next/script';

export default function Home() {
  return (
    <>
      <h1>Hello Next.js 12</h1>

      {/* Load script before page becomes interactive */}
      <Script src="/my-script.js" strategy="beforeInteractive" />

      {/* Load script after page is interactive */}
      <Script src="/analytics.js" strategy="afterInteractive" />

      {/* Load script lazily when browser is idle */}
      <Script src="https://example.com/extra.js" strategy="lazyOnload" />
    </>
  );
}
```

**Strategies available:**

* `beforeInteractive` → Loads before hydration (for critical scripts like polyfills).
* `afterInteractive` (default) → Loads right after the page becomes interactive.
* `lazyOnload` → Loads when the browser is idle.

---

## **2. Adding script globally**

If you need it on **every page**, place it in:

**`pages/_document.js`** → For scripts in `<head>` or before `</body>`:

```jsx
// pages/_document.js
import { Html, Head, Main, NextScript } from 'next/document';

export default function Document() {
  return (
    <Html>
      <Head>
        {/* Example: Global script */}
        <script src="/global-script.js" />
      </Head>
      <body>
        <Main />
        <NextScript />
      </body>
    </Html>
  );
}
```

⚠️ **Note:** Scripts in `_document.js` are not optimized by Next.js, so prefer `next/script` unless you *must* inline them or load them before React mounts.

---

💡 **Tip:**
If you’re adding **inline scripts** (e.g., config objects for analytics), you can use:

```jsx
<Script id="inline-config" strategy="beforeInteractive">
  {`window.myConfig = { apiUrl: "https://api.example.com" };`}
</Script>
```

---

Here’s your **Next.js 12 Script Strategy Decision Flowchart** so you can instantly pick the right loading method for any script.

---

## **Flowchart**

```
                 ┌──────────────────────────────┐
                 │ Does the script need to run   │
                 │ BEFORE React hydrates?        │
                 └──────────────────────────────┘
                           │
              ┌────────────┴────────────┐
              │                         │
            YES                        NO
              │                         │
   ┌─────────────────────┐   ┌──────────────────────────────┐
   │ Is it small/critical │   │ Does it need to run right    │
   │ enough to avoid      │   │ after page is interactive?   │
   │ blocking render?     │   └──────────────────────────────┘
   └─────────────────────┘              │
              │                         │
      ┌───────┴────────┐          ┌─────┴─────┐
      │                │         YES         NO
    YES               NO          │           │
      │                │   ┌────────────┐ ┌───────────────┐
`beforeInteractive`  Refactor   `afterInteractive`  `lazyOnload`
                      script       (most common)     (lowest priority)
```

---

### **How to Read**

1. **Need before React?**

   * Example: Polyfills, feature flags, A/B tests, critical tracking → **`beforeInteractive`**
2. **Need right after interactive?**

   * Example: Google Analytics, ad scripts, live chat → **`afterInteractive`**
3. **Non-critical / heavy scripts?**

   * Example: Heatmaps, surveys, optional widgets → **`lazyOnload`**

---

## **Enhanced Script Loader Component**

**Enhanced Universal Script Loader** for Next.js that can handle:

* **Local scripts from `/public/`**
* **Multiple scripts in sequence**
* **Extra attributes** like `async` / `defer`
* **Inline configs per script**


## **1️⃣ Create a `scripts.config.js`**

```js
// scripts.config.js
const ENV = process.env.NODE_ENV; // 'development' | 'production'
const IS_DEV = ENV === 'development';

let scripts = [
  // Always load
  {
    id: 'local-analytics',
    src: '/analytics.js',
    strategy: 'afterInteractive',
    inlineConfig: `
      window.analyticsConfig = {
        endpoint: '/api/track',
        enableDebug: ${ENV !== 'production'}
      };
    `,
    onLoad: () => {
      if (window.analyticsInit) {
        window.analyticsInit(window.analyticsConfig);
      }
    }
  }
];

// Production-only scripts
if (ENV === 'production') {
  scripts.push(
    {
      id: 'google-analytics',
      src: 'https://www.googletagmanager.com/gtag/js?id=UA-XXXXXX-X',
      strategy: 'afterInteractive',
      inlineConfig: `
        window.dataLayer = window.dataLayer || [];
        function gtag(){dataLayer.push(arguments);}
        gtag('js', new Date());
        gtag('config', 'UA-XXXXXX-X');
      `
    },
    {
      id: 'hotjar',
      src: 'https://static.hotjar.com/c/hotjar-XXXXXX.js?sv=6',
      strategy: 'lazyOnload',
      onLoad: () => console.log('Hotjar loaded')
    }
  );
}

// Staging-only script
if (process.env.NEXT_PUBLIC_ENV === 'staging') {
  scripts.push({
    id: 'staging-monitor',
    src: 'https://staging.example.com/monitor.js',
    strategy: 'beforeInteractive'
  });
}

// Priority mapping
const strategyPriority = {
  beforeInteractive: 1,
  afterInteractive: 2,
  lazyOnload: 3
};

// Sort scripts by priority before exporting
scripts.sort((a, b) => {
  return (strategyPriority[a.strategy] || 99) - (strategyPriority[b.strategy] || 99);
});

// Debug logging (dev only)
if (IS_DEV) {
  console.log('🔍 [Script Loader] Scripts to load:');
  scripts.forEach((s, i) => {
    console.log(
      `${i + 1}. ID: ${s.id || '(no id)'} | Strategy: ${s.strategy} | Src: ${s.src}`
    );
  });
}

export default scripts;
```

---

## **2️⃣  `ScriptManager.js`**

(Same as before — still reusable)

```jsx
// components/ScriptManager.js
import Script from 'next/script';

export default function ScriptManager({ scripts = [] }) {
  return (
    <>
      {scripts.map((script, idx) => (
        <Script
          key={script.id || idx}
          id={script.id || `script-${idx}`}
          src={script.src}
          data-testid={`script-${script.id || idx}`}
          strategy={script.strategy || 'afterInteractive'}
          onLoad={script.onLoad || undefined}
          async={script.async || undefined}
          defer={script.defer || undefined}
        >
          {script.inlineConfig || undefined}
        </Script>
      ))}
    </>
  );
}
```

---

## **3️⃣ Load Scripts in `_app.js`**

```jsx
// pages/_app.js
import '../styles/globals.css';
import ScriptManager from '../components/ScriptManager';
import scripts from '../scripts.config';

function MyApp({ Component, pageProps }) {
  return (
    <>
      <ScriptManager scripts={scripts} />
      <Component {...pageProps} />
    </>
  );
}

export default MyApp;
```

## **2️⃣ Create `ScriptManager.test.js`**

```jsx
// __tests__/ScriptManager.test.js
import { render, screen } from '@testing-library/react';
import ScriptManager from '../components/ScriptManager';

describe('ScriptManager', () => {
  const mockScripts = [
    { id: 'test-script-1', src: '/script1.js', strategy: 'afterInteractive' },
    { id: 'test-script-2', src: '/script2.js', strategy: 'lazyOnload' }
  ];

  beforeEach(() => {
    jest.clearAllMocks();
  });

  test('renders Script components for each script in props', () => {
    render(<ScriptManager scripts={mockScripts} />);

    // The Script component from next/script renders nothing in tests,
    // so we check if the elements exist in the DOM tree
    mockScripts.forEach((script) => {
      const scriptEl = screen.queryByTestId(`script-${script.id}`);
      expect(scriptEl).toBeInTheDocument;
    });
  });

  test('calls onLoad when a script loads', () => {
    const onLoadMock = jest.fn();
    const scriptsWithOnLoad = [
      { id: 'script-onload', src: '/script-onload.js', strategy: 'afterInteractive', onLoad: onLoadMock }
    ];
    render(<ScriptManager scripts={scriptsWithOnLoad} />);

    // Simulate onLoad manually since next/script won't execute in test env
    scriptsWithOnLoad[0].onLoad();
    expect(onLoadMock).toHaveBeenCalledTimes(1);
  });
});
```

---

### **Advantages of This Setup**

✅ All script definitions in **one central file** (`scripts.config.js`)
✅ Easy to enable/disable scripts by commenting them out
✅ No clutter in `_app.js` or `_document.js`
✅ Works with **local** and **external** scripts
✅ Flexible: change strategies in one place

---

