__WORK IN PROGESS__: This WIKI isn't up to date. We are working on...
***

# Volons
> Open source software to connect and run your RPAS system.

![Archi Volons](https://github.com/volons/volons/wiki/assets/images/Archi.png)

## Main components

### vehicles DJI / Px4
Volons provide piece of software to connect with DJI as an Android Mobile native application (JAVA), and a MAVRos Mavlink proxy for open source flight controller like PX4, Arducoper and much more.

### ControlStation 
ControlStation works as cloud ready multi-uav ground station. Connect drones to run javascript mission.

### Monitor
Volons provide a 'Simple and Stupid' web application to view what's going on ConstrolStation.

### Javascript API
Manage drones from your System using Javascript.

### Simulator
Simulator comes as a Docker file to test Javascript API.

## Installing volons:
use `npm i volons` to install Volons in your nodejs application. 
Get started with a new RPAS project:
```shell
mkdir newRpasProject
cd newRpasProject
npm i volons
touch index.js
```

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
```
docker run volons
```

## Run / monitor
Export env to connect the control station. Open monitor web application and run mission.
```
open http://[DOCKER_IP]:42421]()
export CONTROLSTATION=[DOCKER_IP]
node index.js
```

### Documentation
- [Architechure]()
- [Dockers]()
- [Javascript API]()
- [Code samples]()
- [Vehicle MAVRos]()
- [Vehicle DJI]()
- [Control Station]()
- [Monitor]()
