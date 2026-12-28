# WeatherFit

A web application that provides real-time weather forecasts and personalized outfit recommendations.

WeatherFit allows users to search by region for today's or tomorrow's weather conditions and receive clothing suggestions tailored to temperature, weather status, gender, and preferred style.

---

## Overview & Key Features

- **Location-Based Weather Lookup**: Retrieve real-time current and next-day weather forecasts by region.
- **Condition-Driven Outfit Recommendation**: Generate clothing suggestions based on temperature, weather status, gender, and style preferences.
- **External API Integration**: Combine public meteorological data with map and location services in a Spring Boot backend.

---

## Tech Stack

| Layer | Technologies |
| --- | --- |
| **Frontend** (`WeatherFitFrontend`) | React, Vite, React Router DOM, styled-components, React Hooks, Axios |
| **Backend** (`WeatherFitBackend`) | Spring Boot, Java, Gradle, Spring Web, Spring Data JPA, Validation, Lombok, MySQL |
| **External APIs** | Korea Meteorological Administration (KMA) Weather API, Kakao Map / Local API |

---

## Project Structure

```text
WeatherFit/
├── WeatherFitFrontend/
├── WeatherFitBackend/
├── .gitignore
├── package.json
└── README.md
```

---

## Role & Scope

- **Backend & API Integration**: Built Spring Boot REST endpoints, JPA persistence, and external API integrations (KMA Weather & Kakao Map/Local).
- **Archive Note**: Legacy undergraduate team project preserved for system architecture and external API integration reference.
