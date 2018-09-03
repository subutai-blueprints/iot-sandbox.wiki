Using the node-red BP to test the IoT sandbox

Using node-js to test the IoT BP. You are supposed to have an environment running with it already, with domains mapped to ports 3000/80 (grafana), 1883 (mqtt) and 8086/8088 (influxdb)

* Run the node-js BP to create an environment
* Drag an "inject" input box to the canvas area. It becomes automatically "timestamp". Click twice the box to open the right side pane. On "repeat" dropdown, select interval and every 10 seconds.

## test mqtt

* Drag a "mqtt" __output__ box to the canvas area
* Double click the mqtt box to configure it
* On the side pane, click the pencil button to add a new mqtt broker
* Connection: Fill with the domain name mapped to port 1883. If both containers are in the same environment, you can use the hostname of the container running IoT sandbox instead
* Security: mqtt username and password
* Done
* On mqtt out node side pane, define a topic under "iot" to which data will be sent. I'm using "iot/mqtt" for this test
* Connect the inject and mqtt boxes 
* Just to make sure we get things right, drag a "debug" output box to the canvas, connect the inject one to it as well
* Click the red Deploy button on top right

Results: 

* Double-clicking the debug box and then clicking the small bug icon on the right pane should show the timestamps being injected
* There must be a status message below the mqtt_out box. First a yellow "connecting" one, then a green "connected"

Shortcut: click the menu icon on top right, then paste this:

[{"id":"8d19a38c.759e88","type":"tab","label":"Test IoT sandbox via mqtt_out","disabled":false,"info":""},{"id":"988d9325.1ece1","type":"inject","z":"8d19a38c.759e88","name":"","topic":"","payload":"","payloadType":"date","repeat":"10","crontab":"","once":false,"onceDelay":0.1,"x":270,"y":220,"wires":[["762eb405.88b95c","6f26cb86.4dd8b4"]]},{"id":"762eb405.88b95c","type":"mqtt out","z":"8d19a38c.759e88","name":"","topic":"iot/nodered","qos":"","retain":"","broker":"dfd8f92e.1020d","x":350,"y":340,"wires":[]},{"id":"6f26cb86.4dd8b4","type":"debug","z":"8d19a38c.759e88","name":"","active":true,"tosidebar":true,"console":false,"tostatus":false,"complete":"false","x":470,"y":200,"wires":[]},{"id":"dfd8f92e.1020d","type":"mqtt-broker","z":"","name":"","broker":"iot","port":"1883","clientid":"","usetls":false,"compatmode":true,"keepalive":"60","cleansession":true,"birthTopic":"","birthQos":"0","birthPayload":"","closeTopic":"","closeQos":"0","closePayload":"","willTopic":"","willQos":"0","willPayload":""}]

Make sure to change mqtt server and credentials accordingly.

