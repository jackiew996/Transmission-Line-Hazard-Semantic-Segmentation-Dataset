# Transmission Line Hazard Semantic Segmentation Dataset

This dataset contains **1,038 annotated RGB remote sensing images** for semantic segmentation of hazards in transmission line corridors. The source imagery comes from the Gaofen-2 optical satellite. Each released image is **512 × 512 pixels** and has a corresponding segmentation mask and LabelMe annotation.

## Categories

| Label | Category | RGB mask value |
|---|---|---|
| `color_steel_tile` | Color-coated steel sheets | `(128, 0, 0)` |
| `tree_bamboo` | Trees and bamboo | `(0, 128, 0)` |
| `water` | Water bodies | `(128, 128, 0)` |
| `floating_debris` | Windborne materials, including plastic greenhouses, dust-control nets, and agricultural mulch film | `(0, 0, 128)` |
| `building` | Buildings and structures | `(255, 0, 255)` |

Background pixels use RGB `(0, 0, 0)`. The class index mapping is provided in `metadata/classes.json`.

## Files

```text
json/    LabelMe annotations, 1.json through 1038.json
png/     RGB segmentation masks, 1.png through 1038.png
test/    RGB input images, 1.png through 1038.png
```

Files with the same numeric stem form one image–mask–annotation triplet. The `test` directory contains the input images. JSON image paths point to the matching files in `../test/`.

## Download

Download `transmission-line-hazard-semantic-segmentation-1038.zip` from the repository's [Releases page](../../releases) and extract it. The release also provides `SHA256SUMS.txt` for checking the download.
