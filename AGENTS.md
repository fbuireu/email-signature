# AGENTS.md

Agent-facing guide for **email-signature**. See [GLOSSARY.md](./GLOSSARY.md) for the domain vocabulary
(Signature, Published Path, Supersession, Sent Mail…) and do not duplicate it here.
[ARCHITECTURE.md](./ARCHITECTURE.md) is the big picture: the two products, the delivery path, the checks and
merges, and the ADR index. How the Signature is installed in a mail client is in the
[README](./README.md#using-the-signature).

Reviewing a diff: [CODING_STANDARDS.md](./CODING_STANDARDS.md).

## What this is

Two products in one repository ([ADR 0003](./docs/adr/0003-the-signature-and-its-assets-share-one-repository.md)):
[`index.html`](./index.html), an HTML email signature pasted into a mail client, and `assets/`, a set of public URLs served
by GitHub raw that every already-sent email still fetches from.

**The second product is the one that can be damaged.** Nothing about it fails loudly, and nothing in CI can
see the inboxes that would break.

There is nothing to install, build or run ([ADR 0005](./docs/adr/0005-no-build-step.md)). A change that does not
affect rendering is checked by opening `index.html`.

## The one rule that matters

**A push to `main` is an irreversible publication.** GitHub raw serves the branch directly
([ADR 0001](./docs/adr/0001-github-raw-serves-the-assets.md)), so there is no deploy step between committing
and publishing, and reverting does not unpublish: the URL was live in between.

From that follows the rule that governs `assets/`
([ADR 0002](./docs/adr/0002-published-asset-paths-are-immutable.md)):

> A path under `assets/` that has ever been pushed to `main` is **never repointed at different bytes**, and
> a path the Signature no longer quotes is **deleted**.

Change an image by *adding* a new path, updating `index.html` to reference it, and deleting the old file in
the same commit. Sent Mail that quoted the old path loses that icon, and that is accepted; what is not is
different bytes at a path some mail already shows, which no search, no test and no CI check would catch,
because the callers are not in this repository. The Preview, `assets/images/output/index.png`, is the one
exception: no Signature quotes it, so it is replaced in place.

## Writing the markup

`index.html` is written to the capability floor of Outlook on Windows
([ADR 0004](./docs/adr/0004-email-clients-dictate-the-markup.md)). Read that ADR before editing the markup.
Judge a change that affects rendering in a **Mail Client**, never in a browser: Chrome renders markup that Outlook
mangles. Sending the test email is the maintainer's step, so hand the change over for it rather than report it as
checked.

## Conventions

- **Conventional commits**, on the pull request title that a squash merge commits, linted by
  [`commit-message.yml`](./.github/workflows/commit-message.yml). Commits and pull requests carry the author's name
  alone: no `Co-Authored-By` or `Claude-Session` trailer, and no "Generated with Claude Code" line in a pull request
  body, which the squash merge copies into `main`.

## Maintenance contract

These documents are not generated. When you change code, update the docs **in the same commit**: a follow-up commit
is a promise, not a fix.

| If you change | Update |
| --- | --- |
| Anything visual in `index.html` | Regenerate [`assets/images/output/index.png`](./assets/images/output/index.png) and commit it in the same change |
| An icon | Add a new Published Path and delete the old one; never edit the old one's bytes |
| A link target | Check whether the host belongs in [`.lycheeignore`](./.lycheeignore), and say why in the commit |
| What a domain word means, or introduce a new one | [`GLOSSARY.md`](./GLOSSARY.md): the glossary, vocabulary only |
| A rule about how code is written: the markup, the assets, the workflows | [`CODING_STANDARDS.md`](./CODING_STANDARDS.md) |
| The delivery path, the workflows, or the file structure | [`ARCHITECTURE.md`](./ARCHITECTURE.md) |
| A behaviour a doc states as an invariant or a gotcha | that bullet, or delete it if it stopped being true |
| A decision an ADR records | that ADR: amend it, or supersede it with a new one and say so in both `## Status` blocks |

A new ADR starts as a copy of [ADR 0000](./docs/adr/0000-adr-template.md), the template, which says when a
decision earns one and where to link it from.

## Gotchas

- **Deleting an unused asset breaks it in Sent Mail, and that is the accepted cost.** `assets/images/png/` holds
  exactly the icons `index.html` references, so a file nothing references is removed, but an email that
  quoted it shows a broken image from then on ([ADR 0002](./docs/adr/0002-published-asset-paths-are-immutable.md)).
- **Two URL forms are in use, both published, so neither is rewritten.** The social icons and the GitHub link's use
  `github.com/…/blob/main/…?raw=true`, which reaches the bytes only by redirect; the phone and website icons use
  `raw.githubusercontent.com/…` ([ADR 0001](./docs/adr/0001-github-raw-serves-the-assets.md)). The form a new
  reference takes is in [CODING_STANDARDS.md](./CODING_STANDARDS.md).
- **The Preview is a hand-taken screenshot.** Nothing checks that it matches the Signature, and a stale one
  misrepresents the product on the README with no failing check anywhere.
- **Some hosts are never link-checked.** Reddit, Medium, Unsplash and LinkedIn are in `.lycheeignore` because they
  defend against bots and answer CI with `403` or another `4xx`, not because the links are broken. If one of those
  dies for real, nothing notices.
- **This repository's own assets are checked only in the direct form.** `.lycheeignore` also names the
  `github.com/fbuireu/email-signature/blob/main/assets/` URLs, because github.com answers a burst of them
  with `503` and fails a run with nothing broken. A renamed or deleted file behind a `blob` URL is caught only by
  review, against [ADR 0002](./docs/adr/0002-published-asset-paths-are-immutable.md).
- **Dependabot opens no pull requests here.** Its security updates are off in the repository settings and there is no
  `.github/dependabot.yml`; only its alerts stay on, which Renovate reads to open the security updates. Renovate
  needs no credential to merge: the `main` ruleset requires no approval, only the checks.
- **One dead link anywhere blocks every pull request.** `Link Checker` is a required check and reads the whole tree,
  so Renovate's automerge stalls too until the link is fixed or its host goes into `.lycheeignore`
  ([ARCHITECTURE.md](./ARCHITECTURE.md) §5).
- **In [`link-checker.yml`](./.github/workflows/link-checker.yml), two paths must agree and nothing checks that
  they do.** lychee's `output` and the *Create Issue From File* step's `content-filepath` both name
  `./reports/link-checker-output.md`, and lychee's own default is `lychee/out.md`. A mismatch fails issue creation
  silently, because that step runs only when a link is already broken, and never on a pull request.

## Repository identity is part of the contract

Owner, repository name, default branch and public visibility all appear inside the published URLs. Renaming
the repository, transferring it, changing the default branch away from `main`, or making it private each
break every already-sent email exactly as deleting a file would. Archiving is safe: archived repositories
still serve raw. Deleting is not.
