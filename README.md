# local-traffic models

Detection models for [local-traffic edge](https://github.com/local-traffic/edge) that nobody else publishes in the
format the app needs, so a Raspberry Pi downloads them instead of converting them itself.

The model files are attached to the [releases](https://github.com/local-traffic/models/releases), not kept in git.
Get them with the script of the edge app, it also checks their SHA-256:

```bash
python scripts/download_models.py yolov8n-ncnn
```

Models that are published by their authors (YOLOv8 `.pt`, RF-DETR, Hailo `.hef`) are not here; the script downloads
them from there. The list of all models with their addresses is
[`backend/detectors/model_catalog.py`](https://github.com/local-traffic/edge/blob/main/backend/detectors/model_catalog.py).

## Models

| File | Model | Format | Input | Classes | Since |
|---|---|---|---|---|---|
| `yolov8n_ncnn_model.zip` | YOLOv8n | NCNN | 640x640 | 80 COCO classes | v1 |

Checksums are in [SHA256SUMS](SHA256SUMS).

### yolov8n_ncnn_model.zip

- **Source:** `yolov8n.pt` by [Ultralytics](https://github.com/ultralytics/ultralytics), trained on COCO, from
  [their v8.3.0 assets](https://github.com/ultralytics/assets/releases/download/v8.3.0/yolov8n.pt). Not retrained or
  changed here, only converted.
- **Converted** on 2025-12-13 with Ultralytics 8.3.235, image size 640, batch 1, no half precision:

  ```bash
  pip install ultralytics==8.3.235 ncnn
  yolo export model=yolov8n.pt format=ncnn imgsz=640      # creates yolov8n_ncnn_model/
  ```

- **Packed:** the folder with `model.ncnn.param`, `model.ncnn.bin` and `metadata.yaml` (class names, export settings):

  ```bash
  rm -rf yolov8n_ncnn_model/__pycache__ yolov8n_ncnn_model/model_ncnn.py
  python3 -m zipfile -c release/yolov8n_ncnn_model.zip yolov8n_ncnn_model/
  ```

A new export gives an equivalent model, but not the same bytes and checksum.

## Publishing a release

1. Put the new files into `release/` (gitignored) and describe their source and creation above.
2. `(cd release && sha256sum *) > SHA256SUMS`, commit, push.
3. Attach the files to a new release:

   ```bash
   gh release create v1 release/* --title v1 --notes "YOLOv8n for NCNN"
   ```

   On the GitHub web page: Releases → Draft a new release → tag `v1` → drop the files of `release/` there.
4. Put the address and the checksum into `MODEL_DOWNLOADS` in `model_catalog.py` of edge.

Never replace a file of an existing release: edge versions in use expect its checksum. Make a new release instead.

## License

YOLOv8 and models made from it are licensed under [AGPL-3.0](LICENSE) by Ultralytics.
