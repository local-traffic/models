# local-traffic models

Compiled detection models for [local-traffic edge](https://github.com/local-traffic/edge), so a Raspberry Pi downloads
them instead of converting them itself.

The model files are attached to the [releases](https://github.com/local-traffic/models/releases), not kept in git.
Get them with the script of the edge app, it also checks their SHA-256:

```bash
python scripts/download_models.py                  # what the app chooses from by the hardware
python scripts/download_models.py yolov8m-hailo    # by name, --list shows all
```

The original weights (YOLOv8 `.pt`, RF-DETR) are not here, the script downloads them from their authors. The list of all
models with their addresses is
[`backend/detectors/model_catalog.py`](https://github.com/local-traffic/edge/blob/main/backend/detectors/model_catalog.py).

## Models

All are YOLOv8 with 640x640 input and the 80 COCO classes, not retrained.

| File | Model | For | Since |
|---|---|---|---|
| `yolov8n_ncnn_model.zip` | YOLOv8n | NCNN: any Pi, on the CPU or a Vulkan GPU | v1 |
| `yolov8n_hailo8l.hef` | YOLOv8n | Hailo-8L (AI Kit, 13 TOPS AI HAT+) | v1 |
| `yolov8m_hailo8l.hef` | YOLOv8m | Hailo-8L | v1 |
| `yolov8l_hailo8l.hef` | YOLOv8l | Hailo-8L | v1 |
| `yolov8x_hailo8l.hef` | YOLOv8x | Hailo-8L | v1 |

Checksums are in [SHA256SUMS](SHA256SUMS). How to publish: [RELEASING.md](RELEASING.md).

### yolov8n_ncnn_model.zip

- **Source:** `yolov8n.pt` by [Ultralytics](https://github.com/ultralytics/ultralytics), from
  [their v8.3.0 assets](https://github.com/ultralytics/assets/releases/download/v8.3.0/yolov8n.pt).
- **Converted by us** on 2025-12-13 with Ultralytics 8.3.235, image size 640, batch 1, no half precision:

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

### yolov8{n,m,l,x}_hailo8l.hef

- **Source:** compiled by Hailo, not by us: unchanged copies from the
  [Hailo Model Zoo v2.11](https://github.com/hailo-ai/hailo_model_zoo/tree/v2.11), which took the weights from
  [Ultralytics](https://github.com/ultralytics/ultralytics). Only the chip was added to the file name. Original address:
  `https://hailo-model-zoo.s3.eu-west-2.amazonaws.com/ModelZoo/Compiled/v2.11.0/hailo8l/yolov8n.hef` (`m`, `l`, `x` alike).
- **Compiled** with Dataflow Compiler 3.27.0, for HailoRT 4.17.0. NMS is part of the model.
- **Compiling one yourself**, for example a fine-tuned model, needs an x86 Linux PC, the Hailo Dataflow Compiler (free
  registration at Hailo) and images for the calibration, see the zoo's
  [getting started](https://github.com/hailo-ai/hailo_model_zoo/blob/v2.11/docs/GETTING_STARTED.rst):

  ```bash
  hailomz compile yolov8n --hw-arch hailo8l
  ```

A `.hef` runs only on the chip it was compiled for: these are not for the Hailo-10H.

## License

The models are made from YOLOv8 by Ultralytics, licensed under [AGPL-3.0](LICENSE). The Hailo Model Zoo, where the `.hef`
files come from, is licensed under [MIT](LICENSE-HAILO).
