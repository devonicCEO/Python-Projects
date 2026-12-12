# Python Projects

A collection of small Python tools and apps: desktop utilities, a Telegram bot and computer-vision experiments. Each project has its own folder and README.

| Project | What it does | Built with |
| --- | --- | --- |
| [CodeSnap](CodeSnap/) | Turns code from the clipboard into a syntax-highlighted PNG | Pillow, Pygments, rich |
| [DevonicCEObot](DevonicCEObot/) | Telegram bot that posts trading signals and daily summaries to a channel | python-telegram-bot |
| [Gesture Volume Control](Gesture-Volume-Control/) | Controls Windows volume with hand gestures through the webcam | OpenCV, MediaPipe, pycaw |
| [Devonic VPN](VPN/) | Terminal tool that finds a working free proxy and routes traffic through it | requests, colorama |

## Getting started

```bash
git clone https://github.com/devonicCEO/Python-Projects.git
cd Python-Projects/<project-folder>
pip install -r requirements.txt
```

Then follow the README inside that project's folder.

## Requirements

Python 3.9 or newer. Gesture Volume Control only works on Windows.
