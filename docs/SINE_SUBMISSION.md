# Sine marketplace submission

> [!WARNING]
> **Withdrawn / Archived:** This project has been discontinued because recent
> Zen Browser updates introduced similar built-in functionality. The pending
> Sine Store submission ([`#1232`](https://github.com/sineorg/store/pull/1232))
> was withdrawn on **2026-12-18** and this repository is archived.

The package supports repository installation. Listing it in Sine's marketplace
requires a separate review by the store maintainers.

## Package

- Package: **Floating Domain Bar v0.20.7**, for Zen.
- Repository: https://github.com/Efeblk/floating-domain-bar
- Preview: [overview GIF](media/demo.gif), [screenshots and short demos](media/README.md).
- Captures: real Zen **1.22.2b** browser UI on Windows with local demo pages.
  GIF timing is edited; macOS and Linux are not yet validated.
- Captures predate the Zen 1.23 window-control fix in v0.20.5; the header
  layout they show is unchanged.

## Submission status

Submitted on **2026-09-22** as store issue
[#1231](https://github.com/sineorg/store/issues/1231), which the store's
automation closed after opening PR
[#1232](https://github.com/sineorg/store/pull/1232). As of **2026-10-17** that
PR was open and unreviewed, with conflicts in `marketplace.json`. On
**2026-10-22** maintainer CosmoCreeper approved the concept and asked for the
AI usage status in the metadata; `"ai": "yes"` was added to `theme.json` on
**2026-11-18**. On **2026-12-18**, the submission was withdrawn and closure of
PR [#1232](https://github.com/sineorg/store/pull/1232) was requested because
recent Zen Browser updates added similar built-in behavior and this project is
archived.

The PR snapshots v0.20.4. Once listed, the store's update workflow pulls the
current `theme.json` from `homepage`, so later releases need no new
submission.

## Publish and verify

1. Run the checks in README.md and perform live Zen validation.
2. Commit and push the package to the public repository's `main` branch.
3. Confirm the published [theme.json](https://github.com/Efeblk/floating-domain-bar/blob/main/theme.json)
   contains the intended version, `homepage`, `readme`, stylesheet and script.
4. Install from `https://github.com/Efeblk/floating-domain-bar` in a test Zen
   profile with Sine, allowing off-store JavaScript mods. Restart and verify
   the address bar, URL editing, Split View and uninstall behavior.
5. Check the [store issues](https://github.com/sineorg/store/issues?q=floating-domain-bar)
   and [pull requests](https://github.com/sineorg/store/pulls?q=floating-domain-bar)
   for an existing submission before opening another.

## Submit

Open the [prefilled Add Theme form](https://github.com/sineorg/store/issues/new?template=add-theme.yml&title=%5Badd-theme%5D%3A%20Floating%20Domain%20Bar&homepage=https%3A%2F%2Fgithub.com%2FEfeblk%2Ffloating-domain-bar).
Check the repository URL and submit it. The form uses:

- Title: `[add-theme]: Floating Domain Bar`
- Theme Homepage: `https://github.com/Efeblk/floating-domain-bar`

The store's automation creates a pull request for review. An automatically
closed submission issue does not itself mean the mod is listed; check the
linked pull request and marketplace entry. Do not advertise marketplace
installation until the entry is available.

## Package contract

- Keep `id` stable so existing installations retain their identity.
- Keep `homepage` pointing to the public source repository: the store's
  updater uses it to fetch metadata and package content.
- Ship the CSS and JavaScript paths registered in `theme.json` at the
  repository root. There is no build step.
- Restrict the mod to Zen with `fork: ["zen"]`; the script uses Zen internals.
- Keep `ai: "yes"`; the store requires the AI usage status.
- Bump `version`, `updatedAt`, and CHANGELOG.md together when publishing updates.
  Sine installs an update only when `updatedAt` is strictly later than the
  installed copy's; it ignores `version` and release tags. Use a full UTC
  timestamp (`2026-10-17T13:55:00Z`) so same-day releases reach users.
- Include only actual screenshots if adding a store preview; automated tests
  do not establish visual compatibility on untested platforms.

Requirements checked against the official
[submission form](https://github.com/sineorg/store/blob/main/.github/ISSUE_TEMPLATE/add-theme.yml),
[submission workflow](https://github.com/sineorg/store/blob/main/.github/workflows/add-theme.yml),
and [update workflow](https://github.com/sineorg/store/blob/main/.github/workflows/update-marketplace.yml)
on 2026-09-07.
