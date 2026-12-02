# CLAUDE.md

Project: **An Inheritance in Motion**, an interactive scholarly essay. It is a static
site (`An_Inheritance_in_Motion_v2.html`) hosted on Netlify and connected to this
GitHub repository. See `DEPLOYMENT.md` for the full workflow.

## Rules for all development work

1. **Work on a separate branch.** Never commit or push directly to `main`. Create a
   working branch from the latest `main` for every change.
2. **Use pull requests for review.** Open a pull request into `main`, or update the
   existing one, so Netlify builds a Deploy Preview.
3. **Share the preview link.** When the Deploy Preview is ready, give the owner its
   link (e.g. `https://deploy-preview-<PR number>--<site>.netlify.app`) and the PR link
   so they can review the changes. If you can't confirm the preview URL, say so and
   give the PR link, where Netlify posts it.
4. **Never merge or publish without explicit approval.** Do not merge into `main`,
   publish a Netlify deploy, re-enable auto publishing or trigger a production deploy
   unless the owner explicitly approves that specific action in the current
   conversation. Approval for one change does not cover later ones.
5. **Preserve the Netlify configuration.** Do not modify, move or remove
   `netlify.toml` (publish root `.`, no build command, rewrite of `/` to
   `An_Inheritance_in_Motion_v2.html`) unless the owner asks. If the main HTML
   file is ever renamed, update the rewrite target in the same pull request and point
   it out.

## Notes

- `main` is the approved, published website. Merging into `main` triggers a
  production build.
- Do not make design or content changes beyond what the owner asked for.
