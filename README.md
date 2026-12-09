### NAME: RAGUL K R <br>
### REG NO: 212224240123 <br> 
### Date: 30/10/2026

## EX. No. 3 : Record Histogram Processing

# Histogram Equalization Using OpenCV (Grayscale & Color Images)

---

## Aim:

To write a Python program using OpenCV to perform histogram equalization on both grayscale and color images to enhance image contrast and brightness.

The program performs the following operations:

- Read and display a grayscale image  
- Plot histogram of the grayscale image  
- Apply histogram equalization on grayscale image  
- Read and display a color image  
- Plot histogram of B, G, R channels  
- Convert image to HSV color space  
- Apply histogram equalization on the Value (V) channel  
- Convert the enhanced image back to BGR format  
- Display original and enhanced images with histograms  

---

## Software Used:

- Anaconda – Python 3.7  
- Jupyter Notebook / VS Code  
- OpenCV (`cv2`)  
- NumPy  
- Matplotlib  

---

## Algorithm:

### Step 1:
Import the required libraries: OpenCV, NumPy, and Matplotlib.

### Step 2:
Read the image `parrot.jpg` in grayscale format.

### Step 3:
Display the grayscale image and plot its histogram.

### Step 4:
Apply histogram equalization using `cv2.equalizeHist()` to enhance contrast.

### Step 5:
Display original grayscale image, its histogram, enhanced image, and its histogram using a 2 × 2 grid.

### Step 6:
Read the same image in color format.

### Step 7:
Split the image into B, G, R channels and plot their histograms.

### Step 8:
Convert the image from BGR to HSV color space.

### Step 9:
Apply histogram equalization on the V (Value) channel.

### Step 10:
Merge the channels and convert the image back to BGR format.

### Step 11:
Display original color image, histogram, enhanced image, and enhanced histogram using a 2 × 2 grid.

---

## Program:

### Developed By:
**Name: RAGUL K R**

**Register No:** 212224240123


## 1. Import the required libraries and read the grayscale image.
```
import cv2
import numpy as np
import matplotlib.pyplot as plt

img = cv2.imread('<img width="421" height="542" alt="image" src="https://github.com/user-attachments/assets/957bfbb2-53c3-4e82-a3a8-28a036650a79" />
', cv2.IMREAD_GRAYSCALE)

plt.imshow(img, cmap='gray')
plt.title('Original Image')
plt.show()
```
<img width="708" height="538" alt="image" src="https://github.com/user-attachments/assets/93ed694c-f351-4f13-ab0c-8faab717ab0f" />




## 2. Plot the histogram of the grayscale image.
```
plt.hist(img.ravel(),256,range = [0, 256]);
plt.title('Original Image')
plt.show()
```
<img width="708" height="542" alt="image" src="https://github.com/user-attachments/assets/bf8c2443-3e67-430a-bc01-653cc84c0f4d" />



## 3. Apply histogram equalization.
```
img_eq = cv2.equalizeHist(img)
```



## 4. Display the histogram of the equalized image.
```
plt.hist(img_eq.ravel(), 256, range = [0, 256])
plt.title('Equalized Histogram')
plt.show()
```
`<img width="427" height="540" alt="image" src="https://github.com/user-attachments/assets/0adfa919-d18e-43f8-949e-e98aea51cefc" />


## 5. Display the equalized grayscale image.
```
plt.imshow(img_eq, cmap='gray')
plt.title('Original Image')
plt.show()
```
<img width="428" height="542" alt="image" src="https://github.com/user-attachments/assets/c6b731c2-4ffe-48fa-8842-bdc341839e99" />


## 6. Read the image in color mode and convert to HSV.
```
img = cv2.imread('surya.jpg', cv2.IMREAD_COLOR)
img_hsv = cv2.cvtColor(img, cv2.COLOR_BGR2HSV)
img_hsv[:,:,2] = cv2.equalizeHist(img_hsv[:, :, 2])
img_eq = cv2.cvtColor(img_hsv, cv2.COLOR_HSV2BGR)
 plt.imshow(img_eq[:,:,::-1]); plt.title('Equalized Image');plt.show()

```
## 8. Display the original and equalized color images.
```
plt.figure(figsize = (20,10))
plt.subplot(221); plt.imshow(img[:, :, ::-1]); plt.title('Original Color Image')
plt.subplot(222); plt.imshow(img_eq[:, :, ::-1]); plt.title('Equalized Image')
plt.show()

<img width="1462" height="516" alt="image" src="https://github.com/user-attachments/assets/58914272-8fd9-440c-b0df-7d1044247108" />
```



## 9. Display the original and equalized images along with their histograms.
```
plt.figure(figsize = [15,4])
plt.subplot(121); plt.hist(img.ravel(),256,range = [0, 256]); plt.title('Original Image')
plt.subplot(122); plt.hist(img_eq.ravel(),256,range = [0, 256]); plt.title('Histogram Equalized')
```
<img width="1528" height="458" alt="image" src="https://github.com/user-attachments/assets/523323bc-8bc5-4c6e-9186-d562aa6f1755" />



### Grayscale Histogram Equalization:

- Original grayscale image is displayed  
- Histogram of original grayscale image is plotted  
- Enhanced image after histogram equalization is displayed  
- Histogram of enhanced grayscale image shows improved contrast  

### Color Image Histogram Equalization:

- Original color image is displayed  
- Histogram of B, G, R channels is plotted  
- Enhanced image after HSV-based equalization is displayed  
- Histogram of enhanced image shows better intensity distribution  

---

## Result:

Thus, histogram equalization is successfully performed on both grayscale and color images using OpenCV. The contrast and brightness of the images are significantly improved, enhancing visual quality and feature visibility.
