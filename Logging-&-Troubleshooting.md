# Log level
Asena has a logging mechanism with different kinds of logging levels. These are the supported ones:
* INFO
* DEBUG
* WARNING
* ERROR
* NONE

The default logging level is ERROR.  
If no valid logging level is set, NONE will be used. It is **not recommended** to use INFO/DEBUG/WARNING on a productive instance, because it might slow down the performance and fill up your database.

# Change log level

To set the loglevel change the following line in application.properties in the installation folder of Asena:
```
com.asena.scimgateway.logger.level=NONE
```
Restart the server to take the changes in effect.

# View logs
Logs can be reviewed in _Logs_. Cleaning up the logs periodically can improve the performance of Asena.  
<img src="https://raw.githubusercontent.com/exAphex/asena/master/assets/3_logging/1_logs.png" width="600"/><br>
