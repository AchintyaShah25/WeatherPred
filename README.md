# WeatherPred

## TL;DR
A short script that calls the OpenWeatherMap One Call API for a fixed location and checks the hourly forecast for rain, to decide whether you need an umbrella.

## What
`main.py` requests the hourly forecast for a hard-coded latitude and longitude, collects each hour's weather condition ID and prints the list. It sets `umbrella = True` if any ID is below 700. In OpenWeatherMap's codes, IDs under 700 are thunderstorm, drizzle, rain or snow.

## Why
A learning project built while following Angela Yu's *100 Days of Code: The Complete Python Pro Bootcamp*, to practise calling a REST API with parameters and parsing the JSON response.

## How

### Data
- Live response from `https://api.openweathermap.org/data/2.8/onecall`. The script uses the `hourly[*].weather[0].id` field.
- Location: `MY_LAT = 36.335880`, `MY_LNG = -92.387500` (set in `main.py`). An earlier location is left commented out.

### Approach
1. Send a `GET` request to the One Call endpoint with `lat`, `lon` and `appid`.
2. Pull the condition ID for each hourly entry.
3. Set `umbrella = True` if any ID is `< 700`.

### Tech stack
Python 3.11 (from the PyCharm project config), requests.

## Results
No saved output. The script prints the list of hourly condition IDs. It computes `umbrella` but never prints it or uses it.

## How to run
There is no requirements file in the repo. These dependencies come from the imports:

```bash
pip install requests
```

1. Get an OpenWeatherMap API key with One Call access.
2. Replace `API_ID = "API_KEY"` in `main.py` with your key. Better: read it from an environment variable, and don't commit it.
3. Optionally change `MY_LAT` and `MY_LNG`.
4. Run `python main.py`.

## Links
- Repo: https://github.com/AchintyaShah25/WeatherPred
- OpenWeatherMap One Call API: https://openweathermap.org/api/one-call-api
