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
We only test our application with the Hotspot JVM provided by Adoptium Temurin, OpenJDK and Amazon Corretto.

### Starting the application

To start the application copy its jar (which you can obtain under the 'Release'-category on GitHub) into a new folder and open a terminal (or PowerShell on Windows). Navigate to the folder you created and run the following command:

`java -jar backend-1.x.x.jar`

_Replace 1.x.x with the version you downloaded_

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

Installation instructions coming soon.