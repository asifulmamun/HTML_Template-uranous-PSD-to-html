# T-002 Wire up the register strip and buttons
**Goal:** Inputs and buttons do something real, or are removed.
**Context:** Register strip (`index.html` L40-L44) has no `<form>`, no action, email is `type="text"`, no labels, placeholder typo "PASSSWORD". "DOWNLOAD NOW" buttons (L152, L189) and footer links (L199-L246, `href="#"`) have no target.
**Steps:** Ask the user for the sign-up backend/service and download URLs. Wrap inputs in a `<form>` posting over HTTPS, use `type="email"`, add labels and `autocomplete`. Turn buttons into links where they navigate.
**Acceptance criteria:** Form submits to a real HTTPS endpoint (or is removed); no dead buttons/links.
**Related files:** `index.html`, `css/style.css` (header input selectors L69-L100)
