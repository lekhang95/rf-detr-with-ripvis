# YOLOv26 — Rip Current Instance Segmentation 

 Fine-tuning **YOLOv26m-seg** (the model reported in the paper) on the [RipVIS dataset](https://huggingface.co/datasets/Irikos/RipVIS) for rip current detection and segmentation using the Ultralytics framework. 

 --- 

 ## Directory Structure 

 ``` 
 yolov26/ 
 ├── src_yolov26_ripvis/ 
 │ ├── data_processing.ipynb # Download, convert, and prepare dataset 
 │ ├── train.ipynb # Training notebook 
 │ └── README.md # Quick-start notes 
 ├── train7/ # Reported run (10 epochs, continued from train5) 
 │ ├── args.yaml # Full training config 
 │ ├── results.csv # Per-epoch metrics 
 │ ├── BoxF1_curve.png 
 │ ├── BoxPR_curve.png 
 │ ├── MaskF1_curve.png 
 │ ├── MaskPR_curve.png 
 │ ├── confusion_matrix.png 
 │ ├── confusion_matrix_normalized.png 
 │ ├── labels.jpg 
 │ ├── results.png 
 │ ├── train_batch*.jpg 
 │ └── val_batch*_pred.jpg 
 ├── data.py # (utility script) 
 └── data_processing.ipynb # Alternate data prep notebook 
 ``` 

 --- 

 ## Model 

 | Setting | Value | 
 |------------------|------------------------| 
 | Base model | `yolo26m-seg.pt` | 
 | Framework | Ultralytics 8.4.19 | 
 | Input resolution | 640×640 | 
 | Batch size | 24 (train5), 18 (train7) | 
 | Epochs | 10 (train5) + 10 (train7, initialized from train5/weights/last.pt) | 
 | Optimizer | auto (ignores lr0) | 
 | lr0 | 0.003 (train5), 0.01 (train7) | 
 | Seed | 0 (Ultralytics default, deterministic) | 
 | Patience | 10 | 
 | GPU | NVIDIA RTX A5000 | 

 --- 

 ## Data Preparation 

 Run `src_yolov26_ripvis/data_processing.ipynb` to: 

 1. **Download** RipVIS from Hugging Face (YOLO format annotations): 
 - `train/sampled_images.zip` 
 - `train/yolo_annotations.zip` 
 - `val/sampled_images.zip` 
 - `val/yolo_annotations.zip` 

 2. **Extract and flatten** images and labels into: 
 ``` 
 ripVIS_yolo/ 
 ├── images/train/ (18,389 images) 
 ├── images/val/ (4,349 images) 
 ├── labels/train/ (12,089 positive + 6,300 negative) 
 └── labels/val/ (2,861 positive + 1,488 negative) 
 ``` 

 3. **Validate** all label files (format, coordinate range, numeric check) 

 4. **Create negative labels** — empty `.txt` files for frames with no rip current (NR videos), so the model learns to suppress false positives 

 5. **Generate `ripvis.yaml`** dataset config 

 Dataset stats after processing: 

 | Split | Images | Positive labels | Negative labels | 
 |-------|--------|-----------------|-----------------| 
 | Train | 18,389 | 12,089 | 6,300 | 
 | Val | 4,349 | 2,861 | 1,488 | 

 --- 

 ## Training 

 ```bash 
 # Option 1: CLI 
 # Reported YOLOv26m-seg model: two consecutive runs 
 # run 1 (runs/segment/train5) 
 yolo segment train \ 
 model=yolo26m-seg.pt \ 
 data=<path_to>/ripvis.yaml \ 
 imgsz=640 epochs=10 batch=24 lr0=0.003 \ 
 device=0 
 # run 2 (runs/segment/train7 = yolov26/train7), initialized from the last weights of run 1 
 yolo segment train \ 
 model=<path_to>/train5/weights/last.pt \ 
 data=<path_to>/ripvis.yaml \ 
 imgsz=640 epochs=10 batch=18 lr0=0.01 \ 
 device=0 

 # Option 2: Notebook 
 jupyter notebook src_yolov26_ripvis/train.ipynb 
 ``` 

 > **Note:** Update all absolute paths in `data_processing.ipynb` and the training command to match your local environment. 

 --- 

 ## Results — Best Segmentation by Variant (Validation Set, 4,349 images, also used for epoch selection) 

 | Model | Best Epoch | mAP@50 (Mask) | mAP@50–95 (Mask) | 
 |---------------|-----------|---------------|------------------| 
 | YOLOv26n-seg | 25 | 62.63% | 27.44% | 
 | YOLOv26s-seg | 17 | 64.88% | 27.24% | 
 | YOLOv26m-seg | 19 | **66.66%** | **29.51%** | 
 | YOLOv26l-seg | 10 | 64.17% | 26.88% | 

 Reported model: **YOLOv26m-seg** (best epoch 19 of the 20 epochs of train5 + train7). The other variants are additional runs that are not reported in the paper. Training curves and confusion matrices are saved in `train7/`. 

 --- 

 ## Requirements 

 ```bash 
 pip install -U ultralytics huggingface_hub 
 ``` 

 - Python 3.10+ 
 - PyTorch 2.x with CUDA (`torch==2.10.0+cu128` tested) 
 - GPU ≥ 8 GB VRAM (16 GB+ recommended for batch=32) 

 --- 

 ## License 

 The images and annotations in this repository are derived from the RipVIS dataset and are subject to its license (CC BY-NC 4.0, https://huggingface.co/datasets/Irikos/RipVIS). 