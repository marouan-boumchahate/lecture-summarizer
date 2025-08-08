# Lecture Summarizer 🎓

An intelligent lecture summarization tool that converts audio recordings of lectures into detailed, structured summaries using OpenAI's Whisper for transcription and Meta's Llama 3.1 for intelligent summarization.

## Features

- **Audio Transcription**: Converts lecture audio files to text using OpenAI's Whisper-1 model
- **Intelligent Summarization**: Uses Meta-Llama-3.1-8B-Instruct to generate comprehensive lecture summaries
- **Structured Output**: Produces well-organized markdown summaries with:
  - Lecture title
  - Description
  - Subtitles and sections
  - Detailed explanations for each part
  - Conclusion
- **Optimized Performance**: Utilizes 4-bit quantization for efficient GPU memory usage
- **Real-time Streaming**: Shows summary generation in real-time

## Prerequisites

- Google Colab environment (recommended)
- CUDA-compatible GPU
- OpenAI API key
- Hugging Face token with access to Llama models

## Installation

1. Install required packages:
```bash
!pip install -q --upgrade torch==2.5.1+cu124 torchvision==0.20.1+cu124 torchaudio==2.5.1+cu124 --index-url https://download.pytorch.org/whl/cu124
!pip install -q requests bitsandbytes==0.46.0 transformers==4.48.3 accelerate==1.3.0 openai
```

2. Set up your API credentials in Google Colab secrets:
   - `HF_TOKEN`: Your Hugging Face token
   - `OPENAI_API_KEY`: Your OpenAI API key

## Usage

1. **Setup and Authentication**:
```python
from huggingface_hub import login
from google.colab import userdata
from openai import OpenAI

# Authenticate with Hugging Face
hf_token = userdata.get('HF_TOKEN')
login(hf_token, add_to_git_credential=True)

# Setup OpenAI client
openai_api_key = userdata.get('OPENAI_API_KEY')
openai = OpenAI(api_key=openai_api_key)
```

2. **Summarize a Lecture**:
```python
# Simply provide the path to your audio file
summarize('./your_lecture_audio.mp3')
```

## How It Works

1. **Audio Transcription**: The `audToTrans()` function uses OpenAI's Whisper-1 model to convert audio to text
2. **Prompt Generation**: The `generatePrompt()` function creates a structured prompt for the summarization model
3. **Summary Generation**: The `summarize()` function uses Llama 3.1 with 4-bit quantization to generate detailed summaries
4. **Real-time Output**: Results are streamed and displayed in markdown format

## Model Configuration

- **Transcription Model**: OpenAI Whisper-1
- **Summarization Model**: Meta-Llama-3.1-8B-Instruct
- **Quantization**: 4-bit with double quantization for memory efficiency
- **Compute Type**: bfloat16 for optimal performance

## Example Output Structure

The tool generates summaries with the following structure:

```markdown
# Lecture Title

## Description
Brief overview of the lecture content

## Section 1: Topic Name
Detailed explanation of the first major topic

## Section 2: Another Topic
Detailed explanation of the second major topic

## Conclusion
Key takeaways and summary points
```

## Requirements

- Python 3.7+
- CUDA-compatible GPU (recommended)
- Sufficient GPU memory (4-bit quantization helps reduce requirements)
- Audio files in common formats (mp3, wav, etc.)

## Dependencies

- `torch`: PyTorch framework
- `transformers`: Hugging Face transformers library
- `bitsandbytes`: For model quantization
- `openai`: OpenAI API client
- `accelerate`: For model acceleration
- `requests`: For HTTP requests

## Limitations

- Requires internet connection for API calls
- Audio file size limited by OpenAI's Whisper API constraints
- Processing time depends on audio length and GPU capabilities
- Requires valid API keys for both OpenAI and Hugging Face

## Contributing

Feel free to contribute to this project by:
- Reporting bugs
- Suggesting new features
- Submitting pull requests
- Improving documentation

## Acknowledgments

- OpenAI for the Whisper transcription model
- Meta AI for the Llama 3.1 language model
- Hugging Face for the transformers library and model hosting
- Google Colab for providing the development environment

---

**Note**: This tool is designed for educational purposes and works best with clear, structured lecture recordings. Ensure you have proper permissions before processing any audio content.
