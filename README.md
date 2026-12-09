# Vegetable image classifier

How accurately does a fine-tuned ResNet-18 recognize vegetables on the dataset’s supplied validation split?

Super AI Engineer · [Explore the notebook](notebooks/main.ipynb)

## From validation images to a Gradio prediction

Peak **validation accuracy 0.9993** occurred at epoch 2 (cell 10), using the Vegetable Image Dataset’s supplied validation directory. In the Gradio interface, uploading a carrot photo produces three class names and their probabilities. The prediction depends on the loaded checkpoint.

## How it works

I trained an image classifier on the Vegetable Image Dataset hosted on Kaggle. Class folders provide the vegetable labels, and the supplied validation directory is used to select the checkpoint.

The training notebook fine-tunes ResNet-18 on class folders. The companion Gradio notebook applies the inference transforms and displays the three most probable vegetable names for an uploaded image.

```mermaid
flowchart TD
    n0["Uploaded vegetable photo"]
    n1["Resize and normalize"]
    n2["ResNet-18"]
    n3["Softmax probabilities"]
    n4["Gradio top three"]
    n0 --> n1
    n1 --> n2
    n2 --> n3
    n3 --> n4
```

## Run the project

Attach the linked Kaggle dataset at the training notebook’s input path. Train to produce model3.pth. Use that file with the companion app and upload an RGB vegetable photo to the Gradio form.

[Main notebook](notebooks/main.ipynb) · [Gradio app](notebooks/gradio-app.ipynb)

Archived source: `Vegetable_Classification.ipynb`. Cell numbers refer to the saved notebook order.

## Kaggle dataset

The Kaggle dataset contains 21,000 JPEG photographs across 15 vegetable classes, with 1,400 images per class at 224 × 224 pixels. The validation folder contains 3,000 images. The checkpoint score below refers to that split.

- [Vegetable Image Dataset on Kaggle](https://www.kaggle.com/datasets/misrakahmed/vegetable-image-dataset)
