# NERO Proxy AI

A browser-based educational HTTP text inspector with a terminal-style interface and optional bring-your-own-key AI explanations.

## v0.1 features
- Paste an HTTP request or response and parse its start line, headers, and body.
- Run basic passive header and cookie observations locally in the browser.
- Terminal commands: `help`, `sample`, `analyze`, `findings`, `assistant`, `clear`, `note`.
- Optional OpenAI-compatible chat-completions endpoint. The key is stored in sessionStorage for the current tab.

## Important limitations
This is **not** a Burp Suite replacement. It does not intercept browser traffic, act as a network proxy, crawl websites, or send test requests to targets. It only analyzes text pasted by the user. Findings are hints, not proof of vulnerabilities.

## Publish
The included GitHub Actions workflow deploys the static site to GitHub Pages on pushes to `main`. In repository Settings → Pages, select GitHub Actions if needed.

## AI setup
Enter an OpenAI-compatible chat-completions endpoint, model identifier, and your own API key in AI Assistant. The key is sent directly from your browser to that endpoint. Do not use a shared browser or commit keys to GitHub. Provider CORS settings may block browser requests.

No build step or dependencies are required.