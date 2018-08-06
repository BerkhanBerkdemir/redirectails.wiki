# Installation

Before you set your development environment make sure you have at least Ruby 2.3. We didn't test RedirecTails under Ruby version 2.3.

## Clone the repository

```shell
git clone git@github.com:BerkhanBerkdemir/redirectails.git
cd redirectails
```

## Initialize the development environment

```shell
docker-compose up -d
```

### Default login details

| Role  | Username | Password       |
| ----- | -------- | -------------- |
| Admin | admin    | secretpassw0rd |

#### Extra: Deploy to an Heroku dyno

[![Deploy](https://www.herokucdn.com/deploy/button.svg)](https://heroku.com/deploy?template=https://github.com/BerkhanBerkdemir/redirectails/tree/master)