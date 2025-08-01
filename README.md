# 🖼️ Image Caption Generator

A deep learning-based project that automatically generates captions for images. It combines **Convolutional Neural Networks (CNN)** for extracting image features and **Recurrent Neural Networks (RNN)** with **LSTM** layers for generating meaningful textual descriptions.

---

## 📌 Project Objective

To build a model that can understand the content of an image and describe it in a human-like sentence. This project is useful for applications in accessibility, social media automation, and content tagging.

---

## 🧠 Model Architecture

- **CNN** (InceptionV3 or VGG16): Used to extract features from input images.
- **LSTM**: Takes extracted image features and a sequence of words to predict the next word.
- **Tokenizer & Word Embeddings**: Convert text to sequences and apply pre-trained embeddings (like GloVe).

---

## 🗂️ Dataset

- **Dataset Used**: [Flickr8k](https://www.kaggle.com/datasets/adityajn105/flickr8k)
- Contains 8,000 images with five different captions per image.

---

## 💻 Tech Stack

| Tool         | Usage                            |
|--------------|----------------------------------|
| Python       | Programming language             |
| TensorFlow/Keras | Model training & evaluation  |
| NumPy, Pandas | Data handling                   |
| Matplotlib   | Visualization                    |
| NLTK         | Text preprocessing               |
| OpenCV/PIL   | Image loading & processing       |

---

## 📁 Folder Structure


image-caption-generator/
│
├── data/ # Images and captions
├── model/ # Saved models
├── captions.txt # Caption annotations
├── image_caption_generator.ipynb# Main notebook
├── utils.py # Preprocessing and helper functions
├── requirements.txt # Python packages
└── README.md # Project documentation


🧪 Model Evaluation

    BLEU Score (for caption quality)

    Validation loss/accuracy

    Sample caption generation vs actual caption


✅ Future Enhancements

    Train on larger datasets (e.g., MS-COCO)

    Deploy via a web app using Flask or Streamlit

    Add voice narration for accessibility
