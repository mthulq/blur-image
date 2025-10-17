# Image Blurring Tool

A Python utility for applying blur effects to grayscale images using a simple averaging algorithm.

## Features

- Blurs images by averaging each pixel with its 8 neighbors
- Supports multiple input formats (PNG, JPG, etc.)
- Dual output: blurred image file and CSV pixel data
- Handles edge cases with zero-padding for boundary pixels

## Usage
```bash
python blur_image.py input_image.png
```

This generates:
- `input_image_blurry.png` - The blurred image
- `input_image_blurry_grid.txt` - CSV-formatted pixel data

## Input Formats

- **Image files**: Standard grayscale image formats (PNG, JPG, etc.)
- **CSV files**: Text files with comma-separated pixel values (0-255)

## Requirements

- Python 3.x
- Pillow (PIL)

## How It Works

The blur algorithm applies a 3×3 averaging kernel to each pixel:
1. For each pixel, calculate the average of itself and its 8 neighbors
2. Replace the pixel value with this average
3. Pixels outside image bounds are treated as 0