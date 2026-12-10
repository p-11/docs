# Strongpoint documentation

This repository contains the user guides for [Strongpoint](https://strongpoint.projecteleven.com), Project Eleven's digital asset platform. The site uses [Mintlify](https://www.mintlify.com/docs).

## Find the right file

- [`docs.json`](docs.json) defines the navigation, appearance and redirects.
- [`index.mdx`](index.mdx) introduces Strongpoint and links to the guides.
- Guide pages are MDX files grouped by topic, such as `onboarding/`, `portfolio/`, `policies-and-approvals/` and `peak/`.
- `images/` contains screenshots; `logo/` contains the site logos.
- [`.mintignore`](.mintignore) lists content excluded from the published site.

Read [`AGENTS.md`](AGENTS.md) for the documentation style and project instructions before editing.

## Development

Install the [Mintlify CLI](https://www.npmjs.com/package/mint):

```
npm i -g mint
```

Run the preview from this repository's root, alongside `docs.json`:

```
mint dev
```

View your local preview at `http://localhost:3000`.

## Validate changes

Before opening a pull request, run these commands from the repository root:

```sh
mint validate
mint broken-links --check-redirects
```

`mint validate` checks the configuration and builds the documentation. `mint broken-links --check-redirects` checks internal page links and the destinations of redirects in `docs.json`. When moving a page, update its navigation entry and inbound links, and add a redirect for its old route.

## Publishing changes

Open a pull request with your documentation change. Deployment configuration belongs to the site's maintainers; contributors do not need to create another Mintlify site or install a GitHub app to propose a change.

## Need help?

### Troubleshooting

- If your dev environment isn't running: Run `mint update` to ensure you have the most recent version of the CLI.
- If a page loads as a 404: Make sure you are running in a folder with a valid `docs.json`.

### Resources
- [Mintlify documentation](https://mintlify.com/docs)
