Gemini said
Project Summary: Sentiment Analysis System (SST-3 & Bakeoff)
1. Overview
This system is designed for a ternary sentiment classification task (Positive, Negative, Neutral). The primary objective was to build a robust model capable of performing well across two distinct domains:

SST-3: Movie reviews.

Bakeoff: A newer dataset consisting of restaurant reviews (Domain Shift).

2. System Architecture
The system leverages a hybrid approach, combining Large Language Models (LLMs) with Recurrent Neural Networks (RNNs):

Feature Extraction (BERT): Instead of static embeddings (like GloVe), the system utilizes bert-base-uncased to extract Contextual Embeddings for each token. These representations are pulled from the last hidden state to capture deep semantic meaning.

Classifier (RNN): A TorchRNNClassifier processes the sequence of BERT embeddings. This allows the model to learn temporal dependencies and the flow of sentiment throughout the sentence.

3. Training Strategy
To handle the challenge of shifting from movie reviews to restaurant reviews, the following strategies were implemented:

Mixed Training: A portion of the bakeoff_dev (restaurant) data was added to the standard sst_train (movie) set to improve the model's adaptability to the restaurant domain.

Hyperparameter Tuning: A grid search was conducted using 3-fold cross-validation, focusing on:

Bidirectional vs. Unidirectional RNNs.

Varying the number of layers (num_layers).

Adjusting hidden dimensions and activation functions (ReLU vs. Tanh).

4. Performance & Best Configuration
The optimal performance was achieved with the following hyperparameters:

Bidirectional: True

Number of Layers: 2

Hidden Dimension: 200

Activation: ReLU

Peak Score (Macro-F1): 0.619

5. Final Execution
The final model was re-trained on the combined total of all available data (sst_train, sst_dev, and bakeoff_dev) to maximize learning before generating the final cs224u-sentiment-bakeoff-entry.csv submission file.
