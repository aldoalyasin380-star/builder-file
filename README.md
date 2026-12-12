# ServerBuilder (repo workflow untuk bot)

1. Upload folder `.github/` ini ke repo GitHub kamu (branch `main`).
2. Repo > Settings > Actions > General > Workflow permissions: pilih **Read and write permissions**.
3. Buat token (classic) scope `repo` + `workflow`, isi ke bot:
   `GITHUB_TOKEN=ghp_xxx GITHUB_REPO=usernamu/nama-repo node index.js`

Workflow:
- `build.yml`   : inputs `zip_url`, `tag`, `build_type` (release/debug) -> artifact `apk-build`
- `web2apk.yml` : inputs `web_url`, `app_name`, `icon_url` -> artifact `apk-build`
