# vCommunity Observability & Ask Website

A simple website introducing vCommunity Observability and vCommunity Ask, with a VMware VCF Operations–inspired dark theme, project screenshots, GitHub links, and step-by-step setup guides.

**[Visit the website](https://vcommunity-observability.dale17h.chatgpt.site/)**

The hosted website currently requires ChatGPT sign-in.

## About the project

- **Observability** collects vCenter and VCF Operations data for local dashboards, inventory, health checks, and exports.
- **Ask** uses local Ollama or LM Studio models to answer questions from selected documents and spreadsheets.
- **MCP and Salt** connect Ask to tools for querying lab systems, inspecting Salt minions and guest health, and reviewing configuration drift.
- **Setup guides** cover running the apps on your computer and connecting MCP tools, including draw.io.

The applications are development prototypes intended for lab and evaluation use.

[Application source code and documentation](https://github.com/dalehassinger/vCommunity-Observability)

## Preview the website locally

Install Git and Python 3, then run the following commands.

```sh
git clone https://github.com/dalehassinger/vCommunity-Observability-Website.git
cd vCommunity-Observability-Website
python3 -m http.server 4173 --bind 127.0.0.1
```

On Windows, use `python` in place of `python3`.

Open [http://localhost:4173](http://localhost:4173). Press `Ctrl+C` in the terminal to stop the server.

## Website files

- `index.html` contains the page content.
- `styles.css` defines the dark theme and responsive layout.
- `site.js` handles screenshot enlargement, shell selection, and copy buttons.
- `assets/` contains the project screenshots and site icon.

The website uses plain HTML, CSS, and JavaScript and can be served directly from this repository.
