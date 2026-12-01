# xrwvm-fullstack_developer_capstone

## Project Name: Best Cars Dealership – Full Stack Car Dealership Application

This repository contains the IBM Full Stack Software Developer capstone project.
It is a full-stack web application for a national car dealership network with
branches across the United States.

### Features
- Browse all dealerships and filter them by state
- View dealer details and customer reviews
- Register, log in and log out as a user
- Post reviews for a dealership (with sentiment analysis of the review text)
- Django admin to manage car makes and car models

### Tech Stack
- **Backend:** Django (Python), Node.js / Express microservice with MongoDB
- **Frontend:** React, HTML, CSS, Bootstrap
- **Sentiment analysis:** Flask microservice (NLTK VADER)
- **Deployment:** Docker, Kubernetes, IBM Cloud Code Engine
- **CI/CD:** GitHub Actions (linting)

### Repository Structure
- `server/djangoapp` – Django app (models, views, REST endpoints)
- `server/djangoproj` – Django project settings and URLs
- `server/frontend` – React frontend and static pages (Home, About, Contact)
- `server/database` – Node.js / Express API and MongoDB data
- `server/djangoapp/microservices` – Sentiment analyzer microservice
