## Configuring Header Authenticate
Making a request to your API is quite simple. The best way to do this is using a tool such as [Postman](http://www.getpostman.com/).

### Accept Header
Because we aren't versioning the API in the URI we need to define an `Accept` header to request a specific version. The header is formatted like so.

```
Accept: application/vnd.YOUR_VENDOR.v1+json
```

In the above example you would replace `YOUR_VENDOR` with the vendor name you defined in your configuration. 

Following the vendor name we have the version we want. In the above example we're requesting `v1` of our API. This is then followed by a plus sign and the desired format. If the format is invalid the package will attempt to use the default format you defined in your configuration.

If you have strict mode enabled and you pass an invalid `Accept` header an unhandled `Symfony\Component\HttpKernel\Exception\BadRequestHttpException` will be thrown.

### API Token Header
You need to send the **Api-Token** parameter in the header, containing the value **key:APP_KEY**. The APP_KEY value is in the configuration file.

### Example Call

**PHP**
```php
$ch = curl_init();
curl_setopt($ch, CURLOPT_URL,"http://service.local.email/api/emails");
curl_setopt($ch, CURLOPT_RETURNTRANSFER, true);

$headers = array();
$headers[] = 'Accept:application/vnd.app.v1+json';
$headers[] = 'Api-Token:key:g8MOZ9dYU4ap5F12m95PIPAA5AJG3Sh5';
curl_setopt($ch, CURLOPT_HTTPHEADER, $headers);

curl_setopt($ch, CURLOPT_CONNECTTIMEOUT, 10);
curl_setopt($ch, CURLOPT_TIMEOUT, 10); 
	
$response = curl_exec ($ch);
curl_close ($ch);
```

[← Usage](https://github.com/rlacerda83/lumen-email-microservice/wiki/Usage)
