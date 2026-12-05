# costed.tech

The website for the Costed app, made to be published with GitHub Pages.

These files are generated from the app's repository by `Tools/make_website.py`.
The Privacy Policy page is made word for word from `Legal/privacy-policy.md`.
If the policy changes, change that file and run the script again rather than
editing `privacy/index.html` by hand.

The site loads nothing from other websites: no fonts, scripts, analytics or cookies.

## Pages

- `/` the home page
- `/privacy/` the Privacy Policy (the app and the App Store listing link here)
- `/support/` support contact and common questions (use as the App Store Support URL)

## Publishing on GitHub Pages

1. On github.com, create a new public repository, for example `costed-website`.
2. Upload everything in this folder, including the hidden `.nojekyll` file
   (on a Mac, press Cmd+Shift+. in Finder to show hidden files), or push it with git:

       cd ~/Desktop/costed-website
       git init -b main
       git add -A
       git commit -m "Website"
       git remote add origin https://github.com/YOUR-USERNAME/costed-website.git
       git push -u origin main

3. In the repository: Settings, Pages. Source: "Deploy from a branch", branch `main`, folder `/ (root)`.
4. Custom domain: `costed.tech` (the `CNAME` file already says this). Tick "Enforce HTTPS" once it is offered.
5. At your domain registrar, add these DNS records for `costed.tech`:

   | Type | Name | Value |
   |---|---|---|
   | A | @ | 185.199.108.153 |
   | A | @ | 185.199.109.153 |
   | A | @ | 185.199.110.153 |
   | A | @ | 185.199.111.153 |
   | CNAME | www | YOUR-USERNAME.github.io |

   Check these against GitHub's current guide ("Managing a custom domain for your GitHub Pages site") before adding them.
6. DNS can take up to a day. Then open https://costed.tech/privacy/ and https://costed.tech/support/ to check.

## Email

The site and the app show support@costed.tech. GitHub Pages does not handle email;
it comes from the MX records at the domain registrar. When changing DNS for GitHub
Pages, leave the MX and TXT (SPF) records alone.

## The App Store link

The download buttons search the UK App Store for "Costed: Invoices & Estimates".
To open the app's own page instead (and show Apple's Smart App Banner in Safari on iPhone),
set `APP_STORE_ID` at the top of `Tools/make_website.py` to the app's Apple ID from
App Store Connect (App Information) and run the script again.

The badge is Apple's official artwork (`Tools/website/app-store-badge.svg`), used unchanged
as the App Store marketing guidelines require.
