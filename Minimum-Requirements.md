There are currently some key issues with this project:
* The Raspberry Pi is not very robust for long-term unattended weather station - we need to try running it in a Virtual machine instead
* WeeWX is essential to get the data from the Davis Vantage Pro 2 BUT WeeRT shows more information than required and in the wrong units - so keep WeeWX but create a new app to replace WeeRT which shows only real-time(ish) weather data in preferred Units (knots,*C) plus the beautiful crosswind info the tug pilots love so much, more about that later...

What we need to achieve the original goal is:
* A Virtual Machine running a flavor of Linux that can run...
Up-to date versions of...
* WeeWX (to interface the Davis, feed CWOP and loop packets to MQTT)
* Node.js (to host React.js windcompass and client content)
* MQTT (to websocket clients)

More notes to follow