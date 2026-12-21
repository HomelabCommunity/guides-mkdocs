# Homelab Guides

Community-written guides for building and running a homelab: automation, Cloudflare, hardware, projects and more.

**Live:** https://docs.homelab.place

Part of [homelab.place](https://homelab.place), whose main site lives in [HomelabCommunity/homelab-dot-place](https://github.com/HomelabCommunity/homelab-dot-place).

## Contributing

Fixes, new guides and ideas are welcome. Read the [Contribution Guide](https://docs.homelab.place/community/contributing/) for the site layout and how to add a page, open an [issue](https://github.com/HomelabCommunity/guides-mkdocs/issues), or ask on [Discord](https://discord.gg/homelab).

## Working locally

Python 3.11 or newer:

```sh
python3 -m venv .venv
.venv/bin/pip install -r requirements.txt
.venv/bin/mkdocs serve            # live preview at http://127.0.0.1:8000
.venv/bin/mkdocs build --strict   # the same test pull requests must pass
```

Pages are Markdown files in [`docs/`](docs/). The menu, theme and extensions are set in [`mkdocs.yml`](mkdocs.yml).

## Branches and deploys

- **`development`**: open pull requests against this branch.
- **`main`**: the live site. It is updated by a pull request from `development`, and Cloudflare Pages deploys each merge.

Both branches only accept pull requests that pass the `build` check.

## License

Guides are [CC BY-NC-SA 4.0](LICENSE) and code samples are [MIT](LICENSE-CODE), except pages by some other authors. See [LICENSING.md](LICENSING.md).
