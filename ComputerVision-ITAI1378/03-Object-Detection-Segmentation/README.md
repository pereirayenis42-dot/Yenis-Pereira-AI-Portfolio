# Object Detection and Image Segmentation

**Student:** Yenis Pereira  
**Course:** ITAI 1378 — Computer Vision and AI  
**Assignment:** Lab 06 (2026)

## Problem Statement
Explore how pretrained computer vision models locate objects and produce pixel-level masks, comparing their outputs and practical trade-offs.

## Approach
- Run YOLO11 Nano (`yolo11n.pt`) on the Ultralytics bus sample and an urban scene.
- Compare confidence thresholds of 0.10, 0.25 and 0.70.
- Run YOLO11 instance segmentation (`yolo11n-seg.pt`) and inspect masks.
- Use YOLO detection boxes to prompt SAM 2.1 Small (`sam2.1_s.pt`) on the bus sample.
- Explore IoU, precision, recall and mAP concepts.

## Results
Recorded urban-scene predictions:

| Category | YOLO11 detection | YOLO11 segmentation |
|---|---:|---:|
| Person | 11 | 10 |
| Car | 2 | 2 |
| Traffic light | 1 | 1 |
| Handbag | 2 | 0 |
| Backpack | 0 | 2 |
| Total | 16 | 15 |

Recorded inference times for this image: 158.7 ms (detection) and 185.3 ms (segmentation). These are single-run observations, not hardware-independent benchmarks. No annotated ground truth or measured accuracy/mAP is provided.

![Detection results](results/urban-scene-detection.png)

![Segmentation results](results/urban-scene-segmentation.png)

![Comparison](results/detection-vs-segmentation.png)

## Key Findings
Bounding boxes provide approximate object locations; instance masks provide more detailed outlines. Confidence thresholds affect which predictions are retained. The two YOLO models produced different counts and accessory labels on the same urban image. SAM 2 can generate masks from box prompts without assigning semantic category labels. These observations do not establish which predictions are correct without ground truth.

## Technologies
Python, Ultralytics YOLO and SAM, PyTorch (model runtime), NumPy, Pillow, Matplotlib, Google Colab.

## Dataset and Inputs
The lab performs inference using pretrained models rather than training on a new dataset. YOLO uses COCO categories ([COCO](https://cocodataset.org/)); the full dataset is not included or required for this demonstration.

- Public sample: [Ultralytics bus image](https://ultralytics.com/images/bus.jpg).
- Additional input: `city.jpg`, originally uploaded to Colab. Its original source is not documented in the notebook and the standalone image is not supplied here. Confirm its source and permission to publish the image and derived visualizations before making this package public. If necessary, substitute a properly licensed image and rerun the relevant cells.

## How to Run
1. Open `Lab_06_Detection_and_Segmentation_2026.ipynb` in Google Colab.
2. Run the setup cell to install Ultralytics. Internet access is needed to retrieve sample imagery and model weights.
3. Upload the original authorized `city.jpg` to `/content/city.jpg`, or change `my_image` to an authorized image path or URL.
4. Run cells in order. A GPU is optional but useful for SAM inference.
5. Compare the results with the saved visualizations. New outputs may vary with software versions and hardware.

## Attribution
The original course lab credits Patricia McManus as author and Claude (Anthropic) as collaborator. This portfolio records Yenis Pereira's execution of the supplied lab, not independent authorship of the starter code. Original notebook code, instructional text, and recorded outputs are preserved. Reflection questions refer to a separate lab journal not supplied in this package.

- [Ultralytics documentation](https://docs.ultralytics.com/)
- [SAM 2 project](https://github.com/facebookresearch/sam2)
