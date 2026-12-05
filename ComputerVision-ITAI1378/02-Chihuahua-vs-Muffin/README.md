# Chihuahua vs. Muffin — Image Classification

**Yenis Pereira | ITAI 1378 — Computer Vision and AI**

## Problem statement
Distinguish visually similar images of chihuahuas and muffins using a binary image classifier.

## Approach
The workshop uses PyTorch and a fully connected neural network (MySkynet), with linear layers of 128, 64, 32 and 2 units. RGB images are resized to 224 × 224, converted to tensors and normalized. Training uses SGD (learning rate 0.1), cross-entropy loss, batch size 8 and three epochs.

## Dataset
The [original workshop repository](https://github.com/patitimoner/workshop-chihuahua-vs-muffin) provides 120 training and 30 validation images, organized by class in `data/train` and `data/validation`. The notebook clones the source repository; the dataset is not redistributed here.

## Results
| Epoch | Training accuracy | Validation accuracy |
|---|---:|---:|
| 1 | 68.33% | 83.33% |
| 2 | 90.00% | 86.67% |
| 3 | 90.83% | 83.33% |

![Accuracy](results/accuracy.png)

![Loss](results/loss.png)

[Validation predictions](results/validation-predictions.png) · [Training history](results/training-history.csv)

## Key findings and limitations
Training performance improved while validation accuracy peaked in epoch 2. The small validation set limits generalization claims. This model is fully connected, not a CNN. A future experiment could compare convolutional architectures and use raw logits with CrossEntropyLoss instead of the original output ReLU and softmax.

## Technologies
Python, PyTorch, torchvision, Pillow, Matplotlib, tqdm, Google Colab.

## How to run
Open `Chihuahua_vs_Muffin.ipynb` in Google Colab. Run the setup cell to clone the original workshop and access its data, then execute the tutorial cells sequentially. Install missing dependencies with `pip install torch torchvision pillow matplotlib tqdm` if needed. Saved outputs are from the original run; the revised setup has not been execution-tested. Results may vary.

## Attribution
Adapted from the [Chihuahua vs. Muffin workshop](https://github.com/patitimoner/workshop-chihuahua-vs-muffin), credited in the notebook to Jing Zhao, Dylan Wang, Jason Do, Jason Jiang and Andrew Jong, with original inspiration/code credited to DeepSense.ai. The notebook preserves workshop attribution and recorded experimental outputs. This is coursework based on a guided tutorial, not an independently authored architecture.
