# AI Speech Analyzer🎙️🤖

An end-to-end Generative AI application that transcribes audio files and utilizes Large Language Models (LLMs) to perform intelligent analysis, summarization, and key-point extraction.

## 🚀 Features
- **Speech-to-Text:** Powered by OpenAI's Whisper Tiny model via Hugging Face Transformers.
- **Intelligent LLM Analysis:** Integrates Meta Llama 4 (`llama-4-maverick-17b`) via IBM watsonx.ai.
- **Structured Prompts:** Built with LangChain Prompt Templates and LLMChains for precise contextual parsing.
- **User Interface:** Interactive web-app interface created using Gradio.

## 🛠️ Architecture & Data Flow
1. **Audio Input:** User uploads an `.mp3` audio file through the Gradio UI.
2. **Transcription:** The speech recognition pipeline processes the audio into raw text.
3. **Prompt Engineering:** The text is injected into a specialized Llama-system instruction template.
4. **Insights Generation:** IBM WatsonxLLM processes the formatted prompt and extracts key takeaways.

## 🖥️ Preview
*(Incorporate your screenshot here to showcase the execution!)*
