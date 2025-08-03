# Otsu's Thresholding for Image Segmentation

## Project Overview
This repository contains a Python implementation of Otsu's thresholding method for image segmentation, as part of the assignment "Sheroz Khalid 211980018(Otsu's).ipynb" for the Computer Vision course. The project demonstrates how to apply Otsu's algorithm to automatically binarize grayscale images by determining an optimal threshold to separate foreground from background.

## Features
- **Histogram Calculation**: Generates a 256-bin histogram of pixel intensities for grayscale images to analyze pixel distribution.
- **Otsu's Algorithm**: Computes the optimal threshold by maximizing inter-class variance between foreground and background pixels.
- **Image Processing**: Uses OpenCV to load images, convert color images to grayscale, and apply binarization.
- **Visualization**: Displays the original color image, grayscale image, histogram with threshold, and binarized image using Matplotlib.
- **Error Handling**: Includes checks for proper image loading and path validation.

## Limitations
- Primarily designed for grayscale images; direct application to RGB channels may produce inconsistent results.
- May struggle with complex backgrounds (e.g., textures or gradients).
- Computationally intensive for large images due to evaluating all thresholds (0-255).

## Requirements
- Python 3.x
- Libraries:
  - `opencv-python`
  - `numpy`
  - `matplotlib`

## Installation
1. Clone the repository:
   ```bash
   git clone https://github.com/your-username/otsu-thresholding.git
   ```
2. Install the required dependencies:
   ```bash
   pip install opencv-python numpy matplotlib
   ```

## Usage
1. Place your input image (e.g., `chico.jpg`) in the project directory or specify the path in the code.
2. Open and run the Jupyter notebook `Otsu_Thresholding.ipynb` in an environment like Google Colab or a local Jupyter setup.
3. The notebook will:
   - Load and display the original color and grayscale images.
   - Compute the optimal threshold using Otsu's method.
   - Binarize the image and display the results alongside the histogram with the threshold line.

## Code Structure
- **Step 1**: Import libraries (`cv2`, `numpy`, `matplotlib`).
- **Step 2**: Define the `otsu_thresholding` function to calculate the optimal threshold.
- **Step 3**: Load the image, convert to grayscale, and display both color and grayscale versions.
- **Step 4**: Apply Otsu's thresholding to determine the optimal threshold (e.g., 126).
- **Step 5**: Binarize the grayscale image using the calculated threshold.
- **Step 6**: Visualize the grayscale and binarized images side-by-side.
- **Step 7**: Plot the histogram with a vertical line indicating the optimal threshold.

## Example Output
- **Input**: A color image (e.g., `chico.jpg`).
- **Output**:
  - Side-by-side display of the original color and grayscale images.
  - Histogram showing pixel intensity distribution with the optimal threshold (e.g., 126).
  - Binarized image highlighting the foreground and background separation.

## Sample Results
- **Original Image**: Displayed in color.
- **Grayscale Image**: Converted from the color image.
- **Histogram**: Shows pixel intensity distribution with a red dashed line at the optimal threshold.
- **Binarized Image**: Black-and-white output after applying the threshold.

## Notes
- Ensure the image path is correctly specified in the notebook to avoid `FileNotFoundError`.
- For Google Colab users, mount Google Drive if the image is stored there.
- The algorithm's performance may vary based on image content and lighting conditions.

## License
This project is licensed under the MIT License. See the `LICENSE` file for details.

## Acknowledgments
- Assignment by Sheroz Khalid (ID: 211980018) for the Computer Vision course under Professor Muhammad Umer Ramzan.
- Built with OpenCV, NumPy, and Matplotlib.