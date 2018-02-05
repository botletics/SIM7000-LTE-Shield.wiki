## Intro
A great way to use the SIM7000 shield is for asset tracking. This can be used in many situations for things like fleet management (like seeing where pizza delivery vehicles are) and is a great way to test the GPS and remote capabilities of your device!

In this tutorial we'll be going over the [IoT_Example sketch](https://github.com/botletics/SIM7000-LTE-Shield/tree/master/Code/examples/IoT_Example) which you can find on Github. This example allows you to send GPS, temperature, and supply voltage data to the cloud with HTTP GET and POST requests as well as via MQTT. If you're only interested in MQTT please take a look at the [LTE_MQTT_Test](https://github.com/botletics/SIM7000-LTE-Shield/tree/master/Code/examples/LTE_MQTT_Test) example sketch.

## Prerequisite
If you haven't already, please see the previous tutorials to get your shield set up with the [LTE_Demo sketch](https://github.com/botletics/SIM7000-LTE-Shield/tree/master/Code/examples/LTE_Demo) and make sure it's connecting to the network and successfully sending data to the cloud using the "2" command!

## Defining Transfer Protocol
Before we move on, let's briefly talk about the different methods of sending data. Currently there are three main methods of sending data to the cloud with the example sketch:
- HTTP GET request
- HTTP POST request
- MQTT publish

The main differences between these methods is that HTTP GET puts all the info (for example, sensor data, device ID, etc.) all in the query string, whereas HTTP POST requests put the important stuff in a message body. Typically both of these types of HTTP requests allow sending data but are not well-suited for two-way communication. For more info about HTTP GET vs POST I'd recommend checking out [this article](https://www.w3schools.com/tags/ref_httpmethods.asp).

MQTT is a slightly different animal; it's a much more "lightweight" protocol using less bandwidth and allows you to send data back and forth. Both of these advantages make it a great option for IoT devices!

The first thing you need to do in the IoT_Example sketch is to define which protocol you want by un-commenting out the line for the desired protocol and leaving the other ones commented out:

`// Uncomment *one* of the following protocols you want to use
// to send data to the cloud! Leave the other commented out
#define PROTOCOL_HTTP_GET
//#define PROTOCOL_HTTP_POST
//#define PROTOCOL_MQTT`

Doing this is crucial because this sets which blocks of code will run in the program.

The next thing you need to do is make sure the right APN is set in the setup() function. By default it is set for the Hologram SIM card that comes with every shield kit, but if you're using a different SIM card please change the APN accordingly.

`fona.setGPRSNetworkSettings(F("hologram")); // For Hologram developer SIM card`

## MQTT Stuff!
### MQTT Setup
If you aren't using MQTT you can skip this step. However, if you are using MQTT then listen up! In this example we will be sending data to [Adafruit IO](https://io.adafruit.com/). As such, the obvious thing to do is to login or create an account on Adafruit IO. You should then see a "View AIO Key" tab on the left hand menu. Click that and it will give you your username and key to use the example code.

Now look near the top of the code and find the MQTT setup section. Change the gap-filler username and key to your own:

`/************************* MQTT SETUP *********************************/
// MQTT setup (if you're using it, that is)
#define AIO_SERVER      "io.adafruit.com"
#define AIO_SERVERPORT  1883
#define AIO_USERNAME    "YOUR_AIO_USERNAME"
#define AIO_KEY         "YOUR_AIO_KEY"`

### MQTT Feeds
In the next section you will see a bunch of "feeds" being initialized:

`// Setup feeds for publishing.
// Notice MQTT paths for Adafruit IO follow the form: <username>/feeds/<feedname>
Adafruit_MQTT_Publish feed_lat = Adafruit_MQTT_Publish(&mqtt, AIO_USERNAME "/feeds/latitude");
Adafruit_MQTT_Publish feed_long = Adafruit_MQTT_Publish(&mqtt, AIO_USERNAME "/feeds/longitude");
Adafruit_MQTT_Publish feed_speed = Adafruit_MQTT_Publish(&mqtt, AIO_USERNAME "/feeds/speed");
Adafruit_MQTT_Publish feed_head = Adafruit_MQTT_Publish(&mqtt, AIO_USERNAME "/feeds/heading");
Adafruit_MQTT_Publish feed_alt = Adafruit_MQTT_Publish(&mqtt, AIO_USERNAME "/feeds/altitude");
Adafruit_MQTT_Publish feed_temp = Adafruit_MQTT_Publish(&mqtt, AIO_USERNAME "/feeds/temperature");
Adafruit_MQTT_Publish feed_voltage = Adafruit_MQTT_Publish(&mqtt, AIO_USERNAME "/feeds/voltage");`

These are essentially the MQTT "topics" that the device can publish to. For example, the device can send info to the "latitude" feed but this feed is referred to as "feed_lat" in the code to make it distinct. In order for you to see the values appear in Adafruit IO, however, you must first create these feeds. You can do this in Adafruit IO by going to the "Feeds" tab and clicking the "Actions" dropdown menu then clicking "Create a new feed". Make sure that you name the feeds exactly how they appear in the code otherwise you will be staring at them wondering why the data isn't going through! After you create all the feeds it should look like this:

[[https://github.com/botletics/SIM7000-LTE-Shield/blob/master/Media/Adafruit%20IO%20Feeds.PNG]]

