# Deep Learning & Art: Neural Style Transfer

In this notebook, I implement the Neural Style Transfer (NST) algorithm to generate artistic images by blending the content of one image with the style of another. The project uses the VGG-19 CNN a feature extractor to capture content and style representations from different layers. Both the content cost and style cost functions are defined and optimized using TensorFlow and Keras to produce the resulting image.

In this case, the Louvre museum in Paris (content image C) with the impressionist style of Claude Monet (style image S) to generate the following image:

<img src="images/louvre_generated.png" style="width:750px;height:200px;">
<caption><center> <u><b>Figure</u></b>: Art Generation with Neural Style Transfer<br> </center></caption>

## Notebook Summary

- Packages
- Problem Statement
- Transfer Learning
- Neural Style Transfer (NST)
    - Computing the Content Cos
        - Make Generated Image G Match the Content of Image C
        - Content Cost Function 𝐽𝑐𝑜𝑛𝑡𝑒𝑛𝑡(𝐶,𝐺)
    - Computing the Style Cost
        - Style Matrix
        - Style Cost
        - Style Weights
    - Defining the Total Cost to Optimize
- Solving the Optimization Problem
    - Load the Content Image
    - Load the Style Image
    - Randomly Initialize the Image to be Generated
    - Load Pre-trained VGG19 Mode
    - Compute Total Cost
        - Compute Content Cost
        - Compute Style Cost
    - Train the Model

This project was completed as part of the weekly graded practice labs in the five-course series "Deep Learning Specialization" by DeepLearning.AI on Coursera in August 2025.