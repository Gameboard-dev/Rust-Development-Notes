# Rust Development

Supplementary notes on Rust development, written as textbook-style explanations with worked examples, recommended practices, and questions and answers.

The notes are an [Obsidian](https://obsidian.md/) vault, and they are published as a website with GitHub Pages at **https://gameboard-dev.github.io/Rust-Development-Notes/**.

## Contents

- **[Semantic Versioning](Cargo/Semantic%20Versioning.md):** How version numbers and version requirements work in Cargo, how the resolver chooses versions, why `Cargo.lock` is committed, and recommended practices for depending on and publishing crates.

- **[Cargo Features](Cargo/Cargo%20Features.md):** How Cargo resolves features, why features can be compiled in without being requested, and why requested features can be compiled out on some platforms.

- **[Glossary](Glossary.md):** Definitions of the terms used across the notes. Every note links its terms to this shared file.

- **[Home page](index.md):** The landing page of the published website.

## Reading the notes

The notes use Obsidian syntax, such as `[[wikilinks]]`, links to glossary entries by block ID, and collapsible callouts. They read best in one of two ways.

- **On the website**, where every link, callout and glossary reference is rendered.

- **In Obsidian**, by cloning this repository and opening its folder as a vault.

GitHub's own file view shows the text, but it does not render wikilinks or callouts.

## How the website is built

Every push to `main` runs the workflow in `.github/workflows/deploy.yml`. The workflow uses the official [Quartz GitHub Action](https://github.com/quartz-community/action), which converts the vault into a static website with [Quartz](https://quartz.jzhao.xyz/) and publishes it to GitHub Pages.

- **The Quartz version is pinned** in the workflow, so the site builds the same way until the pin is deliberately raised.

- **The site configuration** is in `quartz.config.yaml`. It extends Quartz's defaults and records only the settings that differ.

- **Files excluded from the site** include this README, the `.obsidian` settings folder and the `.github` folder.

To publish a change, commit it and push it to `main`. The site updates once the workflow finishes, which usually takes a minute or two.

## Repository layout

```text
.
├── .github/workflows/deploy.yml   Builds and publishes the website
├── .obsidian/                     Shared Obsidian vault settings
├── Cargo/
│   ├── Cargo Features.md
│   └── Semantic Versioning.md
├── Glossary.md
├── README.md                      This file (not published on the website)
├── index.md                       Home page of the website
└── quartz.config.yaml             Website configuration
```
