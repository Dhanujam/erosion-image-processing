# erosion-image-processing

## Overview
This project demonstrates the **Morphological Operation: Erosion** using OpenCV in Python.  
Erosion is a fundamental image processing technique used to shrink or remove boundaries of objects in binary or grayscale images.

It is widely used in computer vision for noise removal, shape refinement, and preprocessing tasks.

---

##  What is Erosion?
Erosion is a morphological operation where the boundaries of the foreground object are removed based on a structuring element (kernel).

### Simple Idea:
- White regions (foreground) shrink
- Black regions (background) expand
- Small noise gets removed

---

##  Working Principle
- A kernel (matrix) moves over the image.
- The pixel value is retained only if all pixels under the kernel are foreground.
- Otherwise, it is removed (set to 0).

Result: Objects become thinner and smaller.

---

##  Technologies Used
- Python
- OpenCV
- NumPy

---

##  Installation

Install required libraries using pip:

```
