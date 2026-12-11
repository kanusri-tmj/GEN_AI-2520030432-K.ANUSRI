# Cosine Similarity – Document Similarity Checker

## About the Project

This project is designed to find how closely a search query matches a set of documents. It uses **Cosine Similarity** to compare the text and identify which document is most relevant to the given query.

In simple words, you enter a sentence or topic, and the program checks which document is most similar to it.

## How It Works

1. The program starts with a collection of sample documents.
2. The user enters a search query.
3. TF-IDF converts the text into numerical vectors.
4. Cosine Similarity compares the query with each document.
5. Similarity scores are displayed for all documents.
6. The program identifies and displays the most relevant document.

## Technologies Used

- Python
- Google Colab / Jupyter Notebook
- Scikit-learn
- TF-IDF Vectorizer
- Cosine Similarity

## Sample Output

For the search query **"Python for machine learning"**, the program compares five documents and displays their similarity scores.

The most relevant document is:

"Python is used for machine learning"

## How to Run

1. Open the notebook in Google Colab or Jupyter Notebook.
2. Make sure Scikit-learn is installed.
3. Run the code.
4. Enter your search query when prompted.
5. View the similarity scores and the most relevant document.

## Project Outcome

The project successfully compares text documents with a user-entered query and identifies the closest match using Cosine Similarity.

## Conclusion

This project demonstrates how text similarity can be calculated using Python. It also shows how techniques like TF-IDF and Cosine Similarity can help in finding relevant information from multiple documents.
