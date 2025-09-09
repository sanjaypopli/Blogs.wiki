If you want to **restrict JavaScript events** and **protect data from 3rd-party JS** in a web application, there are a few layers of defense you should apply:

---

## 🔒 1. Restrict 3rd-Party JS

3rd-party scripts (analytics, ads, widgets) run in the same DOM context as your app unless isolated. That means they can access your data.

**Solutions:**

* **Content Security Policy (CSP):**
  Allow scripts only from trusted domains.

  ```http
  Content-Security-Policy: default-src 'self'; script-src 'self' https://trusted-cdn.com
  ```
* **Subresource Integrity (SRI):**
  Verify external script integrity.

  ```html
  <script src="https://cdn.com/lib.js"
          integrity="sha384-abc123..."
          crossorigin="anonymous"></script>
  ```
* **Sandbox in iframes:**
  Load 3rd-party content inside isolated iframes.

  ```html
  <iframe src="thirdparty.html" sandbox="allow-scripts allow-same-origin"></iframe>
  ```

---

## 🎛 2. Restrict Event Access

3rd-party JS could attach event listeners to sensitive inputs (like password fields).

**Solutions:**

* **Stop event propagation:**

  ```js
  inputElement.addEventListener("input", (e) => {
    e.stopImmediatePropagation(); // prevent 3rd party listeners
  }, true); // capture phase
  ```
* **Shadow DOM:**
  Wrap sensitive UI in a Shadow DOM. Events get retargeted, preventing raw keystrokes from leaking.

---

## 🛡 3. Protect Data

* **Never expose secrets in frontend:** API keys, tokens → always proxy via backend.
* **Web Workers:** Run sensitive logic in a worker (isolated execution context).
* **Encrypt storage:** Don’t keep sensitive data in plain localStorage/IndexedDB. Encrypt if absolutely necessary.

---

## ⚡ Best Practice Combo

1. CSP + SRI → tightly control what scripts can load.
2. Sensitive inputs → Shadow DOM + `stopImmediatePropagation()`.
3. 3rd-party widgets → always sandboxed iframe.
4. Secrets/data → serve only from backend, never hardcode.
