# Experiment 10: BERT vs GPT-2 vs Flan-T5

## About the Project
This project is a simple web-based application that compares three different Transformer models: BERT, GPT-2, and Flan-T5.

The main aim is to understand how these models process text and generate answers differently. Users can enter a question or sentence and see how all three models respond.

## Models Used
- **BERT:** Predicts missing words in a sentence using the `[MASK]` feature.
- **GPT-2:** Generates text by predicting the next words in a sequence.
- **Flan-T5:** Understands instructions and generates answers based on the given input.

## Features
- Compare the outputs of three Transformer models.
- Enter custom questions and sentences.
- Provide additional context to help the models answer.
- View the response time of each model.
- Test the models using a set of predefined questions.
- View a basic performance score for each model.

## Technologies Used
- Python
- FastAPI
- HTML and CSS
- JavaScript
- Hugging Face Transformers
- PyTorch

## Project Structure
```text
exp10_web/
│
├── app.py
├── requirements.txt
│
└── static/
    └── index.html
```

## How to Run the Project

1. Download or extract the project folder.
2. Open the project folder in VS Code or a terminal.
3. Install the required libraries:

```bash
pip install -r requirements.txt
```

4. Start the application:

```bash
python app.py
```

5. Open your browser and visit:

```text
http://127.0.0.1:8000
```

6. Enter a question or sentence and click **Ask the models** to compare their responses.

The models are downloaded and loaded when the server starts, so the first run may take some time.

## API Documentation

FastAPI also provides automatic API documentation. To access it, open:

```text
http://127.0.0.1:8000/docs
```

## Expected Outcome
The application helps us compare how BERT, GPT-2, and Flan-T5 handle text differently by displaying their outputs, input details, and response times through a simple web interface.

## Conclusion
Through this experiment, we get a better understanding of the three Transformer architectures and how their approaches to processing and generating text differ.
