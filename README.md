Weather Oracle (NASA API Application)

Project Overview
Weather Oracle is a full-stack web application that leverages NASA's public APIs to estimate the monthly probabilities of extreme weather events, specifically extreme heat and heavy rainfall. Designed with a focus on data preprocessing and efficient caching, the system translates complex meteorological data into interactive visualizations and actionable travel recommendations for any given location.

Key Features
- NASA API Integration: Fetches raw meteorological and climate data directly from NASA's public API endpoints.
- Data Preprocessing and Caching: Implements an efficient backend caching mechanism to store API responses. This minimizes redundant network requests, drastically reduces latency, and ensures the application remains responsive even with heavy data payloads.
- Interactive Frontend: Features a dynamic, user-friendly interface built with HTML, CSS, and JavaScript. Users can input a specific location and view detailed weather forecasts.
- Data Visualization: Utilizes interactive charts and map visualizations to display weather trends, probability percentages, and geographic data clearly.
- Actionable Insights: Translates raw statistical data into practical travel recommendations, helping users determine the safest and most optimal times to visit a specific region.

Tech Stack
- Backend: C# / .NET
- Frontend: HTML5, CSS3, JavaScript
- External API: NASA API
- Data Handling: REST API integration, JSON parsing, Data caching

System Architecture and Workflow
1. User Request: The user enters a target location and desired month on the frontend interface.
2. Backend Processing: The C# backend receives the request. It first checks the local cache to see if data for that specific location and timeframe has already been fetched.
3. API Communication: If the data is not cached, the backend constructs a request to the NASA API, retrieves the JSON payload, and parses the necessary meteorological parameters.
4. Caching: The parsed data is saved to the cache to speed up future requests.
5. Analysis: The backend analyzes the data against historical thresholds to calculate the probability of extreme heat or heavy rainfall.
6. Frontend Rendering: The calculated probabilities and raw data are sent back to the frontend, where JavaScript renders interactive charts, updates the map visualization, and displays the final travel recommendations.

Setup and Installation

Prerequisites
- .NET SDK installed on your machine
- A modern web browser
- Internet connection for initial API requests to NASA

Steps
1. Clone the repository to your local machine.
2. Open the weather-oracle.sln file in Visual Studio or your preferred C# IDE.
3. Build the solution to restore necessary dependencies.
4. Run the application. The backend server will start, and the frontend interface will be accessible via your local browser.
5. Enter a location to view the estimated weather probabilities and travel recommendations.

Developed by Mennatullah Mahmoud (https://github.com/mennatullahmahmoud06-del) as a full-stack development project demonstrating API integration, data caching, and frontend visualization.
