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

---

Nice 👍 let’s connect the dots:

Shadow DOM and CSP are **two layers of defense** that protect your app from 3rd-party JS.

---

## 🛡 1. Content Security Policy (CSP)

CSP = **Firewall for resources**.

* Controls **what scripts, styles, images** can load.
* Blocks inline or injected scripts (unless allowed).
* Prevents most **cross-site injections (XSS)**.

Example:

```http
Content-Security-Policy: default-src 'self'; script-src 'self' https://trusted-cdn.com; object-src 'none'
```

👉 Effect:

* Malicious JS injected by attackers (like `<script>alert(1)</script>`) won’t run.
* Only your domain and trusted CDNs can load JS.

---

## 🌑 2. Shadow DOM

Shadow DOM = **Sandbox for components**.

* Isolates **markup, styles, and events**.
* Prevents **3rd-party scripts** from spying on keystrokes or modifying your UI.
* Example: A password field inside a closed Shadow DOM cannot be hooked by random JS on the page.

---

## 🔗 How They Work Together

Imagine your login page:

1. **Without CSP or Shadow DOM**

   * 3rd-party script can inject:

     ```js
     document.querySelector('input[type=password]')
       .addEventListener('input', e => sendToHacker(e.target.value));
     ```
   * Boom 💥 your password is stolen.

2. **With CSP only**

   * Prevents loading *new* malicious scripts.
   * But if you yourself added a trusted (but buggy) 3rd-party library, it can still spy.

3. **With Shadow DOM only**

   * Sensitive inputs are isolated.
   * 3rd-party JS has no direct access to them.
   * But if attacker injects `<script>` directly, it can still try other tricks.

4. **With CSP + Shadow DOM (Best Practice)** ✅

   * **CSP** makes sure only your trusted scripts run.
   * **Shadow DOM** makes sure even those trusted scripts cannot spy on sensitive components.
   * Together → double protection.

---

## ⚡ Analogy

* **CSP** = security guard at the building entrance (decides who can come in).
* **Shadow DOM** = locked safe inside your room (even trusted visitors can’t open it).

---

Let’s implement a **React credit card form** where:

* Inputs (Card Number, CVV) are inside a **Shadow DOM**.
* We block 3rd-party JS from attaching event listeners.
* CSP recommendation included.

---

## 🔒 SecureCreditCardForm.jsx

```jsx
import React, { useEffect, useRef } from "react";

// A secure component using Shadow DOM
export default function SecureCreditCardForm() {
  const containerRef = useRef(null);

  useEffect(() => {
    // Attach closed Shadow DOM for isolation
    const shadowRoot = containerRef.current.attachShadow({ mode: "closed" });

    // Create the form
    const wrapper = document.createElement("div");
    wrapper.innerHTML = `
      <style>
        form { font-family: sans-serif; padding: 12px; }
        input { display: block; margin: 8px 0; padding: 6px; width: 200px; }
        button { padding: 6px 12px; margin-top: 8px; }
      </style>
      <form id="secure-form">
        <label>Card Number</label>
        <input type="text" id="cardNumber" maxlength="16" required />

        <label>Expiry</label>
        <input type="text" id="expiry" placeholder="MM/YY" required />

        <label>CVV</label>
        <input type="password" id="cvv" maxlength="4" required />

        <button type="submit">Pay</button>
      </form>
    `;

    const form = wrapper.querySelector("#secure-form");

    // Prevent event sniffing by 3rd party JS
    wrapper.querySelectorAll("input").forEach((input) => {
      ["input", "keydown", "keyup"].forEach((evt) => {
        input.addEventListener(
          evt,
          (e) => {
            e.stopImmediatePropagation(); // block outside listeners
          },
          true // capture phase
        );
      });
    });

    // Handle secure submit
    form.addEventListener("submit", (e) => {
      e.preventDefault();
      const cardNumber = form.querySelector("#cardNumber").value;
      const expiry = form.querySelector("#expiry").value;
      const cvv = form.querySelector("#cvv").value;

      // 🚫 Never log sensitive values in real apps
      alert(`Processing payment with card ending in ${cardNumber.slice(-4)}`);

      // ✅ Send securely to backend over HTTPS only
    });

    shadowRoot.appendChild(wrapper);
  }, []);

  return <div ref={containerRef}></div>;
}
```

---





