# Transcribe Assistant

A self-hosted office-efficiency platform that runs entirely on a private GPU server. It turns recordings and documents into usable office output without sending data to third-party clouds.

## Features

- Audio/video transcription with speaker diarization, subtitles and structured meeting minutes (key points, decisions, action items)
- Video-to-audio extraction (MP3/WAV/M4A/FLAC)
- PDF/Word conversion with a fidelity report
- Knowledge-base Q&A over internal documents
- Internal software download center with tag-based browsing
- Role-based access control, admin console and audit logs

## Architecture

- Python + FastAPI backend, SQLite storage, server-rendered web UI
- Local ASR with sherpa-onnx (SenseVoice / Qwen3-ASR / Fun-ASR-Nano) with VAD segmentation and hotword correction
- Local LLM via Ollama for transcript proofreading and summarization, with anti-hallucination guards and extractive fallback
- Long-audio fast path: parallel chunk decoding, WAV caching and resumable jobs

## Roadmap

- Integrate Grok API for transcript proofreading, meeting summarization and document Q&A
- Evaluate Chinese-language accuracy and long-context summarization quality with real meeting recordings
