## How to build

### Dependencies

#### Build Dependencies

For building this project you need to have java 17 or newer installed. Depending on your operating system, steps may vary.
Therefore, the below installation instructions might not apply.

Debian:

```
$ sudo apt update && sudo apt install -y openjdk-17-jre
```

Other debian-based distributions may be similar, but that's untested.

Fedora:

```
$ sudo dnf install -y java-17
```

#### Runtime Dependencies

For using the application a running instance of MongoDB is needed. For installation instructions regarding MongoDB,
see: [MongoDB Documentation](https://www.mongodb.com/docs/manual/installation/).

### The building process

After cloning the repository you may run the following command within the project's folder:

```
mvn package -DskipTests
```

After the process of building, you should find the built jar-file in the folder target.