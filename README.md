# Hands-On-Labs-Docker

Hands-on Docker lessons, each one a single web page with my own real terminal screenshots . Every lab runs on an **Amazon EC2 instance** (a Linux server rented from AWS) over SSH, so you see exactly what a real server prints, not a toy example.

Start at Lesson 1 and go in order. Each lesson says what the tool is, what the lesson covers, and explains every command as you run it. Click a link in the table to open the lesson.

| # | Lesson | What you'll learn | Link |
|---|--------|-------------------|------|
| 1 | Install Docker | Install and start Docker on an Amazon Linux EC2 server, add your user to the `docker` group and run your first container. | [Open lesson](https://teddymacharia354-code.github.io/Hands-On-Labs-Docker/lesson-1-install-docker.html) |
| 2 | Images and Containers | What an image is, what a container is, and how to pull, run, list, stop and remove them. | [Open lesson](https://teddymacharia354-code.github.io/Hands-On-Labs-Docker/lesson-2-images-and-containers.html) |
| 3 | Write a Dockerfile | Build your own image from a Dockerfile, and see how layers and the build cache speed up rebuilds. | [Open lesson](https://teddymacharia354-code.github.io/Hands-On-Labs-Docker/lesson-3-dockerfile.html) |
| 4 | Volumes | Keep data after a container is deleted by using volumes. | [Open lesson](https://teddymacharia354-code.github.io/Hands-On-Labs-Docker/lesson-4-volumes.html) |
| 5 | Networking | Put containers on a network so they can find each other by name. | [Open lesson](https://teddymacharia354-code.github.io/Hands-On-Labs-Docker/lesson-5-networking.html) |
| 6 | Docker Compose | Describe several containers, their volumes and their network in one file, and start them with one command. | [Open lesson](https://teddymacharia354-code.github.io/Hands-On-Labs-Docker/lesson-6-compose.html) |
| 7 | Environment Variables | Pass settings and secrets into containers with `-e` and `.env` files instead of hard-coding them. | [Open lesson](https://teddymacharia354-code.github.io/Hands-On-Labs-Docker/lesson-7-env-vars.html) |
| 8 | Docker Hub | Tag, push and pull images with a Docker Hub account and an access token. | [Open lesson](https://teddymacharia354-code.github.io/Hands-On-Labs-Docker/lesson-8-docker-hub.html) |
| 10 | Full-Stack App with Compose | Build a notes app from an nginx front end, a Node.js API and a PostgreSQL database, fix a startup crash, prove the data survives, and push the images to Docker Hub. | [Open lesson](https://teddymacharia354-code.github.io/Hands-On-Labs-Docker/lesson-10-fullstack-compose.html) |

<!-- Add Lesson 9 as a new row between 8 and 10 when it is ready. -->

## Who this is for

Beginners who know a little Linux and want to understand Docker by running it, not just reading about it. You need an AWS account (or any Linux server) and an SSH client. Phones work too: every page is built to read on mobile.

## How the repo is organised

Each lesson is one self-contained HTML file with its screenshots built in, for example `lesson-1-install-docker.html`. GitHub Pages serves them as normal web pages.

## Contributing

Spotted a typo or a wrong command? Open an issue or a pull request. It is appreciated.

## License

MIT
