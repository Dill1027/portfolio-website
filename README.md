<div align="center">

# Prabhath_Dill · Personal Portfolio

**IT Executive · Full-Stack Web Developer · IT Support**

A personal portfolio showcasing practical business applications, professional experience, and research in interactive learning.

[Visit Portfolio](https://prabhath-dilshan-abeysinghe.netlify.app/) · [LinkedIn](https://linkedin.com/in/prabhath-dilshan-abeysinghe) · [GitHub](https://github.com/Dill1027)

**HTML5 · CSS3 · Vanilla JavaScript · Netlify**

</div>

---

## Overview

This repository contains the source for Prabhath Dilshan Abeysinghe’s portfolio. It brings together IT support experience, full-stack development projects, education, technical skills, and the Smart Learn undergraduate research contribution.

The website uses a buildless static architecture: HTML supplies the content, CSS handles the visual system, and JavaScript adds navigation, theme preferences, project filtering, and contact-form interactions. There is no package installation or compilation step.

## Features

| Area | What it includes |
| --- | --- |
| Professional profile | Introduction, experience and education timeline, skills, training, and achievements |
| Project showcase | Industry and academic project cards, screenshots, repository links, and available live demos |
| Project filtering | Category buttons with accessible result counts |
| Featured research | Smart Learn Dyscalculia Intervention Module, contribution details, and screenshot gallery |
| CV downloads | Updated PDF available from the hero and footer |
| Themes | Light and dark appearance with a saved browser preference |
| Responsive navigation | Mobile menu, section navigation, and active-section indicators |
| Contact form | Client-side validation, submission status, timeout handling, and confirmation dialog |
| Accessibility | Skip link, semantic landmarks, labelled controls, keyboard menu handling, and live status messages |
| Social previews | Page metadata, Open Graph, and Twitter card tags |

## Featured work

- **Smart Learn — Dyscalculia Intervention Module:** interactive numeracy activities for Sinhala-speaking children aged 6–8, with progress tracking and rewards. The research contribution also includes work on CNN-based handwritten digit recognition.
- **Online Vehicle Management System:** an industry application for company vehicle information and workflows.
- **Solar Service Reminder System:** scheduling and reminders for solar service activities.
- **Tender Management & Reminder System:** tender organization and deadline tracking.
- **Academic and mobile projects:** Academic Scheduler, To-Do App, Dry Craft, Apparel Manufacturing Web App, and Android Calculator.

The portfolio presents these applications; their application code lives in the linked project repositories. Some live demos require sign-in.

## Technology and architecture

| Layer | Implementation |
| --- | --- |
| Content | Semantic HTML in `index.html` |
| Styling | CSS custom properties, responsive layouts, and light/dark themes |
| Interaction | Browser-native JavaScript APIs |
| Icons | Locally hosted Font Awesome and technology SVG assets |
| Typography | Inter, loaded from Google Fonts |
| Contact delivery | FormSubmit, called from the browser |
| Hosting | Netlify |
| Optional CMS | Admin interface with Git Gateway configuration and Markdown content storage |
| Validation | Python standard-library integrity checker and Node.js syntax check |

The homepage is maintained directly in `index.html`. The Markdown files in `content/` are not automatically rendered into the homepage.

## Repository structure

```text
portfolio-website/
├── index.html                    # Homepage content and section markup
├── assets/
│   ├── css/styles.css            # Design system, themes, and responsive styles
│   ├── js/script.js              # Navigation, filtering, themes, and contact form
│   ├── documents/cv/             # Published PDF and retained DOCX source
│   ├── images/
│   │   ├── profile/              # Profile image
│   │   ├── projects/             # Project previews
│   │   ├── research/             # Smart Learn gallery
│   │   ├── technologies/         # Technology logos
│   │   └── uploads/              # CMS media storage
│   └── vendor/fontawesome/       # Icon styles, fonts, and license
├── admin/
│   ├── index.html                # CMS entry point
│   └── config.yml                # Backend, media, and collection configuration
├── content/                      # CMS-managed Markdown files
├── docs/                         # Setup and validation documentation
├── scripts/check_site.py         # Static-site integrity checker
├── .github/                      # Repository development guidance
└── .vscode/                      # Editor tasks
```

## Run locally

You need Git and Python 3. Node.js is only needed for the JavaScript syntax check.

```bash
git clone https://github.com/Dill1027/portfolio-website.git
cd portfolio-website
python3 -m http.server 8000
```

Open **http://localhost:8000**. Serve from the repository root so admin and media paths resolve correctly. Stop the server with `Ctrl+C`.

## Content maintenance

| Change | File or directory |
| --- | --- |
| Introduction, experience, education, and contact details | `index.html` |
| Project cards, categories, and demo links | `index.html` |
| Research descriptions and gallery markup | `index.html` |
| Page title, description, and social preview metadata | `<head>` in `index.html` |
| Colors, spacing, typography, and responsive layouts | `assets/css/styles.css` |
| Menu, theme, filters, and form behavior | `assets/js/script.js` |
| Screenshots and profile image | Corresponding directory under `assets/images/` |
| CMS collections and upload paths | `admin/config.yml` |

### Replace the CV

1. Replace `assets/documents/cv/Prabhath_Dilshan_Professional_CV.pdf` with the latest PDF.
2. Keep that filename to preserve both existing download links. If renaming it, update the hero and footer links in `index.html`.
3. Review the displayed profile, dates, project descriptions, and skills against the updated CV.
4. Check both downloads after publication.

The retained DOCX is a separate source document; replacing the published PDF does not update the DOCX.

### Add a project

1. Add a card inside the existing projects grid in `index.html`, following a nearby card’s structure.
2. Set its `data-category` to a category supported by the existing filter buttons.
3. Store its preview under `assets/images/projects/` and provide descriptive alternative text and image dimensions.
4. Add the project’s actual technologies and available repository or demo links.
5. Run the integrity check and confirm the category filter includes the card.

### Configure contact delivery

The form uses FormSubmit. Its recipient is configured in the form’s `action` URL; contact links and failure messages also contain the email address. Update those together if changing the recipient.

The destination mailbox must complete FormSubmit’s activation before email delivery works. Test with a real submission after configuration. No email password or API key is needed in the frontend.

### CMS behavior

The admin configuration uses Git Gateway on the `main` branch. Its availability depends on the hosting provider’s identity and Git Gateway setup. A local HTTP server previews the admin page but does not provide that authentication backend.

CMS edits currently write Markdown files under `content/`; they do not update the homepage automatically. Edit `index.html` for visible portfolio changes.

## Validation

Run from the repository root:

```bash
python3 scripts/check_site.py
node --check assets/js/script.js
git diff --check
```

The Python checker validates HTML nesting, unique IDs, in-page anchors, local asset references, CSS asset paths, and CMS upload configuration. Node.js checks JavaScript syntax, and Git checks whitespace errors.

Before publishing, manually review mobile navigation, both themes, project filters, CV downloads, and contact-form feedback. Automated checks do not verify visual layouts, external demo availability, CMS authentication, or email delivery.

## Deployment

The live portfolio is hosted at **[prabhath-dilshan-abeysinghe.netlify.app](https://prabhath-dilshan-abeysinghe.netlify.app/)**.

For a Netlify static deployment, use these settings:

| Setting | Value |
| --- | --- |
| Production branch | `main` |
| Base directory | Repository root |
| Build command | Leave empty |
| Publish directory | `.` |

Publish the repository root with `index.html`, `assets/`, `admin/`, and `content/`. This project does not produce a `dist/` or `build/` directory.

For the connected production repository, commit and push changes to `main` to trigger deployment. Once deployment completes, verify the changed sections and downloads on the live URL. Other static hosts can serve the same files, but the CMS backend needs separate configuration.

## Further documentation

- [GitHub and hosting setup](docs/GITHUB_SETUP.md)
- [Mobile testing guide](docs/MOBILE_TESTING.md)
- [Validation notes](docs/VALIDATION.md)

## Author and asset credits

Created and maintained by **Prabhath Dilshan Abeysinghe** in Sri Lanka.

[Portfolio](https://prabhath-dilshan-abeysinghe.netlify.app/) · [LinkedIn](https://linkedin.com/in/prabhath-dilshan-abeysinghe) · [GitHub](https://github.com/Dill1027)

Font Awesome assets retain their bundled license in `assets/vendor/fontawesome/`. Other third-party fonts and logos remain subject to their respective owners’ terms.
