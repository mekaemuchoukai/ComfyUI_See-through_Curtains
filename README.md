# ComfyUI_See-through_Curtains
ComfyUI execution environment for Google Colab(Free)

## Features 
  - Load images: Background Image + Curtains Image (green-screen processed)
  - Automatically remove the green-screen area from the curtains image
  - Extract the curtain region from the background image
  - Blend the curtain image with the extracted curtain region using adjustable transparency
  - Create a natural see-through curtain effect while preserving the original background

## Usage 
  If you already have ComfyUI installed
  
   Simply import the provided JSON workflow file into your existing ComfyUI environment.

  If you do not have ComfyUI installed
    
   1. Open notebook.ipynb in Google Colab
   2. Set the runtime to "T4 GPU" with Python 3, then choose "Run all".
   3. Open localtunnel URL
   4. Import the JSON workflow file into ComfyUI
    
  This notebook will automatically install ComfyUI and all required dependencies, 
  providing a minimal environment capable of running the included workflow on Google Colab.

  After importing the workflow, 
  upload Background_Image.png to the "Background Image" node and Curtains_Image.png to the "Curtain Image" node.
