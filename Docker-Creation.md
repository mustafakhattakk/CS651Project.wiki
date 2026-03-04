# Docker Creation + Deployment Document (PDF):
[Docker Creation & EC2 Deployment Screenshots](https://github.com/mustafakhattak/CS651Project1/blob/main/Group6%20-%20Project%201%20(Documentation).pdf)
/Group6 - Project 1 (Documentation).pdf)

## Summary:

Built a Docker image using nginx:alpine serving the static site from /usr/share/nginx/html.

Built and pushed to Docker Hub: mustafakhattak/visionforge-site:latest

Deployed to AWS EC2 by pulling the image and running it on port 80.

Verified live site at the EC2 public IPv4 URL.

## AWS Evidence Included:

EC2 console screenshot (instance running + public IPv4)

Terminal screenshots (docker pull/run + docker ps)

Browser screenshot showing live URL loading on EC2