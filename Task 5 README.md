# Weather App with Live OpenWeather API

## Project Description
The Weather Application is a Python command-line program that retrieves current weather information and forecast details for a selected city using the OpenWeather API.

It displays temperature, feels-like temperature, humidity, atmospheric pressure, wind speed, and weather conditions.

## Features
- Retrieve current weather information.
- Search weather by city name.
- Display temperature in Celsius.
- Display humidity and atmospheric pressure.
- Display wind speed and weather conditions.
- Retrieve five-day forecast information.
- Process JSON API responses.
- Handle API and network errors.
- Interactive command-line interface.

## Technologies Used
- Python 3
- OpenWeather API
- Requests library
- JSON
- Exception handling
- Functions

## Requirements
- Python 3 installed.
- Internet connection.
- OpenWeather API account and API key.
- VS Code, Python IDLE, or another Python editor.

## Installation

Install the required library:

    pip install requests

## API Key Setup
1. Visit https://openweathermap.org/api
2. Create an account.
3. Obtain an API key.
4. Enter the API key when the program requests it.

Alternatively, configure the environment variable:

    OPENWEATHER_API_KEY

## How to Run
1. Save the program as `weather_app.py`.
2. Install the requests library.
3. Open the terminal in the program directory.
4. Execute:

   python weather_app.py

5. Enter the API key if requested.
6. Select current weather or five-day forecast.
7. Enter the city name.
8. View the retrieved weather information.

## API Endpoints
- Current Weather:
  https://api.openweathermap.org/data/2.5/weather

- Five-Day Forecast:
  https://api.openweathermap.org/data/2.5/forecast

## Expected Outcome
The application retrieves weather information from OpenWeather and displays current conditions and forecast details for the selected city.

## Note
A valid API key and internet connection are required. API availability and access depend on the account's current subscription and service limits.

## Conclusion
This project demonstrates REST API integration, HTTP requests, JSON response processing, and the development of a real-world Python application.

## Author
M. Ayshwarya
