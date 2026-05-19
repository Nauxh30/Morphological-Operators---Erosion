# 🌌 Morphological Operators - Erosion

## 📖 Overview
This project demonstrates the **Erosion** morphological operation using OpenCV and NumPy.  
Erosion removes pixels from object boundaries and is mainly used for reducing noise and separating connected objects in binary images.

---

## 🛠️ Technologies Used
- Python
- OpenCV
- NumPy
- Matplotlib

---

## 🔍 About Erosion
Erosion shrinks the foreground object by removing boundary pixels.

### ✅ Applications
- Noise removal
- Boundary reduction
- Object separation
- Image preprocessing

---

## ⚙️ Steps Performed
1. Loaded the input image
2. Created a 5×5 kernel
3. Applied erosion using OpenCV
4. Displayed the output image

---

## 💻 Code

```python
kernel = np.ones((5,5), dtype=np.uint8)

erosion1 = cv2.erode(image, kernel, iterations=1)

display_img(erosion1)
```

---

## 📷 Output
The output image shows reduced object boundaries after applying erosion.

---

## ✨ Conclusion
This project demonstrates how erosion helps preprocess images by removing unwanted pixels and refining object structures in computer vision tasks.
