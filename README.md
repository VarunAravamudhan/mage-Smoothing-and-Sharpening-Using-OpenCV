# Image-Smoothing-and-Sharpening-Using-OpenCV

### Aim
To write a Python program using OpenCV to apply different smoothing filters (Averaging, Weighted Averaging, Gaussian, Median) and sharpening filters (Laplacian Kernel and Laplacian Operator) for image enhancement, and display each result separately along with the original image for comparison.

The program performs the following operations:
Read and display an input image
Apply Averaging filter
Apply Weighted Averaging filter
Apply Gaussian filter
Apply Median filter
Apply Laplacian sharpening using kernel
Apply Laplacian operator
Display all outputs for comparison
Software Used
Anaconda – Python 3.7
Jupyter Notebook / VS Code
OpenCV (cv2)
NumPy
Matplotlib
### Algorithm
### Step 1:
Import the required libraries: OpenCV, NumPy, and Matplotlib.

### Step 2:
Read the input image (e.g., image.jpg).

### Step 3:
Convert the image from BGR to RGB format for display.

### Step 4:
Apply Averaging Filter using cv2.blur().

### Step 5:
Apply Weighted Averaging Filter using a custom kernel with cv2.filter2D().

### Step 6:
Apply Gaussian Filter using cv2.GaussianBlur().

### Step 7:
Apply Median Filter using cv2.medianBlur().

### Step 8:
Apply Laplacian Sharpening using Kernel with cv2.filter2D().

### Step 9:
Convert image to grayscale and apply Laplacian Operator using cv2.Laplacian().

### Step 10:
Display all filtered images using a grid layout for comparison.

### Program:
~~~
# Step 1: Import the required libraries: OpenCV, NumPy, and Matplotlib[cite: 5].
import cv2
import numpy as np
import matplotlib.pyplot as plt

# Step 2: Read the input image (e.g., image.jpg)[cite: 5].
image_bgr = cv2.imread('images.jpg')

# Step 3: Convert the image from BGR to RGB format for display[cite: 5].
image_rgb = cv2.cvtColor(image_bgr, cv2.COLOR_BGR2RGB)

# Step 4: Apply Averaging Filter using cv2.blur()[cite: 5].
# Using a 5x5 kernel here for standard blurring
avg_filter = cv2.blur(image_rgb, (5, 5))

# Step 5: Apply Weighted Averaging Filter using a custom kernel with cv2.filter2D()[cite: 5].
# Defining a standard 3x3 weighted averaging kernel
kernel_weighted = np.array([[1, 2, 1],
                            [2, 4, 2],
                            [1, 2, 1]]) / 16.0
weighted_avg_filter = cv2.filter2D(image_rgb, -1, kernel_weighted)

# Step 6: Apply Gaussian Filter using cv2.GaussianBlur()[cite: 4].
gaussian_filter = cv2.GaussianBlur(image_rgb, (5, 5), 0)

# Step 7: Apply Median Filter using cv2.medianBlur()[cite: 4].
median_filter = cv2.medianBlur(image_rgb, 5)

# Step 8: Apply Laplacian Sharpening using Kernel with cv2.filter2D()[cite: 4].
# Defining a standard 3x3 Laplacian sharpening kernel
kernel_sharpening = np.array([[0, -1, 0],
                              [-1, 5, -1],
                              [0, -1, 0]])
laplacian_sharpen = cv2.filter2D(image_rgb, -1, kernel_sharpening)

# Step 9: Convert image to grayscale and apply Laplacian Operator using cv2.Laplacian()[cite: 4].
image_gray = cv2.cvtColor(image_bgr, cv2.COLOR_BGR2GRAY)
laplacian_operator = cv2.Laplacian(image_gray, cv2.CV_64F)

# Step 10: Display all filtered images using a grid layout for comparison[cite: 4].
plt.figure(figsize=(15, 10))

plt.subplot(3, 3, 1)
plt.imshow(image_rgb)
plt.title('Original Image')
plt.axis('off')

plt.subplot(3, 3, 2)
plt.imshow(avg_filter)
plt.title('Averaging Filter')
plt.axis('off')

plt.subplot(3, 3, 3)
plt.imshow(weighted_avg_filter)
plt.title('Weighted Averaging Filter')
plt.axis('off')

plt.subplot(3, 3, 4)
plt.imshow(gaussian_filter)
plt.title('Gaussian Filter')
plt.axis('off')

plt.subplot(3, 3, 5)
plt.imshow(median_filter)
plt.title('Median Filter')
plt.axis('off')

plt.subplot(3, 3, 6)
plt.imshow(laplacian_sharpen)
plt.title('Laplacian Sharpening (Kernel)')
plt.axis('off')

plt.subplot(3, 3, 7)
plt.imshow(laplacian_operator, cmap='gray')
plt.title('Laplacian Operator (Grayscale)')
plt.axis('off')

plt.tight_layout()
plt.show()
~~~





### Developed By
### Name: Varun Aravamudhan
### Register No: 212224240178
### Output
<img width="1386" height="812" alt="image" src="https://github.com/user-attachments/assets/13e8f501-dd4c-4be6-8e2c-457cab949909" />

### Result
Thus, smoothing filters and sharpening filters are successfully implemented using OpenCV.

The smoothing filters reduce noise and improve image quality, while sharpening filters enhance edges and details for better feature extraction.
