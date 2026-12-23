# Transcrever áudio para texto

Programa com janela simples que transforma áudio em texto **no próprio computador**. O áudio não é enviado para a internet.

![Janela do programa com um áudio transcrito](docs/tela.png)

## O que faz

- Lê `.mp3`, `.wav`, `.m4a`, `.ogg`, `.flac`, `.mp4` e `.webm`.
- Transcreve em português com o [Whisper](https://github.com/openai/whisper).
- Salva o `.txt` na mesma pasta do áudio.
- Permite copiar o texto, salvar em outro lugar e abrir a pasta.

## Instalar

1. Python 3, com `tkinter` (já vem no instalador do Windows).
2. **ffmpeg**, que abre os arquivos de áudio:
   - Windows: `winget install Gyan.FFmpeg`
   - Linux: `sudo apt install ffmpeg`
   - Mac: `brew install ffmpeg`
3. As bibliotecas. O download é grande e pode demorar:

```bash
git clone https://github.com/Cor4l92/transcrever-audio-para-txt.git
cd transcrever-audio-para-txt
pip install -r requirements.txt
```

## Usar

```bash
python transcrever_audio.py
```

Escolha o áudio, o modelo e clique em **Transcrever Agora**.

| Modelo | Quando usar |
| --- | --- |
| Rápido (base) | Áudio curto e limpo |
| Equilibrado (small) | Uso do dia a dia |
| Preciso (medium) | Áudio longo ou com ruído. É o mais lento |

Na primeira vez que usar cada modelo, o Whisper baixa o arquivo dele. Depois disso, funciona sem internet.

## Como funciona

A transcrição roda em uma tarefa separada, para a janela não travar. Quando termina, o texto aparece na tela e é salvo sozinho.
