# Vision-Blend-Smart-Sunglasses-Overlay-using-Image-Processing
## Aim

To design a system that digitally places sunglasses onto a human face image using image processing techniques.

### Objective
To explore image overlay and compositing techniques
To implement masking and alpha blending
To understand Region of Interest (ROI) handling
To generate a simple augmented visual output

### Introduction

Image processing enables us to enhance and modify digital images for various applications. In this project, we simulate an augmented effect by placing sunglasses onto a face image.

A PNG image of sunglasses (with a transparent background) is aligned with the eye region of a face. The alpha channel of the PNG ensures smooth blending, making the sunglasses appear naturally integrated with the face.

### Methodology
1. Import the face image
2. Import the sunglasses image (PNG format with transparency)
3. Adjust the size of the sunglasses to fit the face
4. Separate the alpha channel for masking
5. Identify and extract the eye region (ROI)
6. Use masking to eliminate unwanted portions
7. Blend the sunglasses with the ROI
8. Insert the modified region back into the original image
### Algorithm
1. Begin
2. Read the input face image
3. Read the sunglasses image
4. Resize the sunglasses based on face dimensions
5. Split the image into color and alpha channels
6. Generate a mask using the alpha channel
7. Define the eye region (ROI)
8. Apply the mask to remove background from ROI
9. Apply the mask to isolate sunglasses
10. Merge both images using blending
11. Replace the ROI in the original image.
12. Display the final output
13. End
Output
### 1. Input Face Image

<img width="399" height="440" alt="image" src="https://github.com/user-attachments/assets/295cbf35-9295-49ad-9ebc-9be4b7e948f0" />

### 2. Masked eye region

<img width="348" height="128" alt="image" src="https://github.com/user-attachments/assets/00a28945-1f27-4447-b0b6-4ba04c7f2d4a" />

### 3. Masked sunglass region

<img width="356" height="138" alt="image" src="https://github.com/user-attachments/assets/07258aa4-3877-4d39-9c0c-84cb2d7f4e91" />


### 4. Augmented Eye and Sunglass

<img width="343" height="135" alt="image" src="https://github.com/user-attachments/assets/dae9c917-5482-4586-b1cd-c6880e8d7b8f" />


### 5. Final Augmented Image

<img width="1029" height="631" alt="image" src="https://github.com/user-attachments/assets/2360726d-7ef2-4523-9cb7-28ee7d1e7796" />


### Limitations
1. Eye region selection is done manually
2. Cannot handle multiple faces simultaneously
3. Alignment may differ depending on face orientation
4. Future Enhancements
5. Integration of automatic face and eye detection
6. Support for live webcam processing
7. Addition of multiple accessories like caps, masks, etc.
8. Improved scaling and rotation handling

### Result
The system successfully overlays sunglasses onto the face image using masking and blending techniques, resulting in a visually realistic augmented image.
