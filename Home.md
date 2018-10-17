# ALPHA VERSION
# THIS IS WHAT WE ARE BUILDING

# Volons
_Start coding for UAVs_

Open source software to connect and run your RPAS system.

## Main components
- vehicles DJI / Px4
- control station 
- web monitoring
- Javascript API as a npm package

Code and run mission in a glance

## Installing volons:  npm i volons
Use Volons as a node module, [this repository]() hosts everything you need to start coding RPAS with javascript.
Get started with a new RPAS project:
	mkdir newRpasProject
	cd newRpasProject
	npm i volons
	touch index.js

## Coding mission: const mission = new Volons.mission();
This javascript sample commes from [getstarted folder](). 
```javascript
// index.js
// a very simple mission.
const Mission = require( 'volons' ).Mission;

const mission = new Mission( process.env.controlStationUrl );

mission.takeoff( 30 );
mission.land();

mission.save();

mission.onNewVehicle( vehicle => {
	mission.init( vehicle );
	vehicle.run( mission );
	} );
```
Learn more about volons javascript API [Read The Flying Manuel]().

## local stack
Docker compose start every thing to test and run your code:
- control station and monitoring web application
- MAVLink simulator
Get volons' docker from [dockerhub page]() to run separately.
The simplest way to test your code is to run:
	docker run volons

## Run code
Export env to connect the control station:
	export CONTROLSTATION=[DOCKER_IP]
then run mission:
	node index.js

## Monitor 
use web application to monitor your mission
	open http://localhost:42421 and monitor mission and UAV.

Usefull feature: Click the map to copy GPS location to clipboard.

### Documentation
- [Architechure]()
- [Dockers]()
- [Javascript API]()
- [Code samples]()
- [Vehicle MAVRos]()
- [Vehicle DJI]()
- [Control Station]()
- [Monitor]()
