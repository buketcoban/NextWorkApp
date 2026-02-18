# NextWorkApp — Docker + Elastic Beanstalk Demo

A minimal containerized web app used to practice deploying a custom Docker image on **AWS Elastic Beanstalk**.

If the page renders the message below, it confirms Elastic Beanstalk successfully deployed my image.

## Files
- `Dockerfile` — builds the container image
- `index.html` — simple verification page

## Run locally
Build:
    docker build -t nextworkapp .

Run:
    docker run --rm -p 8080:80 nextworkapp

Open:
    http://localhost:8080
