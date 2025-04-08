# STT - LLM - TTS Demo

### Speech To Text:
- whisper.cpp (build -> executable) [GPU]
- Press to talk -> Press to stop
- audio file -> text file

### LLM:
- Server: mistral-small-25b
- Request -> Response

### Text To Speech:
- CoquiTTS (docker server)
- Request (LLM content) -> Response (wav file)

[Video](https://1drv.ms/v/c/93d7d9f3e0be7391/EZX-mDqb8O9JhIQwyuw1M0cBXs8eTuFnmHrjfMyYtSJYJw?e=MwS0Pm)

## Probleme:
- Bisher nur Englisch
- TTS große Latenz bei langen Texten -> Lösung: In Sätze splitten
- CoquiTTS auf GPU laufen lassen [TTS auf Server verlegen]


