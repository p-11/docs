# Strongpoint documentation

This repository holds the user documentation for [Strongpoint](https://strongpoint.projecteleven.com), the custody platform from Project Eleven. The site is built with [Mintlify](https://mintlify.com).

## Preview locally

You need Node.js 20 or later.

1. Install the Mintlify CLI.

   ```bash
   npm i -g mint
   ```

2. Run the dev server from the repository root, where `docs.json` lives.

   ```bash
   mint dev
   ```

3. Open `http://localhost:3000`.

Before you open a pull request, check for broken links.

```bash
mint broken-links
```

## Repository layout

| Path | Contents |
| --- | --- |
| `docs.json` | Site configuration, sidebar navigation and redirects |
| `index.mdx`, `getting-started/` | Overview and basics |
| `onboarding.mdx`, `onboarding/` | Accepting an invite, enrolling an iPhone and logging in |
| `portfolio/` | Accounts, wallets, sending and receiving funds |
| `address-book/` | Saved addresses and send restrictions |
| `peak/` | PEAK root keys, backup keys and recovery |
| `kms/` | Key management and signing |
| `policies-and-approvals/` | Policies and approval requests |
| `audit/` | Audit trail and exports |
| `organisation/` | Members, roles and devices |
| `images/` | Screenshots, grouped by section |
| `logo/`, `favicon.svg` | Brand assets |

## Contributing

1. Create a branch from `main`. Use one branch and one pull request per section.
2. Write pages as MDX files with YAML frontmatter. Add every new page to `docs.json`, or it won't appear in the sidebar.
3. When you move or delete a page, add a redirect in `docs.json` so old links keep working.
4. Sign your commits.
5. Open a pull request against `main` and ask for a review.

The Strongpoint product code is the source of truth. Check button labels, limits and behavior against it before you document them.

## Publishing

The Mintlify GitHub app deploys `main` to production. A merged pull request goes live within a few minutes. Don't push to `main` directly.

## Support

Questions about the product go to [support@projecteleven.com](mailto:support@projecteleven.com).
