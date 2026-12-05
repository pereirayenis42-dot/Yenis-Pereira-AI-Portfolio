# Vision Transformers and Vision-Language Model Reliability

**Yenis Pereira | ITAI 1378 — Computer Vision and AI | Lab 08**

## Problem statement
Evaluate how a small pretrained vision-language model handles visual questions, accessibility descriptions, chart reading, misleading prompts, and parking occupancy counting. Determine whether it is reliable enough for an applied dealership monitoring scenario.

## Approach
Use HuggingFaceTB/SmolVLM-500M-Instruct with a reusable image-question helper in Google Colab. Compare 48- and 96-pixel patch grids on a 384 × 384 image; change prompts without retraining the model; compare answers against known values. For the independent audit, generate three synthetic parking images with zero, one, and two occupied spaces and test three equivalent prompts per image. The bonus experiment generates a synthetic receipt with known prices.

## Results
| Task | Recorded outcome |
|---|---:|
| Chart interpretation | 3/4 correct (75%) |
| Misleading prompt rejection | 3/4 rejected (75%) |
| Parking occupancy audit | 3/9 correct (33.3%) |
| Bonus receipt reading | 2/2 correct (100%) |

These are small task-specific tests, not general model benchmarks. The model incorrectly reported an April-to-May sales increase and invented a coffee mug brand when asked about the sales chart. It also reported three occupied spaces in an empty synthetic lot under one prompt.

![Parking audit scenes](results/parking-audit-scenes.png)

See [parking predictions](results/parking-audit.csv), [evaluation summary](results/evaluation-summary.csv), [sales chart](results/sales-chart.png), and [receipt](results/synthetic-receipt.png).

## Key findings
Prompt wording affects consistency. Concise accessibility prompts reduce verbosity but still require review. Known ground truth helps reveal plausible but incorrect answers. The parking audit does not support deployment of this model for occupancy monitoring; specialized detection such as YOLO11 merits further testing on real photographs. No direct head-to-head comparison was performed here.

## Technologies and dependencies
Python, PyTorch, Hugging Face Transformers, Accelerate, Pillow, Matplotlib, Google Colab. The original recorded runtime used a Tesla T4 GPU; CPU fallback is provided. Exact package versions were not recorded.

## Data and attribution
- Sample cat image: [Hugging Face documentation images](https://huggingface.co/datasets/huggingface/documentation-images/resolve/main/diffusers/cat.png), downloaded by the notebook.
- Uploaded patch-grid image: `IMG_2306.jpeg`; uploaded second image: `pug-dog-isolated-white-background_2829-11416.avif`. Original standalone files and verified license/source information were not supplied. Confirm publication rights and privacy before making the notebook or extracted images public.
- Synthetic sales chart, parking scenes and receipt are generated in notebook code with known ground truth; no external dataset archive is required.
- [Model](https://huggingface.co/HuggingFaceTB/SmolVLM-500M-Instruct).
- Original instructional lab authored by Patricia McManus, with Claude (Anthropic) credited as collaborator in the notebook. Student responses and independent experiments by Yenis Pereira. Confirm permission to publish the instructional material publicly.

## How to run
1. Open `L08_Pereira_Yenis_ITAI1378.ipynb` in Google Colab.
2. Select a GPU runtime if available; run setup to install Transformers and Accelerate and download model weights (internet required).
3. Run cells in order; supply the two uploaded images when prompted, or authorized alternatives (results may differ).
4. Review generated charts, model responses and ground-truth comparisons.

The original notebook and saved outputs are preserved; it has not been rerun for this portfolio package. The results folder contains extracted saved plots and CSV summaries transcribed from the recorded outputs.
