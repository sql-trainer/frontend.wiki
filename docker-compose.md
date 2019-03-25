`version: '3'`

`services:`
    `mysql:`
        `image: mysql:latest`
        `command: --default-authentication-plugin=mysql_native_password`
        `restart: on-failure`
        `expose:`
            `- '3306'`
        `environment:`
            `- MYSQL_ROOT_PASSWORD=root`
        `volumes:`
            `- ./backend:/etc/mysql/conf.d`

    `mongodb:`
        `image: mongo:latest`
        `restart: on-failure`
        `environment:`
            `- MONGO_DATA_DIR=/data/db`
            `- MONGO_LOG_DIR=/dev/null`
        `expose:`
            `- '27017'`
        `command: mongod --smallfiles --logpath=/dev/null`

    `backend:`
        `build: ./backend`
        `restart: on-failure`
        `ports:`
            `- '8080:8080'`
        `volumes:`
            `- ./backend/src:/usr/src/app/src`
        `environment:`
            `WAIT_HOSTS: mongodb:27017, mysql:3306`
            `WAIT_HOSTS_TIMEOUT: 60`
        `links:`
            `- mongodb`
            `- mysql`

    `frontend:`
        `build: ./frontend`
        `restart: on-failure`
        `ports:`
            `- '3000:3000'`
        `volumes:`
            `- ./frontend/src:/usr/src/app/src`
            `- ./frontend/public:/usr/src/app/public`
        `links:`
            `- backend`
