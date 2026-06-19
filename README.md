# Unilever Case Analysis — MIS Comprehensive Exam

A single-page website presenting a five-part graduate analysis of Unilever's
consolidation of more than 250 ERP systems onto one global SAP HANA platform.

**Author:** Santos H. Arroyo Claudio

## Contents

The site is organized by the five exam parts, each with its own reference list:

1. **Management Information Systems** — industry structure, Porter's forces, value chain, recommended systems, and management/organization/technology issues.
2. **Systems Analysis & Design** — use case diagram, two activity diagrams, methodology, scope, and risk.
3. **Advanced Database Management** — business rules, a 24-entity Crow's Foot ERD, and the hybrid database solution.
4. **Telecommunications & Networking** — network proposal and security, LAN/WAN/MAN maps, and a gap analysis.
5. **Information Ethics** — ethical considerations, the central issue, and a five-step analysis of a data breach.

## How it is built

The entire site is one self-contained `index.html` file. All seven diagrams are
embedded directly in the file, so there are no external assets to manage and no
broken paths after deployment.

## Deploying with GitHub Pages

1. Push `index.html` to the repository (root of the `main` branch).
2. In the repository, open **Settings → Pages**.
3. Under **Build and deployment**, set **Source** to **Deploy from a branch**.
4. Choose the `main` branch and the `/ (root)` folder, then **Save**.
5. Wait about a minute. The site goes live at
   `https://<your-username>.github.io/<repository-name>/`.

## Local preview

Open `index.html` in any modern web browser.
