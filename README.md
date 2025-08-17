# Route Finder

<p align="center">
  <img src="https://img.shields.io/badge/Python-3776AB?logo=python&logoColor=white" alt="Python" />
  <img src="https://img.shields.io/badge/Streamlit-FF4B4B?logo=streamlit&logoColor=white" alt="Streamlit" />
  <img src="https://img.shields.io/badge/Folium-43AA8B?logo=leaflet&logoColor=white" alt="Folium" />
  <img src="https://img.shields.io/badge/OpenRouteService-006699?logo=openstreetmap&logoColor=white" alt="OpenRouteService" />
</p>

Route Finder is a Streamlit web application that helps you find routes and distances between two locations using the [OpenRouteService API](https://openrouteservice.org/). The app supports multiple travel modes (Car, Walk, Bike) and displays the route on an interactive map.

## Features

- Enter any city name or address as origin and destination
- Choose travel mode: Car, Walk, or Bike
- View the route and distance on an interactive map (powered by Folium)
- Download the route as an HTML file

## Tech Stack

- **Python** ![Python](https://img.shields.io/badge/-Python-3776AB?logo=python&logoColor=white)
- **Streamlit** ![Streamlit](https://img.shields.io/badge/-Streamlit-FF4B4B?logo=streamlit&logoColor=white)
- **Folium** ![Folium](https://img.shields.io/badge/-Folium-43AA8B?logo=leaflet&logoColor=white)
- **OpenRouteService API** ![OpenRouteService](https://img.shields.io/badge/-OpenRouteService-006699?logo=openstreetmap&logoColor=white)

## Requirements

- Python 3.7+
- [Streamlit](https://streamlit.io/)
- [Folium](https://python-visualization.github.io/folium/)
- [streamlit-folium](https://github.com/randyzwitch/streamlit-folium)
- [requests](https://docs.python-requests.org/en/latest/)

## Installation

1. **Clone the repository:**
    ```sh
    git clone https://github.com/shettysushanth933/route-finder.git
    cd route-finder
    ```

2. **Install dependencies:**
    ```sh
    pip install -r requirements.txt
    ```

3. **Set up your OpenRouteService API key:**
    - Create a file at `.streamlit/secrets.toml`
    - Add your API key:
        ```toml
        ORS_API_KEY = "your_openrouteservice_api_key_here"
        ```

## Usage

Run the app with:

```sh
streamlit run app.py
```

- Enter your origin and destination.
- Select your travel mode.
- Click "Get Directions" to view the route and distance.
- Download the directions as an HTML file if desired.

## Notes

- Your API key is kept private using Streamlit's secrets management.
- The app uses the OpenRouteService API for geocoding and routing.

## License

MIT License

---

*Built with [Streamlit](https://streamlit.io/)