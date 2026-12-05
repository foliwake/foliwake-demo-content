# Foliwake demo content

Example content for the [Foliwake](https://foliwake.org) documentation.
It is a content-only repository: three Markdown pages and one picture in `content/`, no site code.

The guide [Connect a Git repository](https://docs.foliwake.org/guide/connect-git) adds it to the site of the
[Quickstart](https://docs.foliwake.org/guide/quickstart) as a second content source, published under `/demo`.

## What is in it

| File | Page |
| --- | --- |
| `content/index.md` | `/demo` |
| `content/getting-started.md` | `/demo/getting-started` |
| `content/writing-pages.md` | `/demo/writing-pages` |
| `content/images/flow.png` | a picture used by `index.md` |

The pages have an `id:` but no `path:` in their front matter. The source's mapping rules give the addresses:

```json
[
  { "match": "index.md", "path": "/demo" },
  { "match": "{page}.md", "path": "/demo/{page}" }
]
```

The pages use standard Markdown and the `note` block of the default `minimal` site template, so they render on a
site made with `foliwake create`. A page that uses a block says so with `authoring: blocks-v3` in its front matter. The links between the pages assume the `/demo` paths above.

To try your own changes, fork the repository and point your source at the fork.

## License

[Apache License 2.0](LICENSE).
