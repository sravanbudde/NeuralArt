# NeuralArt – Neural Style Transfer

Applies the style of one image to the content of another using Adaptive Instance Normalization (AdaIN), with a Flask web interface.

**Live app:** https://neuralart-ai-uxb2.onrender.com

## Results

| Content | Style | Output |
|---|---|---|
| ![content](Demo_IO_Images/i-p/i_p%20image.jpg) | ![style 1](Demo_IO_Images/i-p/style%201.png) | ![output 1](Demo_IO_Images/o-p/o_p%20style%201.jpg) |
| ![content](Demo_IO_Images/i-p/i_p%20image.jpg) | ![style 2](Demo_IO_Images/i-p/style%202.jpg) | ![output 2](Demo_IO_Images/o-p/o_p%20style%202.jpg) |

## How It Works

1. A frozen VGG encoder extracts features from both images.
2. AdaIN shifts the content features to match the mean and standard deviation of the style features.
3. A trained decoder turns the result back into an image.

The `alpha` value controls strength: 0 keeps the content, 1 applies the full style.

## Tech Stack

Python 3.11, PyTorch, torchvision, Flask, Pillow

## Setup

```bash
git clone https://github.com/sravanbudde/NeuralArt.git
cd NeuralArt
python3 -m venv venv
source venv/bin/activate      # Windows: venv\Scripts\activate
pip install -r requirements.txt
```

## Run the Web App

```bash
cd NST_Code
python app.py
```

Open http://localhost:5001. The app loads `experiment/my_run/decoder_5.pth` and resizes inputs to 128 px for faster inference.

## Train the Decoder

```bash
cd NST_Code
python train_mps.py --content_dir <content-folder> --style_dir <style-folder> \
  --vgg vgg_normalised.pth --experiment my_experiment --epochs 5 --batch_size 8
```

Training uses CUDA, Apple MPS or CPU, whichever is available.

The loss is a content loss plus a weighted style loss on feature means and standard deviations. The optimizer is Adam with learning-rate decay. Decoder and optimizer checkpoints are saved every `--save_interval` epochs.

`train.py` is a variant with local default paths, so pass the folder arguments explicitly.

## Author

**Sravan Kumar Budde** – [@sravanbudde](https://github.com/sravanbudde)
