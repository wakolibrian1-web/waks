# Site Map — ServiceHub

This document shows the page relationships for the ServiceHub website.

**Pages (links):**
- **Home:** [INDEX.html](INDEX.html)
- **Services:** [services.html](services.html)
- **Contact:** [contact.html](contact.html)
- **Styles / Assets:** [styles.css](styles.css)

**Mermaid diagram (page relationships):**

```mermaid
flowchart LR
  Home["Home\nINDEX.html"]
  Services["Services\nservices.html"]
  Contact["Contact\ncontact.html"]
  Styles["Styles\nstyles.css"]

  Home --> Services
  Home --> Contact
  Home --> Styles
  Services --> Styles
  Contact --> Styles
```

Notes:
- The header, navigation, and footer are shared across pages; they link back to `INDEX.html` and to `services.html` / `contact.html`.
- `styles.css` is a global stylesheet used by all pages to ensure consistent layout and branding.

If you want, I can expand this with secondary pages (e.g., request forms, confirmation pages), add URLs, and include a downloadable PNG of the diagram.