# Next Word Prediction using LSTM and RNN

This project is a deep learning-based Natural Language Processing application that predicts the **next word** in a given text sequence. It uses an **LSTM neural network** trained on text data from *Hamlet* and provides an interactive **Streamlit web app** for real-time next-word prediction.

## Project Overview

The goal of this project is to understand how Recurrent Neural Networks and LSTM models can learn patterns from sequential text data. The model takes a sequence of words as input and predicts the most likely next word based on the learned language patterns.

## Features

* Trains an LSTM model for next-word prediction
* Uses tokenization and padded sequences for text preprocessing
* Saves and loads a trained `.h5` deep learning model
* Uses a tokenizer stored as a `.pickle` file
* Provides a Streamlit web app for interactive predictions
* Includes training experiments in a Jupyter Notebook
* Uses early stopping to improve training performance and reduce overfitting

## Tech Stack

* Python
* TensorFlow / Keras
* NumPy
* Pandas
* Scikit-learn
* Matplotlib
* Streamlit
* Pickle
* Jupyter Notebook

## Project Structure

```text
.
├── app.py                                             # Streamlit application
├── experiemnts.ipynb                                  # Model training and experiments notebook
├── hamlet.txt                                         # Text dataset used for training
├── next_word_lstm.h5                                  # Trained LSTM model
├── next_word_lstm_model_with_early_stopping.h5        # LSTM model trained with early stopping
├── tokenizer.pickle                                   # Saved tokenizer
├── requirements.txt                                   # Required Python libraries
└── README.md                                         # Project documentation
```

## How to Run the Project

### 1. Clone the Repository

```bash
git clone https://github.com/Hritik827/next-word-prediction-lstm-rnn.git
cd next-word-prediction-lstm-rnn
```

### 2. Create a Virtual Environment

```bash
python -m venv venv
```

Activate the environment:

For Windows:

```bash
venv\Scripts\activate
```

For Mac/Linux:

```bash
source venv/bin/activate
```

### 3. Install Dependencies

```bash
pip install -r requirements.txt
```

### 4. Run the Streamlit App

```bash
streamlit run app.py
```

After running the command, open the local Streamlit URL shown in your terminal.

## Example Usage

Enter a text sequence such as:

```text
To be or not to
```

The app will predict the most likely next word based on the trained LSTM model.

Example output:

```text
Next word: be
```

## Model Details

The model uses an LSTM architecture to learn word sequence patterns from the training text. The input text is converted into numerical sequences using a tokenizer, padded to a fixed length, and passed into the trained model for next-word prediction.

The model predicts the word with the highest probability from the vocabulary learned during training.

## Learning Outcome

Through this project, I practiced:

* Text preprocessing for NLP
* Tokenization and sequence generation
* Building an LSTM model using TensorFlow/Keras
* Applying early stopping during model training
* Saving and loading trained deep learning models
* Creating an interactive ML application using Streamlit
* Structuring a deep learning project for GitHub

## Future Improvements

* Train the model on a larger dataset
* Add top-3 or top-5 word predictions
* Improve the Streamlit user interface
* Add model performance visualization
* Compare Simple RNN, LSTM, and GRU models
* Deploy the app online using Streamlit Cloud

## Author

Hritik827

## License

This project is for educational and portfolio purposes.
