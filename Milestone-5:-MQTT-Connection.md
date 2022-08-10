# Description

MQTT connection is required to send the user commands from the app to car like throttle commands and receive the data from car, like camera feed, and show them to the user.

# Functional Requirements

* The android app shall be connected to the online broker.
* The car shall be connected to the online broker
* Upon connection establishment, the broker shall transfer data between the car and the android app
* Upon the app connection establishment with the broker, a popup messgae should appear
* Upon the app disconnection to the broker, a popup messgae should appear
* The smart car shall respond to the commands/data it receives via the MQTT connection.
* The app shall display the feed captured by the car camera sensor

# Non-Functional Requirements

* The connection times between the car and app should not exceed from predefined setting. 
* If the connectivity is lost, a message will be sent to the user.
* The car stops moving when the MQTT connection disconnects
* The UI input will be sent to the car through the broker to get a more accurate transport message.

# Scenario

* The connection is lost while driving
* The app connects to the car through MQTT broker
