# WX-App

This is the parent repository for my wx-app project which serves as a generic example of a microservice style application deployed on Kubernetes and developed as a poly-repo codebase. It is a work in progress

# Components

## [wx-frontend](https://github.com/dword4/wx-frontend)

This is the way a web browser driven by a human would interact with the project, it presents a simple interface to input a zip code and get the current weather for that location

## [wx-rest-api](https://github.com/dword4/wx-rest-api)

Serves the same general purpose as the wx-frontent code except it presents everything in JSON format to facilitate other applications consuming the information

## [wx-geocode](https://github.com/dword4/wx-geocode)

Utilizes the pgeocode library to provide a geolocation service for both wx-frontend and wx-rest-api to use.
