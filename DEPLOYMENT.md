# Deployment workflow

| Branch        | Purpose                               | Netlify result                       |
|---------------|---------------------------------------|--------------------------------------|
| `main`        | Approved, published website           | Production deploy (public URL)       |
| `development` | Experimental revisions                | Nothing by default (optional branch deploy) |
| Pull request → `main` | Proposed revision for review  | Deploy Preview at a unique URL       |

## Everyday flow
1. Make changes on `development` (or a branch made from it) and push.
2. Open a pull request from `development` into `main` on GitHub.
3. Netlify posts a **Deploy Preview** link on the pull request. Review the site there.
4. When satisfied, merge the pull request. Netlify then builds `main` and publishes it
   to the existing public URL. Nothing reaches production without that merge.

## Configuration
`netlify.toml` publishes the repository root with no build command, and serves
`An_Inheritance_in_Motion_v2.html` at `/`. If the main HTML file is ever renamed,
update the `to =` line in `netlify.toml` in the same pull request.
