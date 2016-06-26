# Check-in
This module is responsible from checking users in and out of the system using their Bluetooth devices. The code supports multi threading and will cache checked in devices to prevent them from being mutated again right away. It also uses OAuth 2 to authenticate. Of course the machine needs to have Bluetooth support to use this package.

The module requires a config file setup that is described in `settings.ini.dist`. Simply copy it to as `settings.ini` and fill in the missing values.

```
cp settings.ini.dist settings.ini
vim settings.ini
```

You need to specify a remote url that describes the check-in endpoint that can be found in the Apiary documentation. You also need to specify the MAC address of the client.


## Multi threading
In order to make requests to the API in an async matter the module supports multi threading. The amount of maximum amount of threads can be specified in the config file. This allows the client to make multiple requests at the same time.

```
max_threads = 
```

## Redis caching
To prevent users being checked out right away after being checked in the MAC address of the found Bluetooth device is cached in Redis. You specify the time in seconds a MAC address should be cached in the config file. When the cached key expires the MAC address and it's relevant data will be posted to the API again when it's found during a scan. If the key has not expired the code will not post to the API and ignore the device.

```
[redis]
# time it should take for a key to expire in seconds
expiration_time =
host = localhost
port = 6379
db = 0
```

Of course this requires the redis server package to be installed. You can do this on Debian based Linux systems using `apt-get`.

```
sudo apt-get install redis-server
```

## Oauth2
To make use of the check-in endpoint the client has to authenticate itself to the API. It can do this using the OAuth 2 client credentials grant that is further described in the [API documentation](http://docs.smartgym.apiary.io/#reference/devices/checkin-checkout/checkin). First the client has to request an access token using the client credentials that need to be specified in the config file.

```
[oauth]
access_token_url =
client_id =
client_secret =
```

When the API returns an access token this token will be used in the Authorization header of every request made to the API. When it expires the client will automatically request a new access token. Keep in mind the client credentials need to belong to a `confidential` client for them to work with the described endpoint.
