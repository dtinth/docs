# Configuration

```{index} Configuration; thdocs.toml
```

Project settings live in a `thdocs.toml` file at the project root. The file uses [TOML](https://toml.io/en/) format.

## Structure

```toml
[site]
title = "My Project"
author = "Your Name"
version = "1.0.0"
```

## Options

`[site].title`
:   ```{index} title (config)
    ```

    The project title. Used as the page `<title>` prefix, the site header, and the PDF document title.

    **Required.** If missing, `thdocs build` and `thdocs dev` will fail.

`[site].author`
:   ```{index} author (config)
    ```

    The author or organization name. Used in the PDF metadata, the Sphinx `author` field, and the site footer copyright notice.

    Optional. Defaults to an empty string. When set, the footer shows `© Copyright 2026, Author Name.`; when empty, it shows `© Copyright 2026.`

`[site].version`
:   ```{index} version (config)
    ```

    The project version string. Displayed in the site header and PDF metadata.

    Optional. Defaults to an empty string. Three forms are supported:

    1. **Plain string** — used as-is:
       ```toml
       version = "2.5.0"
       ```
    2. **JSON file path** — thdocs reads the file and extracts the `"version"` field:
       ```toml
       version = "package.json"
       ```
    3. **Auto-detect** — if `version` is omitted and `package.json` exists in the project root, the `"version"` field is read automatically.

`[site].exclude`
:   ```{index} exclude (config)
    ```

    Files in the docs folder to leave out of the build, as a list of glob patterns relative to that folder. A file that matches gets no page, no web address and no place in the PDF.

    Optional. Defaults to an empty list. Use it for Markdown that lives next to the docs but isn't for readers, such as architecture decision records:

    ```toml
    exclude = ["adr/**"]
    ```

    Remove any toctree entry or link that points at an excluded page, or the build warns about it.

`[review].project`
:   ```{index} review (config); docs-review
    ```

    [docs-review](https://github.com/dtinth/docs-review) adds a **💬 Review** button to every page that lets signed-in reviewers highlight text and leave comments or suggested edits. This is the project id in docs-review's Grist document, where the comments are stored.

    Optional. Defaults to the GitHub repository, as `owner/repo`, so every project built on GitHub Actions gets the button on its pull request previews without any configuration. The project still needs a row in docs-review's Projects table before anyone can sign in.

    Each page gets a `docs-review:page` id (its document name, such as `guide/setup`), so comments follow a page between production and PR previews. Builds on GitHub Actions also record where they came from: `pr-<number>` and the PR's head commit for pull requests, `prod` and the pushed commit otherwise. The PDF never includes the widget.

`[review].enabled`
:   Set to `false` to leave the review widget out entirely.

    Optional. Defaults to `true`.

`[review].previews_only`
:   Whether the widget appears only on pull request previews (builds on GitHub Actions for a pull request), so the published site has no **💬 Review** button.

    Optional. Defaults to `true`. Set it to `false` to add the widget to every build, including the published site.

`[review].api`, `[review].script`
:   The docs-review API server and the URL of `review.js`.

    Optional. Default to `https://docs-review.dt.in.th` and `https://dtinth.github.io/docs-review/review.js`.

## Example

```toml
[site]
title = "Widget SDK"
author = "Acme Corp"
version = "2.5.0"

[review]
project = "widget-sdk"
```

## How It Works

`thdocs.toml` is the only configuration file you need. There is no `conf.py` to maintain — thdocs generates the Sphinx configuration internally based on this file's contents.

When you run `thdocs init`, a minimal `thdocs.toml` with just the `title` field is created automatically.
