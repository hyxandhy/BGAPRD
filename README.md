# BGAPRD: BGA Pin Recognition Dataset

BGAPRD (BGA Pin Recognition Dataset) is an image dataset for automatically detecting pin locations in BGA (Ball Grid Array) package drawings from electronic component datasheets.

Automatically extracting package and pin information from datasheets is an important step toward automated electronic component library creation and PCB design. The dataset is particularly useful for legacy components whose electronic models are difficult to obtain because of their age or the wide variety of documentation formats.

## Dataset Overview

BGAPRD contains 1,004 BGA package images with corresponding pin annotations. All original images were manually extracted from datasheets, annotated, and reviewed.

The dataset includes conventional circular pins as well as challenging cases such as open contours, blurred edges, nested cross marks, irregular shapes, and hatched backgrounds.

Two corresponding annotated datasets are provided:

- **Original-region dataset:** Retains the complete BGA package region extracted from each datasheet.
- **Core-region dataset:** Retains the core package region after manual cropping based on the identifiable BGA outline, with the pin annotations adjusted accordingly.

<table>
  <tr>
    <th>Original BGA Package Region</th>
    <th>Cropped Core Region</th>
  </tr>
  <tr>
    <td><img src="datasets/original-region/images/0000.png" alt="Original BGA package region"></td>
    <td><img src="datasets/core-region/images/0000.png" alt="Cropped BGA core region"></td>
  </tr>
</table>

Each dataset contains:

- `images/`: PNG images.
- `labels/`: Matching YOLO-format TXT annotations.

The dataset contains one detection class:

```text
0: PIN
```

## Training Datasets

Two ready-to-use YOLO training archives are provided:

- `bgaprd-original-region-yolo-aug30-v1.zip`
- `bgaprd-core-region-yolo-aug30-v1.zip`

The training datasets were generated from the original-region and core-region datasets. Each source sample was expanded to 30 samples through data augmentation such as flipping, rotation, scaling, and cropping, producing 30,120 image-label pairs in each archive.

The augmented data were divided into training, validation, and test sets at an approximate ratio of `8:1:1`. Both archives use the same split so that detection results from the original and core regions can be compared directly.

## Repository Structure

```text
BGAPRD/
├── README.md
├── datasets/
│   ├── original-region/
│   │   ├── images/
│   │   └── labels/
│   └── core-region/
│       ├── images/
│       └── labels/
└── training-archives/
    ├── bgaprd-original-region-yolo-aug30-v1.zip
    └── bgaprd-core-region-yolo-aug30-v1.zip
```

## Download

The training archives are stored using Git LFS. Install Git LFS before cloning the complete repository:

```bash
git lfs install
git clone https://github.com/hyxandhy/BGAPRD.git
```

If you only need the manually annotated, non-augmented data, use the files under `datasets/` directly.
