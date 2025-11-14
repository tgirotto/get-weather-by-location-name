# Get Weather by Location Name

Gets current weather data for a location by name. This composition action combines the OpenWeather geocoding and current weather APIs to provide a simple interface for getting weather information using just a location name.

## Usage

The action expects a JSON object with weather configuration:

```json
{
  "weather_config": {
    "location_name": "London",
    "open_weather_api_key": "your-openweather-api-key"
  }
}
```

### Parameters

- `weather_config` (WeatherConfig, required): Configuration object containing:
  - `location_name` (string, required): Name of the location to get weather for (e.g., "London", "New York", "Tokyo", "Paris")
  - `open_weather_api_key` (string, required): Your OpenWeather API key

### WeatherConfig Type

```typescript
{
  location_name: string;
  open_weather_api_key: string;
}
```

## Output

The action returns a simplified `CustomWeatherResponse` object with location name and weather description:

```json
{
  "response": {
    "location_name": "London",
    "weather": "clear sky"
  }
}
```

### CustomWeatherResponse Type

```typescript
{
  location_name: string;
  weather: string;  // Weather condition description (e.g., "clear sky", "light rain")
}
```

## How It Works

This is a composition action that combines two OpenWeather actions:

1. **Step 1: Get Coordinates** - Uses `openweather-coordinates-by-location-name` to convert the location name into latitude and longitude coordinates
2. **Step 2: Get Weather** - Uses `openweather-current-weather` with the coordinates to retrieve current weather data

The action simplifies the output to just the location name and weather description, making it easy to use when you only need basic weather information.

## Features

- ✅ Simple interface - just provide a location name
- ✅ Automatically handles coordinate lookup
- ✅ Returns simplified weather information
- ✅ Composition action that combines geocoding and weather APIs
- ✅ Built on `openweather-coordinates-by-location-name` and `openweather-current-weather`

## Getting an OpenWeather API Key

1. Sign up at [OpenWeather](https://openweathermap.org/api)
2. Navigate to your API keys section
3. Generate a new API key
4. Use the API key in the `open_weather_api_key` field

## Example

```json
{
  "weather_config": {
    "location_name": "Tokyo",
    "open_weather_api_key": "your-api-key-here"
  }
}
```

This will:
1. Look up coordinates for "Tokyo"
2. Get current weather for those coordinates
3. Return a simplified response with location name and weather description

## Test

### Using the Starthub CLI

First, make sure the Starthub server is running:

```bash
starthub start
```

Then test the action using the CLI:

```bash
starthub run starthubhq/get-weather-by-location-name:0.0.1
```

The CLI will prompt you for the input values, or you can pipe JSON input:

```bash
echo '[{
  "location_name": "London",
  "open_weather_api_key": "your-api-key-here"
}]' | starthub run starthubhq/get-weather-by-location-name:0.0.1
```

### Using curl (API endpoint)

You can also test directly against the API endpoint:

```bash
curl -X POST http://localhost:3000/api/run \
  -H "Content-Type: application/json" \
  -d '{
    "action": "starthubhq/get-weather-by-location-name:0.0.1",
    "inputs": [{
      "location_name": "Paris",
      "open_weather_api_key": "your-api-key-here"
    }]
  }'
```

**Note:** The `inputs` parameter is an array where the first element is the `WeatherConfig` object (not wrapped in `weather_config`).

### Expected Output

```json
[{
  "location_name": "Paris",
  "weather": "light rain"
}]
```

## Use Cases

This action is perfect for:
- Simple weather queries by location name
- Applications that only need basic weather information
- Workflows that want to avoid handling coordinates manually
- Quick weather lookups without needing detailed meteorological data

## Getting More Detailed Weather Data

If you need more comprehensive weather information (temperature, humidity, wind speed, etc.), consider using:
- `openweather-current-weather` directly with coordinates
- Or combine `openweather-coordinates-by-location-name` and `openweather-current-weather` in your own composition

