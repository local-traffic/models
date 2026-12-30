# How to make a release

A release is a tag with the model files attached. Edge versions in use download from its address and expect its
checksums, so **never replace or delete a file of a published release**. A changed model is a new release.

## Once: create the repository

Create an empty **public** repository `local-traffic/models` on GitHub (the devices download without an account), then:

```bash
git remote add origin git@github.com:local-traffic/models.git
git push -u origin main
gh auth login
```

## Each release

The version is `v1`, `v2`, … The example publishes `v1`.

1. **Files.** Put the files to publish into `release/` (gitignored). Name a `.hef` with its chip: `yolov8n_hailo8l.hef`.
   Only files that are new or changed, the unchanged ones stay in their old release.
2. **Description.** Add each file to the README: source, how it was made, license. Write `release-notes/v1.md`.
3. **Checksums.** For a later release add its lines and keep the old ones.

   ```bash
   (cd release && sha256sum *) > SHA256SUMS         # v1
   (cd release && sha256sum *) >> SHA256SUMS        # later ones
   ```
4. **Commit and push**, the release tags what is on GitHub:

   ```bash
   git add -A && git commit -m "Release v1" && git push
   ```
5. **Publish:**

   ```bash
   gh release create v1 release/* --title v1 --notes-file release-notes/v1.md
   ```

   Or on the web page: Releases → Draft a new release → create the tag `v1` → paste `release-notes/v1.md` → drop the files
   of `release/` into the box → wait until all are uploaded → Publish release.
6. **Check** that the files can be downloaded without an account and are complete:

   ```bash
   (cd release && for file in *; do
       curl -sfL "https://github.com/local-traffic/models/releases/download/v1/$file" | sha256sum | cut -d' ' -f1 |
           grep -qf - ../SHA256SUMS && echo "ok   $file" || echo "FAIL $file"
   done)
   ```
7. **Use it in edge:** in `backend/detectors/model_catalog.py` put the address with the new version and the checksum into
   `MODEL_DOWNLOADS`, and a new model also into `DETECTION_MODELS`. Devices keep a model file they already have, so give a
   changed model a new file name there.
