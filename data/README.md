# Data

The images are in the [data-v1 release](https://github.com/ankitbha/pollution_with_images/releases/tag/data-v1). Download both zip files and unzip them in this folder:

```
cd data
unzip delhi_ghaziabad_phone_photos.zip
unzip china_beijing_shanghai.zip
```

- `delhi_ghaziabad_phone_photos.zip` (1.4 GB): 382 phone photos taken in Delhi and Ghaziabad on 20–22 January 2022, plus 1,134 crops of them used in training.
- `china_beijing_shanghai.zip` (96 MB): 2,229 fixed-scene photos from Beijing and Shanghai, from Liu et al. (2016), https://doi.org/10.1371/journal.pone.0145955.

Together they hold every image named in `code/train_data.csv`, `code/test_data.csv`, `code/all_pilot_data.csv` and `code/china_data.csv`. `SHA256SUMS.txt` in the release lets you check the downloads.

`code/all_data.csv`, which `code/src/train_haze.py` reads, also names 2,120 images that are not in the release.
