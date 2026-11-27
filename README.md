# IMPLEMENTATION-OF-OPENING-AND-CLOSING


## NAME: PORKODI B

## REG NO: 212224240114

## Aim:

To write a Python program using OpenCV to perform morphological Opening and Closing operations on an
image.

## The program performs the following operations:

- Morphological Opening
  
- Morphological Closing

## Software Used

- Anaconda – Python 3.7
  
- Jupyter Notebook / VS Code

- OpenCV (cv2)

- NumPy

- Matplotlib

## Algorithm

Step 1:

Import the required libraries: OpenCV, NumPy, and Matplotlib.

Step 2:

Create or load an input image containing foreground objects.

Step 3:

Display the original image.

Step 4:

Create a structuring element (kernel) of suitable size.

Step 5: Opening Operation

- Apply the Opening operation using the structuring element.

- Opening consists of Erosion followed by Dilation.
  
- Remove small foreground noises while preserving the shape of larger objects.
  
- Display the opened image.
  
Step 6: Closing Operation

- Apply the Closing operation using the structuring element.

- Closing consists of Dilation followed by Erosion.

- Fill small holes and gaps within foreground objects.

- Display the closed image.

Step 7:

Compare the original, opened, and closed images

## Program
```
import cv2
import numpy as np
import matplotlib.pyplot as plt
# Create a blank image
image = np.zeros((500, 500, 3), dtype=np.uint8)
# Add text on the image using cv2.putText
font = cv2.FONT_HERSHEY_SIMPLEX
cv2.putText(image, 'Pavithra K', (100, 250), font, 1, (255, 255, 255), 2, cv2.LINE_AA)
# Create a simple square kernel (3x3)
kernel = np.ones((3, 3), np.uint8)
# Display the input image
plt.imshow(cv2.cvtColor(image, cv2.COLOR_BGR2RGB))  # Convert BGR to RGB for displaying
plt.title("Input Image with Text")
plt.axis('off')
# Opening is erosion followed by dilation
opened_image = cv2.morphologyEx(image, cv2.MORPH_OPEN, kernel)
# Display the result of Opening
plt.imshow(cv2.cvtColor(opened_image, cv2.COLOR_BGR2RGB))  # Convert BGR to RGB
plt.title("Opening Operation")
plt.axis('off')
# Closing is dilation followed by erosion
closed_image = cv2.morphologyEx(image, cv2.MORPH_CLOSE, kernel)
# Display the result of Opening
plt.imshow(cv2.cvtColor(opened_image, cv2.COLOR_BGR2RGB))  # Convert BGR to RGB
plt.title("Closing Operation")
plt.axis('off')
```
## OUTPUT

<img width="542" height="507" alt="image" src="https://github.com/user-attachments/assets/be5ef34a-5c29-487c-8bb6-644603c28e2a" />
<img width="502" height="512" alt="image" src="https://github.com/user-attachments/assets/9773ad3a-a403-4da5-afed-70e078892f13" />
<img width="506" height="503" alt="image" src="https://github.com/user-attachments/assets/e44c6514-1e9b-4615-a701-ac86ba144652" />


## RESULT

The opening and closing procedures ensure smooth and systematic stock market trading, determine accurate share prices, and maintain market transparency and stability.
