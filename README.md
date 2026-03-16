# VinBigData Chest X-ray Disease Detection using YOLOv5

## Overview

This project performs **disease detection on chest X-ray images** using the **YOLOv5 object detection model**.
The model is trained on the **VinBigData Chest X-ray dataset** to detect abnormalities in radiographic images.

The goal of this project is to automatically identify medical findings in chest X-rays using deep learning.

---

## Dataset

The model is trained on the **VinBigData Chest X-ray dataset**, which contains annotated chest radiographs with bounding boxes for various diseases.

Dataset includes:

* Chest X-ray images
* Bounding box annotations
* Disease labels

Download the dataset from Kaggle:

VinBigData Chest X-ray Abnormalities Detection

After downloading, organize the dataset as follows:

dataset/
│
├── images/
│   ├── train/
│   └── test/
│
├── labels/
│   ├── train/
│   └── val/

---

## Project Structure

vinbigdata-xray-yolov5
│
├── yolov5/                # YOLOv5 source code
├── train.ipynb            # training notebook
├── vinbigdata.yaml        # dataset configuration
├── train.txt              # training image paths
├── val.txt                # validation image paths
├── test.csv               # test metadata
├── train.csv              # training metadata
├── requirements.txt       # python dependencies
└── README.md

---

## Installation

Clone the repository:

```bash
git clone https://github.com/yourusername/vinbigdata-xray-yolov5.git
cd vinbigdata-xray-yolov5
```

Install dependencies:

```bash
pip install -r requirements.txt
```

---

## Training

To train the YOLOv5 model:

```bash
python yolov5/train.py --img 640 --batch 16 --epochs 50 --data vinbigdata.yaml --weights yolov5s.pt
```

Training results will be saved in:

runs/train/

---

## Inference

Run detection on a test image:

```bash
python yolov5/detect.py --weights runs/train/exp/weights/best.pt --img 640 --source image.png
```

Output images with bounding boxes will be saved in:

runs/detect/

---

## Example Output

The model detects abnormalities in chest X-ray images and draws bounding boxes around predicted regions.

Example output:

* Original X-ray image
* Predicted bounding boxes
* Disease classification

---

## Technologies Used

* Python
* PyTorch
* YOLOv5
* OpenCV
* NumPy
* Jupyter Notebook

---

## Future Improvements

* Improve detection accuracy with larger models
* Use advanced augmentation techniques
* Deploy the model as a web API
* Add evaluation metrics and visualization tools

---

## License

This project is for educational and research purposes.
