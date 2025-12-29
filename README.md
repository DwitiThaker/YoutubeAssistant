<div align="center">
  <h1 align="center">YoutubeAssistant</h1>
  <p align="center">
    An AI-powered assistant that summarizes and answers questions about YouTube videos using Google Gemini.
    <br />
    <a href="https://github.com/DwitiThaker/YoutubeAssistant"><strong>Explore the Code »</strong></a>
    <br /><br />
    <a href="https://github.com/DwitiThaker/YoutubeAssistant/issues/new">Report Bug</a>
    -
    <a href="https://github.com/DwitiThaker/YoutubeAssistant/issues/new">Request Feature</a>
  </p>
</div>

## About The Project

YoutubeAssistant allows users to interact with YouTube videos without watching them fully.
By extracting and processing transcripts, the app enables:

* Natural language questions about a video's content
* Full-length intelligent summarization
* Retrieval of relevant transcript segments for accuracy

This project uses **Google Gemini** as its core LLM ensuring fast, modern, and context-aware reasoning.

<p align="right">(<a href="#readme-top">back to top</a>)</p>

## Features

* Automatic YouTube transcript extraction
* Gemini-powered summarization and Q&A
* Vector search for context-aware responses
* Streamlit interface (if enabled in your repo)
* Fast setup and usage

<p align="right">(<a href="#readme-top">back to top</a>)</p>

## Built With

* Python
* **Google Gemini API**
* **LangChain** for vector store and retrieval pipeline
* FAISS
* youtube-transcript-api
* Streamlit (optional UI)

<p align="right">(<a href="#readme-top">back to top</a>)</p>

## Getting Started

This guide will help you run the application locally.

### Prerequisites
Ensure you have:

* Python 3.9+ installed
* A valid **Google Gemini API key**
  Create one at: https://makersuite.google.com/app/apikey

Install dependencies:

```sh
pip install -r requirements.txt

```

### Environment Setup

Create a `.env` file in the root with:

```
GEMINI_API_KEY=your_gemini_key_here

```

### Running the App

If running as a Streamlit app:

```
streamlit run main.py

```

Otherwise:

```
python main.py

```

Then:

1.  Paste a YouTube Video URL

2.  Ask questions or request a summary

3.  View instant AI responses

Example Code
------------

```
from langchain_helper import create_db_from_youtube_video_url, get_response_from_query

db = create_db_from_youtube_video_url("https://www.youtube.com/watch?v=YOUR_VIDEO_ID")
response, docs = get_response_from_query(db, "Give me 5 key takeaways")
print(response)

```

Roadmap
-------

-   Add audio-to-transcript support for videos without captions

-   Export summaries to PDF

-   Support for multiple LLM models

-   Automatic time-stamped highlights

-   Deploy as a hosted web app

Contributing
------------

Contributions make the open source community great.

1.  Fork the repository

2.  Create a feature branch (`git checkout -b feature/MyFeature`)

3.  Commit changes (`git commit -m "Add MyFeature"`)

4.  Push to your branch (`git push origin feature/MyFeature`)

5.  Open a Pull Request

License
-------

Distributed under the MIT License.\
See `LICENSE` for more information.

Contact
-------

Author: **Dwiti Thaker**\
Project Repo: <https://github.com/DwitiThaker/YoutubeAssistant>

* * * * *
