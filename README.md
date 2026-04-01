# API Security Project

## Overview

This project demonstrates how to securely use the OpenWeather API in a Python application. The API key is stored securely in a `.env` file instead of being hardcoded in the source code. The program also handles API errors properly and protects user privacy.

## Features

* Secure API key storage using environment variables
* Graceful handling of API rate limit errors (HTTP 429)
* Protection of user location privacy by avoiding logging city names

## Files in this Repository

* **weather.py** – Python script that fetches weather data from the API
* **.env.example** – Sample environment file showing how to store the API key
* **.gitignore** – Prevents sensitive files like `.env` from being uploaded
* **README.md** – Documentation of the project

## Answers

**1. What are the real-world consequences of exposing an API key on GitHub?**
If an API key is exposed publicly, attackers can misuse it to make unauthorized API requests. This can lead to service abuse, exceeding usage limits, unexpected financial costs, and potential security risks for the company.

**2. Why does the company's privacy policy prohibit logging city names?**
City names represent user location data, which is considered sensitive information. Logging such data can violate privacy principles such as data minimization under regulations like GDPR, which require organizations to collect and store only necessary user data.
