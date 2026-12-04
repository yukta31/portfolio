# Yukta Batra: Portfolio

Personal portfolio website built with HTML, CSS, and JavaScript, deployed on Vercel, with Google Tag Manager and GA4 event tracking.

🌐 **Live:** [yukta-batra.vercel.app](https://yukta-batra.vercel.app)

## What's Inside
- About, Skills, Projects, Experience, Blog, Resume, and Contact sections
- 5 featured projects across data engineering, full-stack, backend, and AI/ML, with live demo and GitHub links
- 2 published technical articles on dev.to
- Resume viewer and download
- Contact form via Formspree

## Analytics: Google Tag Manager + GA4
The site is instrumented with Google Tag Manager (container `GTM-WNGDMVL3`) sending custom events to Google Analytics 4:

| Event | Fires when | Parameters |
|-------|-----------|------------|
| `resume_download` | Resume PDF is downloaded | `file_name` |
| `contact_click` | Email or LinkedIn link is clicked | `contact_method` |
| `github_click` | Any GitHub link is clicked | `link_text`, `link_url` |
| `demo_open` | A live project demo is opened | `link_text`, `link_url` |

How it works: a single click listener pushes events to the `dataLayer`, GTM reads them with Custom Event triggers and Data Layer Variables, and GA4 event tags send them to Analytics. Tested in Tag Assistant Preview and GA4 DebugView, then published as a versioned container.

## Built With
HTML · CSS · JavaScript · Google Tag Manager · Google Analytics 4 · Formspree · Vercel
