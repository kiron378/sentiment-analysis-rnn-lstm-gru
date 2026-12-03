# sentiment-analysis-rnn-lstm-gru
Comparing SimpleRNN, LSTM and GRU in TensorFlow/Keras for 3-class movie review sentiment classification (Negative/Neutral/Positive) on the SST-5 dataset.


# Sentiment Analysis with RNN, LSTM and GRU

This project classifies movie review sentences as **Negative**, **Neutral** or **Positive**
and compares three recurrent architectures: **SimpleRNN**, **LSTM** and **GRU**.

- **Dataset:** Stanford Sentiment Treebank (SST-5) via Hugging Face (`SetFit/sst5`), with the 5 labels merged into 3 classes
- **Preprocessing:** text cleaning (negation kept), `TextVectorization` (10,000-word vocabulary, sequence length 50)
- **Training:** class weights for the smaller Neutral class, early stopping on validation loss
- **Evaluation:** accuracy, precision, recall, F1 and confusion matrices
- **Stack:** Python, TensorFlow/Keras, scikit-learn, pandas, Matplotlib

## Run
Open the notebook in Google Colab and run all cells (`pip install datasets` is included).
