# kachli-site

Website for the Kachli word game, served by GitHub Pages at https://kach.li/.

- `index.html`, `privacy/`, `terms/`, `legal-notice/`: English
- `de/`, `datenschutz/`, `nutzungsbedingungen/`, `impressum/`: German

Every page links to its counterpart in the other language (DE/EN in the header).

Plain HTML and one stylesheet. Push to `main` to publish: the `Deploy site` workflow fills in the contact details and deploys to GitHub Pages.

The name, postal address and email are not stored in this repo. The pages contain the tokens `%%NAME%%`, `%%STREET%%`, `%%CITY%%` and `%%EMAIL%%`, which the workflow replaces with the repository secrets `SITE_NAME`, `SITE_STREET`, `SITE_CITY` and `SITE_EMAIL`. To change them, update the secrets in Settings › Secrets and variables › Actions and re-run the workflow.
