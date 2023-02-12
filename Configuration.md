# About the configuration feature

The Meal-Tiger-Backend may be configured either by config files or by environment variables. Latter being especially suitable for configuration in Podman/Docker containers.

## The configuration parameters

The following configuration parameters are used in version 2.0.0 and above. For the older configuration parameters, please consult older revisions of this wiki page.
More information about the configuration properties can be obtained through the sample configuration files generated upon first startup of the application. The sample configuration files can also be found [here](https://github.com/Meal-Tiger/Meal-Tiger-Backend/tree/main/src/main/resources/configuration-samples).

### Main configuration

| Config file 	| Parameter                    	| Environment variable 	| Default      	| Possible values                                                                                                                        	|
|-------------	|------------------------------	|----------------------	|--------------	|----------------------------------------------------------------------------------------------------------------------------------------	|
| main.yml    	| Logging.logLevel        	| LOGLEVEL             	| INFO         	| ERROR, WARN, INFO, DEBUG, TRACE                                                                                                        	|

### Database configuration

| Config file 	| Parameter                    	| Environment variable 	| Default      	| Possible values                                                                                                                        	|
|-------------	|------------------------------	|----------------------	|--------------	|----------------------------------------------------------------------------------------------------------------------------------------	|
| database.yml    	| mongoDBURL     	| DBURL                	| empty String 	| Any suitable mongoDB connection string. See: [mongoDB Documentation](https://www.mongodb.com/docs/manual/reference/connection-string/) 	|
| database.yml    	| databaseName   	| DB                   	| empty String 	| Any suitable mongoDB database name.                                                                                                    	|

### REST configuration

| Config file 	| Parameter                    	| Environment variable 	| Default      	| Possible values                                                                                                                        	|
|-------------	|------------------------------	|----------------------	|--------------	|----------------------------------------------------------------------------------------------------------------------------------------	|
| rest.yml    	| corsAllowedOrigins 	| ALLOWED_ORIGINS      	| empty String 	| Allowed CORS origins.                                                                                                                  	|

### Authentication configuration

| Config file 	| Parameter                    	| Environment variable 	| Default      	| Possible values                                                                                                                        	|
|-------------	|------------------------------	|----------------------	|--------------	|----------------------------------------------------------------------------------------------------------------------------------------	|
| auth.yml | oidc.enableOIDCAuthentication | OIDC_AUTHENTICATION_ENABLED | true | true, false |
| auth.yml | oidc.authenticationProviderURL | OIDC_AUTHENTICATION_PROVIDER_URL | empty string | any valid url |
| auth.yml | oidc.authenticationProvider | OIDC_AUTHENTICATION_PROVIDER | "KEYCLOAK" | "KEYCLOAK" |
| auth.yml | oidc.clientID | OIDC_CLIENT_ID | "mealtiger" | any valid client id |
| auth.yml | oidc.adminRole | OIDC_ADMIN_ROLE | "ADMIN" | any valid open id connect role string |

### Image configuration


| Config file 	| Parameter                    	| Environment variable 	| Default      	| Possible values                                                                                                                        	|
|-------------	|------------------------------	|----------------------	|--------------	|----------------------------------------------------------------------------------------------------------------------------------------	|
| image.yml | maxFileSize | MAX_IMAGE_FILE_SIZE | 5MB | Any file size in KB, MB, GB etc. |
| image.yml | imagePath | IMAGE_PATH | "images/" | Any path the user running the backend application has read and write access to |

#### Image type configuration


| Config file 	| Parameter                    	| Environment variable 	| Default      	| Possible values                                                                                                                        	|
|-------------	|------------------------------	|----------------------	|--------------	|----------------------------------------------------------------------------------------------------------------------------------------	|
| image.yml | webp.enabled | n/a | true | true, false |
| image.yml | webp.compressionType | n/a | "DEFAULT" | "DEFAULT", "LOSSLESS", "CUSTOM", "CUSTOM_LOSSLESS" |
| image.yml | webp.qualityWeighting | n/a | 1.0 | 0.1-1.0 |
| image.yml | webp.compressionFactor | n/a | 75 | 0-100 |
| image.yml | webp.compressionMethod | n/a | 4 | 0-6 |
| image.yml | webp.losslessSpeedFactor | n/a | 6 | 0-9 |
| image.yml | jpeg.enabled | n/a | true | true, false |
| image.yml | jpeg.compressionQuality | n/a | "75.0" | 1.0-100.0 |
| image.yml | jpeg.qualityWeighting | n/a | 0.9 | 0.1-1.0 |
| image.yml | bmp.enabled | n/a | false | true, false |
| image.yml | bmp.compressionQuality | n/a | "75.0" | 1.0-100.0 |
| image.yml | bmp.compressionType | n/a | "BI_RGB" | "BI_RGB", "BI_RLE8", "BI_RLE4", "BI_BITFIELDS", "BI_JPEG", "BI_PNG" |
| image.yml | bmp.qualityWeighting | n/a | 0.5 | 0.1-1.0 |
| image.yml | gif.enabled | n/a | false | true, false |
| image.yml | gif.compressionQuality | n/a | "75.0" | 1.0-100.0 |
| image.yml | gif.qualityWeighting | n/a | 0.7 | 0.1-1.0 |
| image.yml | png.enabled | n/a | false | true, false |
| image.yml | png.compressionQuality | n/a | "75.0" | 1.0-100.0 |
| image.yml | png.qualityWeighting | n/a | 0.8 | 0.1-1.0 |