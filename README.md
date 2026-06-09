# Simple Chatbot with Open-Source LLMs using Python and Hugging Face

A straightforward implementation of a chatbot powered by open-source Large Language Models (LLMs) using Python and the Hugging Face library.

## Overview

This project demonstrates how to build a functional chatbot using open-source LLMs from the Hugging Face Hub. It provides a simple yet effective way to interact with pre-trained language models without requiring extensive setup or expensive API calls.

## Features

- 🤖 **Open-Source LLMs**: Leverage state-of-the-art open-source language models
- 🚀 **Easy to Use**: Simple and intuitive API for chatbot interactions
- 🔧 **Customizable**: Easily configure model parameters and behavior
- 💻 **Python-Based**: Pure Python implementation for easy understanding and modification

## Requirements

- Python 3.8+
- Hugging Face Transformers library
- PyTorch or TensorFlow (depending on your model choice)
- Additional dependencies as specified in `requirements.txt`

## Installation

1. Clone this repository:
   ```bash
   git clone https://github.com/zaimfazal/Simple-Chatbot-with-Open-Source-LLMs-using-Python-and-Hugging-Face.git
   cd Simple-Chatbot-with-Open-Source-LLMs-using-Python-and-Hugging-Face
   ```

2. Create a virtual environment (recommended):
   ```bash
   python -m venv venv
   source venv/bin/activate  # On Windows: venv\Scripts\activate
   ```

3. Install dependencies:
   ```bash
   pip install -r requirements.txt
   ```

## Usage

To run the chatbot:

```bash
python main.py
```

Follow the on-screen prompts to interact with the chatbot. Type your questions or statements, and the model will generate responses.

### Example Interaction

```
You: Hello, how are you?
Chatbot: I'm doing well, thank you for asking! How can I help you today?

You: What can you tell me about Python?
Chatbot: Python is a high-level programming language known for its simplicity and readability...
```

## Configuration

You can customize the chatbot behavior by modifying the configuration in the main script:

- **Model Selection**: Change the model ID from the Hugging Face Hub
- **Temperature**: Adjust response creativity (0.0-1.0)
- **Max Length**: Set maximum response length
- **Other Parameters**: Fine-tune generation parameters as needed

## Supported Models

This project works with various open-source LLMs available on Hugging Face, such as:

- DistilBERT
- GPT-2
- FLAN-T5
- Mistral
- And many others!

Check the [Hugging Face Model Hub](https://huggingface.co/models) for available models.

## Project Structure

```
Simple-Chatbot-with-Open-Source-LLMs-using-Python-and-Hugging-Face/
├── README.md
├── requirements.txt
├── main.py
└── [other files]
```

## Contributing

Contributions are welcome! Feel free to:

- Report bugs and issues
- Suggest improvements and features
- Submit pull requests with enhancements

## License

This project is open-source and available under the MIT License.

## Resources

- [Hugging Face Documentation](https://huggingface.co/docs)
- [Transformers Library](https://huggingface.co/transformers/)
- [Model Hub](https://huggingface.co/models)

## Acknowledgments

This project leverages the excellent work of the Hugging Face community and the developers of open-source language models.

---

For questions or issues, please open an issue on the GitHub repository.
