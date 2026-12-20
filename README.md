# NeuralArt: AdaIN Style Transfer

Based on a project I originally developed and published at REPO_LINK. The original project has no license file, so this repository is private and used for coursework only.

## My contributions
- Added Apple Silicon GPU (MPS) support for training (`NST_Code/train_mps.py`) and for the web app
- Fixed hardcoded paths and made the weight loading work without CUDA
- Retrained the decoder on my own datasets (details below)
- Made the Home and Gallery navbar links scroll to their sections

## My training
- Content images: 40,670 (source to be added)
- Style images: 8,476 (source to be added)
- Settings: batch size 8, style weight 10, 5 epochs on a MacBook GPU (MPS)
- Results: `NST_Code/experiment/my_run/` (`args.txt` records the exact run)
- The datasets are not included. Download them and place them in `NST_Code/data/content_data` and `NST_Code/data/styled_data`.

## Run the app
    pip install -r requirements.txt
    cd NST_Code
    python app.py

Then open http://localhost:5000.

## Notes
- Sign In, Features, Pricing, Contact and the footer links are design placeholders and are not implemented.
