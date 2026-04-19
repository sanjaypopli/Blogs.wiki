A HAR (HTTP Archive) file is a JSON-formatted log that records all interactions between a web browser and a website. It acts as a comprehensive "snapshot" of a browsing session, capturing every request made, response received, and the exact timing of each event.
## Common Uses of HAR Files

* Troubleshooting & Support: Technical support teams often request HAR files to diagnose issues like failed logins, broken page elements, or authentication errors without needing to access your screen directly.
* Performance Analysis: Developers use them to identify "bottlenecks" such as slow-loading images, unoptimized scripts, or high server response times.
* API Debugging: Frontend developers use them to verify if APIs are receiving the correct data (payloads) and returning expected response headers.
* Security Research: Analysts examine HAR files to detect vulnerabilities, unencrypted connections, or suspicious redirect chains.
* Offline Data Scraping: Some users export HAR files to extract structured JSON data from websites that use dynamic content.

## How to Use One

   1. Generate: In your browser's Network tab, ensure "Preserve Log" is checked. Reproduce the issue, then click the Export HAR (down arrow) icon to save the file.
   2. Analyze: You can view a HAR file by simply dragging and dropping it back into any browser's Network tab. Alternatively, you can use the [HAR Analyzer - Google Toolbox](https://toolbox.googleapps.com/apps/har_analyzer/) for a detailed breakdown or other viewers like the [Jam.dev HAR Viewer](https://jam.dev/utilities/har-file-viewer).
   3. Specific Platforms: Some guides provide tailored instructions, such as [NASA ADS Troubleshooting](https://ui.adsabs.harvard.edu/help/troubleshooting/how-to-export-har-file) for science applications or [IBM Kubecost](https://www.ibm.com/docs/en/kubecost/self-hosted/1.x?topic=capture-har-file) for cloud infrastructure.

## ⚠️ Security Warning
HAR files contain sensitive data, including your cookies, passwords, and session tokens. If you share an unredacted HAR file, someone could potentially impersonate your account. Always use a redaction tool or manually remove personal details before sharing.

To prevent sensitive data from being captured or shared in a HAR file, you can use built-in browser features, specialized "scrubbing" tools, or manual redaction. 
## 1. Browser Sanitization Features
Modern browsers have begun adding "Sanitized" export options to help protect users. 

* Google Chrome: Starting with version 130, you can choose "Export HAR (sanitized)..." to automatically strip common sensitive headers and cookies. If you don't see this, check your Settings > Preferences > Network and ensure "Allow to generate HAR with sensitive data" is unchecked.
* Microsoft Edge: Similar to Chrome, Edge offers an "Export HAR (sanitized)..." button in the Network tab's action bar.
* Incognito/Private Mode: Always record HAR files in a private window. This prevents your personal browser extensions and pre-existing session cookies from being included in the log. 

## 2. Using Sanitization Tools
If you have already generated a full HAR file, use a "sanitizer" to clean it before sharing it with support teams. 

* Cloudflare HAR Sanitizer: The [HAR Sanitizer](https://har-sanitizer.pages.dev/) by [The Cloudflare Blog](https://blog.cloudflare.com/introducing-har-sanitizer-secure-har-sharing/) allows you to upload a file and strip out session cookies or JSON Web Tokens (JWT) using client-side logic so the data never leaves your computer.
* Google Toolbox: You can review the contents of your file using the [HAR Analyzer](https://toolbox.googleapps.com/apps/har_analyzer/) provided by Google Toolbox to see exactly what information is being shared.
* Automated Redaction: Platforms like [Atlassian Community](https://community.atlassian.com/forums/App-Central-discussions/Security-knowledge-sharing-How-to-de-risk-HAR-files-with-open/td-p/2580414) suggest using open-source tools like har-cleaner to programmatically scrub data. 

## 3. Manual Redaction
Since HAR files are just text-based JSON documents, you can edit them yourself:

   1. Open the .har file in a text editor (like VS Code or Notepad++).
   2. Use the "Find" feature to search for keywords like password, token, authorization, or cookie.
   3. Replace the sensitive values with a placeholder like "REDACTED".
   4. Advanced users can use the jq command-line tool, such as jq 'del(.. | .request?.cookies?)' file.har, to delete all cookies instantly.

## 4. Secure Sharing Practices

* Encrypt at Rest: Never send HAR files as plaintext email attachments. Use password-protected ZIP files or encrypted services.
* Minimize Recording: Only record the specific actions needed to reproduce the bug to keep the log as small and clean as possible.