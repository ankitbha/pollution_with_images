# Data

The images are in the [data-v1 release](https://github.com/ankitbha/pollution_with_images/releases/tag/data-v1). Download the first two zip files and unzip them in this folder:

```
cd data
unzip delhi_ghaziabad_phone_photos.zip
unzip china_beijing_shanghai.zip
unzip delhi_2022-01_photos_and_crops.zip   # optional, not used in the thesis
```

- `delhi_ghaziabad_phone_photos.zip` (1.4 GB): 382 phone photos taken in Delhi and Ghaziabad on 20–22 January 2022, plus 1,134 crops of them used in training.
- `china_beijing_shanghai.zip` (96 MB): 2,229 fixed-scene photos from Beijing and Shanghai, from Liu et al. (2016), https://doi.org/10.1371/journal.pone.0145955.
- `delhi_2022-01_photos_and_crops.zip` (1.7 GB, 4,081 images): more images from the same January 2022 trip.
  No label file names them, so the thesis did not use them. `originals/` holds 129 full-size phone photos.
  `crops/` holds 3,952 crops cut from the trip's photos for training: 2,678 from photos in
  `delhi_ghaziabad_phone_photos.zip` and 1,274 from the 129 originals.

Together they hold every image named in `code/train_data.csv`, `code/test_data.csv`, `code/all_pilot_data.csv` and `code/china_data.csv`. `SHA256SUMS.txt` in the release lets you check the downloads.

`code/all_data.csv`, which `code/src/train_haze.py` reads, also names 2,120 images that are not in the release.
