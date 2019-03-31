# SideShades

Muted hues to reduce eyestrain on secondary monitors

# Installation

- Install [Docker for Desktop 18.0+](https://www.docker.com/products/docker-desktop)
- Clone this repository
- Build the Docker image

      cd siteshades
      docker-compose build

# Development

- Start Docker Compose

      cd siteshades
      docker-compose up

- Browse to http://localhost:4000

## Installing New Dependencies

Dependencies should be installed within the container to maintain the `package-lock.json` integrity

    docker-compose run --rm web npm install <package>

It is best to restart Docker Compose and rebuild

    docker-compose up --build

# Deployment

GitHub Pages automatically deploys any changes pushed to the master branch.

# License

Private, do not distribute.
