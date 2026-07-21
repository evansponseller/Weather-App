# Weather App

A simple desktop weather application built with **PyQt5** and the **OpenWeatherMap API**. Enter a city name and it displays the current temperature, a weather-condition emoji, and a short description.

![Python](https://img.shields.io/badge/Python-3.13-blue) ![PyQt5](https://img.shields.io/badge/GUI-PyQt5-green)

## Features

- Clean, centered Qt GUI with large, readable typography
- Live weather lookup by city name via the OpenWeatherMap API
- Temperature shown in Fahrenheit
- Weather-condition emoji (☀️ 🌧️ ⛈️ ❄️ …) mapped from the API weather code
- Friendly, specific error messages for network issues and HTTP status codes (400, 401, 404, 500, etc.)

## Requirements

- Python 3.10+ (uses `match`/`case`; developed on 3.13)
- [PyQt5](https://pypi.org/project/PyQt5/)
- [requests](https://pypi.org/project/requests/)

Install dependencies:

```bash
pip install -r requirements.txt
```

## Setup

This app requires a free API key from [OpenWeatherMap](https://openweathermap.org/api). The key is read from the `OPENWEATHER_API_KEY` environment variable — it is **not** hardcoded in the source.

**Windows (PowerShell):**
```powershell
$env:OPENWEATHER_API_KEY = "your_api_key_here"
```

**macOS / Linux:**
```bash
export OPENWEATHER_API_KEY="your_api_key_here"
```

To set it permanently, add it to your system environment variables (Windows) or your shell profile (`~/.bashrc`, `~/.zshrc`).

## Usage

```bash
python Weather.py
```

1. Type a city name into the input field.
2. Click **Get Weather**.
3. View the temperature, emoji, and description.

## Project Structure

```
.
├── Weather.py         # The application (GUI + API logic)
├── requirements.txt   # Python dependencies
├── .gitignore
└── README.md
```

## License

Released under the [MIT License](LICENSE).
