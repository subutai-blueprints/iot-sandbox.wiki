Using the node-red BP to test the IoT sandbox

Using node-js to test the IoT BP. You are supposed to have an environment running with it already, with domains mapped to ports 3000/80 (grafana) and 1883 (mqtt).

* Run the [node-red BP](https://github.com/subutai-blueprints/node-red/) to install it in a container.
* Drag an "inject" input box to the canvas area. It becomes automatically "timestamp". Click twice the box to open the right side pane. On "repeat" dropdown, select interval and every 10 seconds.
* Drag a "function" function box to the canvas area. Connect the output connection of what became the timestamp box to the function's input box. Double click the latter, name it "random" and insert the code below:

`rnd = Math.round ( Math.random() * 1111111111111) ;`
`//node.error ( rnd );`
`msg.payload = rnd;`
`return msg;`

## test mqtt

* Drag a "mqtt" __output__ box to the canvas area
* Double click the mqtt box to configure it
* On the side pane, click the pencil button to add a new mqtt broker
* Connection: Fill with the domain name mapped to port 1883 (or any other port you are using for mqtt). If both containers are in the same environment, you can alternatively use the hostname of the container running IoT sandbox.
* Security: mqtt username and password
* Click Done
* On mqtt out node side pane, define a topic under "iot" to which data will be sent. I'm using "iot/mqtt" for this test
* Connect the output of random box with the input of the mqtt box 
* Just to make sure we get things right, drag a "debug" output box to the canvas, connect the inject one to it as well
* Click the red Deploy button on top right

Results: 

* Double-clicking the debug box and then clicking the small bug icon on the right pane should show the timestamps being injected
* There must be a status message below the mqtt_out box. First a yellow "connecting" one, then a green "connected"
