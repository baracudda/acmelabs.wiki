## How does Android communicate with the REST server?

The Android app uses [Retrofit2](https://square.github.io/retrofit/) library along with [OkHttp3](http://square.github.io/okhttp/) to communicate with the REST server.  OkHttp3 for the HTTP transport protocol and Retrofit2 for easy API definition/calls/responses. Please visit Retrofit's documentation for more information about their library.

## What format does the REST server use to communicate with the Android device?

The REST server uses the JSON format to deliver data. Endpoints with the line `$this->viewToRender('results_as_json');` in the PHP code will automatically take the contents of the `$this->scene->results` variable and convert it into JSON when returning a response to the caller.

## How does the Android code convert the JSON responses into a class?

The Android code automatically converts the JSON formatted response into the appropriate class, thanks to the [Jackson Converter](https://github.com/square/retrofit/tree/master/retrofit-converters/jackson) library being used by the base Retrofit client class `com.example.acme.kazoo.server.retrofit.BasicRetrofitClient` in the `getDefaultAdapterBuilder()` method. The various Jackson Converter options being used are listed out there as well in the `.addConverterFactory()` statement.

## How do we concatenate the endpoint with the REST server URL?

The Android app has a URL setting as defined in `res/layout-v1/prefs_auth.xml` that, once set by the user of the Android app, will be read by the base Retrofit client class `com.example.acme.kazoo.server.retrofit.BasicRetrofitClient` in the `setup()` method. From then on, the Retrofit library handles the concatenation for us.

## Which API class should I extend to contain my REST server API endpoints?

Extend the `com.example.acme.kazoo.server.AcmeServerAPI` with your endpoint definitions and use the  This particular API should map to a set of endpoints on the server that are protected by the Broadway Auth mechanism.  These would be methods that start with `ajaj*` or `api*` in their name or a set of endpoints whose Actor descends from the `BitsTheater\actors\Understudy\BitsApiOnlyActor` class.  If you add endpoints to the `com.example.acme.kazoo.server.auth.AuthRestAPI` class, you will be introducing a security hole in your server as the Retrofit client class using that API interface does not have any authentication mechanism protecting its endpoints automatically.

## How should I call my REST server API endpoints once they have been defined in AcmeServerAPI?

AcmeLabs works with the endpoint defined in the `APIEndpoints` actor on the PHP side. The `com.example.acme.kazoo.service.KazooService` maintains the `com.example.acme.kazoo.service.ServiceActionProcessor` as a singleton so that any activity or fragment can call the KazooService without having to recreate a Retrofit client every time an endpoint needs to be called.  The `sendWifiInfoButton()` in `com.example.acme.kazoo.ui.MainActivity` demonstrates how one might call an endpoint with the KazooService and processor.  The `com.example.acme.kazoo.service.ServiceActionProcessor#sendWifiInformation` creates a background thread in order to execute the task that will talk to the server endpoint since doing so on the Main thread would cause a [NetworkOnMainThreadException](https://developer.android.com/reference/android/os/NetworkOnMainThreadException.html).  The nested class `com.example.acme.kazoo.service.ServiceActionProcessor.SendWifiInfoTask` defines the actual calling of the endpoint and even demonstrates handling for `ServerUnauthorizedException`.



