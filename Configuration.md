# About the configuration feature

The Meal-Tiger-Backend may be configured either by config files or by environment variables. Latter being especially suitable for configuration in Podman/Docker containers.

## The configuration parameters

| Config file 	| Parameter                    	| Environment variable 	| Default      	| Possible values                                                                                                                        	|
|-------------	|------------------------------	|----------------------	|--------------	|----------------------------------------------------------------------------------------------------------------------------------------	|
| main.yml    	| Main.Logging.logLevel        	| LOGLEVEL             	| INFO         	| ERROR, WARN, INFO, DEBUG, TRACE                                                                                                        	|
| main.yml    	| Main.Database.mongoDBURL     	| DBURL                	| empty String 	| Any suitable mongoDB connection string. See: [mongoDB Documentation](https://www.mongodb.com/docs/manual/reference/connection-string/) 	|
| main.yml    	| Main.Database.databaseName   	| DB                   	| empty String 	| Any suitable mongoDB database name.                                                                                                    	|
| main.yml    	| Main.REST.corsAllowedOrigins 	| ALLOWED_ORIGINS      	| empty String 	| Allowed CORS origins.                                                                                                                  	|