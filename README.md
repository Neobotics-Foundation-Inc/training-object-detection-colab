# Training Object Detection on Google Colab

A Colab notebook that trains a YOLO26n object detection model on your own labeled images and exports it for deployment on a laptop or an embedded device.

Written for university courses

[![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/Neobotics-Foundation-Inc/training-object-detection-colab/blob/main/YOLO26n_Object_Detection_Training.ipynb)

## What the notebook covers

1. Gathering and labeling images
2. Uploading a dataset and splitting it into train and validation sets
3. Installing Ultralytics and generating the training config
4. Training, with guidance on model size, epochs, and resolution
5. Reading the results: loss curves, precision, recall, mAP, PR and F1 curves, confusion matrix
6. Downloading the model and exporting it for a target device

## Requirements

- A Google account, to run the notebook in Colab
- A GPU runtime. In Colab, go to Runtime, Change runtime type, and select a GPU. The free T4 is enough.
- A labeled image dataset, zipped as `data.zip`. Around 200 images is a reasonable starting point for a proof of concept.

Nothing needs to be installed locally. The notebook installs Ultralytics in the Colab session.

## Dataset format

Zip these three items at the top level of `data.zip`, with no wrapper folder:

```
images/        one image per object instance set, .jpg, .jpeg, or .png
labels/        one .txt per image, same basename, YOLO format
classes.txt    one class name per line, in class-index order
```

A label line is `class_index cx cy w h`, with all four coordinates normalized to the range 0 to 1:

```
0 0.300000 0.659730 0.313636 0.263636
```

Two things to check before uploading:

- Every image has a label file with a matching basename. `dog_01.jpg` needs `dog_01.txt`. Images without a label are skipped.
- Extensions are lowercase. Colab runs Linux, and the file search is case sensitive, so `.JPG` files are ignored.

[Label Studio](https://labelstud.io/) exports in this layout already. Datasets from [Roboflow Universe](https://universe.roboflow.com/) and similar sources usually need to be rearranged to match.

## Choosing a train and validation split

The notebook offers two split modes.

`RANDOM` shuffles all image and label pairs and splits by ratio. A ratio of 0.9 gives 90 percent train and 10 percent validation. This is the normal choice.

`SET` sends every file whose name contains one of your identifiers to the training set and everything else to validation. Use it when filenames record where or how each image was captured, for example `lab_image_001.jpg` against `outdoor_image_002.jpg`.

Running both is a useful exercise. A `SET` split measures whether the model generalizes to conditions it never trained on. A `RANDOM` split measures accuracy when training and validation images come from the same conditions. The gap between the two reports tells students how much of their accuracy depends on the test data resembling the training data.

Two notes when running it twice:

- The split cell moves files rather than copying them, so re-run the unzip cell before changing the split.
- Ultralytics does not overwrite run directories. A second training run writes to `runs/detect/train2`, while the plotting cells read `runs/detect/train`. Either point the cells at the new directory, pass `name=` to the training command, or clear `runs/` with the cleanup cell at the end of the notebook.

## Deployment

Section 7 covers running the trained weights on a computer with the Ultralytics CLI or from Python, and exporting to a hardware-specific format:

- NVIDIA Jetson: TensorRT (`format=engine`), exported on the device itself
- Raspberry Pi and other CPU-only boards: NCNN or ONNX
- Phones: TFLite

## Attribution

Based on the Train and Deploy YOLO Models notebook by Evan Juras, [EJ Technology Consultants](https://ejtech.io), forked from [EdjeElectronics/Train-and-Deploy-YOLO-Models](https://github.com/EdjeElectronics/Train-and-Deploy-YOLO-Models). Training uses [Ultralytics](https://docs.ultralytics.com/).

## License

Licensed under the Apache License, Version 2.0. See [LICENSE](LICENSE) for the full terms and [NOTICE](NOTICE) for attribution.

Copyright 2026 Neobotics Foundation Inc.

The notebook is a modified version of one released under the same license by Evan Juras, EJ Technology Consultants. Modified files carry a note saying so, as the license requires.
