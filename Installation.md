## Standalone

One way of running the backend application is to run it as a "native" java application - meaning, running it on your host system.

### Dependencies

You need Java 17 or newer as well as mongoDB to run the application. Here you can see how to install it:

#### Linux
##### Fedora

```
$~ sudo dnf install -y java-17
```

##### Debian and derivatives (Ubuntu, Mint, ...)

```
$~ sudo apt install openjdk-17-jre
```

##### Arch and arch-based distributions

```
$~ sudo pacman -S java17-openjdk
```

##### mongoDB and Linux

As most Linux distributions do not serve MongoDB anymore due to them changing their license, it is recommended to use the docker image instead. See: [MongoDB DockerHub](https://hub.docker.com/_/mongo)

#### Windows

NOTICE: We recommend running our application on Linux. However, we also tested the application on Windows 10.

Download a JDK Distribution of your choice. We recommend either [Eclipse Temurin](https://adoptium.net/) or whatever JDK suits you best according to this guide: [Which JDK?](https://whichjdk.com/)

In order to install MongoDB, please follow their instruction. You can find them here: [Windows Install Instructions for MongoDB](https://www.mongodb.com/docs/manual/tutorial/install-mongodb-on-windows/)

#### macOS

We haven't tested our application on macOS. Therefore, we recommend using a container deployment.
If you want to proceed nonetheless, you just need to install a JDK of your choice and proceed with the following instructions.

Instructions on how to install MongoDB on macOS can be found here: [macOS Install Instructions for MongoDB](https://www.mongodb.com/docs/manual/tutorial/install-mongodb-on-os-x/)

### Important information

Our application is most regularly tested with Eclipse Temurin, so we generally recommend the use of it. However, it should also run on all other HotSpot-based JDKs. 
If you are going to use OpenJ9-based JDK distributions you are doing this on your own risk.

We only assume flawless operation with the Hotspot JVM provided by Adoptium Temurin. We also tested OpenJDK and Amazon Corretto and they seemed to work fine.

### Installing Keycloak

Although all standard conform OpenID Connect authentication providers should work with the application to some extend (Further information can be found on the "Building from source"), we suggest using Keycloak. For information about how to setup Keycloak consult the [Keycloak Documentation](https://www.keycloak.org/server/containers) and our wiki page "Keycloak Setup".

### Starting the application

To start the application copy its jar (which you can obtain under the 'Release'-category on GitHub) into a new folder and open a terminal (or PowerShell on Windows). Navigate to the folder you created and run the following command:

`java -jar backend-2.x.x.jar`

_Replace 2.x.x with the version you downloaded_

The application should now generate the configuration files and close automatically.

### Configuration

For a more detailed description of the configuration parameters, see: [Configuration](https://github.com/Meal-Tiger/Meal-Tiger-Backend/wiki/Configuration)

The bare minimum to start the application is to configure the database connection string in main.yml. This can vary from your setup. For more information, take a look at the [mongoDB Documentation](https://www.mongodb.com/docs/manual/reference/connection-string/)

### Running behind a reverse proxy

As the backend application does not support TLS Encryption, it is highly recommended to run it behind a reverse proxy setup. We recommend using nginx.

#### Example configuration

```nginx
server {
    listen 443 ssl;
    server_name api.example.com;
    
    ssl_certificate /path/to/ssl-certificate;
    ssl_certificate_key /path/to/private-key;
    
    location / {
        proxy_pass http://localhost:8080;
    }
}

```

## Containerized (Docker/Podman) [Recommended]

### Dockerfile for custom Keycloak image

```Dockerfile
FROM quay.io/keycloak/keycloak:latest as builder

ENV KC_HEALTH_ENABLED=true
ENV KC_METRICS_ENABLED=true

ENV KC_DB=postgres

WORKDIR /opt/keycloak
RUN /opt/keycloak/bin/kc.sh build

FROM quay.io/keycloak/keycloak:latest
COPY --from=builder /opt/keycloak/ /opt/keycloak/

ENTRYPOINT ["/opt/keycloak/bin/kc.sh", "start --proxy=edge", "--db=postgres"]
```

### Building the keycloak image

#### Docker

`docker build . --tag keycloak-custom`

#### Podman

`podman build . --tag keycloak-custom`

### Docker Compose File for whole application

```yaml
version: '3.1'

networks:
  meal-tiger:
    external: true
  keycloak:
services:
  ############
  # FRONTEND #
  ############
  frontend:
      image: ghcr.io/meal-tiger/meal-tiger-frontend:development
      restart: always
      networks:
        - meal-tiger
      ports:
        - 1000:80
      environment:
        REACT_APP_API_URL: ${BACKEND_URL}
        REACT_APP_OIDC_CONFIGURATION_ENDPOINT: https://${KEYCLOAK_DOMAIN}/realms/master/.well-known/openid-configuration
        REACT_APP_CLIENT_ID: ${KEYCLOAK_OIDC_CLIENT_ID}
  ###########
  # BACKEND #
  ###########
  backend:
    image: ghcr.io/meal-tiger/meal-tiger-backend:development
    restart: always
    networks:
      - meal-tiger
    ports:
      - 2000:8080
    volumes:
      - ${BACKEND_VOLUME}/config:/config
      - ${BACKEND_VOLUME}/images:/images
    environment:
      # Database configuration
      DBURL: 'mongodb://${MONGO_DB_USERNAME}:${MONGO_DB_PASSWORD}@mongodb:27017/'
      DB: 'mealtiger'
      # OpenID Connect configuration
      OIDC_AUTHENTICATION_PROVIDER_URL: https://${KEYCLOAK_DOMAIN}/realms/master
      # Image processing
      IMAGE_PATH: '/images/'
      # Log level
      LOGLEVEL: 'INFO'
    extra_hosts:
      - "${KEYCLOAK_DOMAIN}:host-gateway"
    depends_on:
        - keycloak
        - mongodb
  ###########
  # MONGODB #
  ###########
  mongodb:
    image: mongo:4.4.6

    restart: always
    networks:
      - meal-tiger
    ports:
      - 27017:27017
    environment:
      # Credentials
      MONGO_INITDB_ROOT_USERNAME: ${MONGO_DB_USERNAME}
      MONGO_INITDB_ROOT_PASSWORD: ${MONGO_DB_PASSWORD}
    volumes:
      - ${MONGO_DB_VOLUME}:/data/db
  ##############
  # POSTGRESDB #
  ##############
  postgresDB:
      image: docker.io/postgres
      volumes:
        - ${POSTGRES_DB_VOLUME}:/var/lib/postgresql/data
      networks:
        - keycloak
      environment:
        POSTGRES_DB: keycloakDB
        POSTGRES_USER: keycloak
        POSTGRES_PASSWORD: ${POSTGRES_DB_PASSWORD}
  ###########
  # KEYCLOAK #
  ###########
  keycloak:
      image: keycloak-custom:latest
      volumes:
        - ${KEYCLOAK_THEME_VOLUME}:/opt/keycloak/themes
      networks:
        - meal-tiger
        - keycloak
      environment:
        #Database Configuration
        KC_DB: keycloakDB
        KC_DB_URL: 'jdbc:postgresql://postgresDB/keycloakDB'
        KC_DB_USERNAME: keycloak
        KC_DB_PASSWORD: ${POSTGRES_DB_PASSWORD}
        KC_DB_SCHEMA: public
        #Hostname Configuration
        KC_HOSTNAME: ${KEYCLOAK_DOMAIN}
        KC_HOSTNAME_STRICT: 'false'
        KC_PROXY: edge
        #Admin Credentials
        KEYCLOAK_USER: admin
        KEYCLOAK_PASSWORD: ${KEYCLOAK_ADMIN_PASSWORD}
        KEYCLOAK_ADMIN: admin
        KEYCLOAK_ADMIN_PASSWORD: ${KEYCLOAK_ADMIN_PASSWORD}
      ports:
        - 8082:8080
      depends_on:
        - postgresDB
volumes:
  keycloak-db-data:
      driver: local
```

### How to install the application using docker

1. Define all variables in the docker-compose.yml through a .env file. 
2. Run `docker-compose up -d`
3. Configure a nginx reverse proxy to access your application. You should have the following configurations:
    - Keycloak (auth.yourdomain.com)
    - Backend (api.yourdomain.com)
    - Frontend (www.yourdomain.com)
4. Restart the application stack. Now, everything should run as intended.

## Information about frontend-backend compatibility

The Meal-Tiger-Frontend generally requires a backend >= 2.0.0. The backend versions up to 2.0.0 can be seen as standalone products with no frontend solution. It is advisable to always use the most recent versions to be sure to get the newest features, bug fixes and security updates. Also, compatibility between the respective most recent versions of Meal-Tiger-Backend and Meal-Tiger-Frontend is guaranteed.