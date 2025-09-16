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

