# capsideo.github.io

Website of the [Capsideo hub](https://github.com/capsideo/hub), served at
<https://capsideo.github.io/>.

This repository holds no content. The `site` workflow
([.github/workflows/site.yaml](.github/workflows/site.yaml)) builds the website from the public
capsideo/hub repository with `capsideo site`, using the engine version pinned in the hub, and
deploys it to GitHub Pages (source: GitHub Actions). It checks for changes every hour and needs no
credential. To change the website, change the hub or the
[engine](https://github.com/capsideo/capsideo); to publish at once:

```bash
gh workflow run site.yaml -R capsideo/capsideo.github.io
```
