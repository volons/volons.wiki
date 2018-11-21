# Volons
OpenSource software to connect UAVs
 ```
 npm install volons
 ```

## Create simple mission
 ```javascript
const fs = require('fs');
const Mission = require( 'volons' ).Mission;
const ControlStation = require( 'volons' ).ControlStation;

// Create a new Mission
const sampleMission = new Mission( {
    name: 'Around le Mont-St-Michel',
    description: 'Orbit mission arround Le Mont-St-Michel',
} );

// Set mission instructions
sampleMission.takeoff( 10 );
sampleMission.waypoint( { hdg: 0, relAlt: 20 } );

sampleMission.orbit( {
    center: { lat: 48.636165186835605, lng: -1.5113655377444957 },
    relAlt: 30,
    radius: 180,
    steps: 12,
    rotate: 239,
    forEachStep: ( i ) => {
        mission.photo();
    }
} );

sampleMission.waypoint( { lat: 48.63533410368659, lng: -1.514086281042637 } );

sampleMission.returnHome( 20 );
sampleMission.land( 20 );

sampleMission.on( 'end', ( vehicle ) => {
    console.log( 'Mission endded, list photos:' );

    const fileInfos = vehicle.fs.ls( '*.jpg' );
    for ( let i = fileInfos.length; i > 0; --i ) {
        const file = fs.createWriteStream( `~/Desktop/${ fileInfo[ i ].filename }` );
        vehicle.fs.download( fileInfos[ i ], blob => {
            blob.pipe( file );
            file.on( 'finish', () => {
                console.log( `- ${ fileInfo[ i ].filename } (${ fileInfo[i].size }) downloaded` );
                file.close();
            } );
        } );
    }
} );
// end mission

// Connect ControlStation
// Install ControlStation or use container
const controlStation = new ControlStation( {
    url: 'http://localhost:9080',
    apiKey: process.env.VOLONS_APIKEY,
    secret: process.env.VOLONS_SECRET,
    fence: {
        minRelAlt: 20,
        maxRelAlt: 150,
        rectangle: {
            nortEast: { lat: XXX, lon: XXX },
            southWest: { lat: XXX, lon: XXX },
        }
    }
} );

// Event handler: On Vehicle connected
controlStation.on( 'vehicle:connected', vehicle => {
    if ( vehicle.state !== 'availlable' ) {
        console.error( `${ vehicle.id } is ${ vehicle.state }` );
    } else {
        console.log( `${ vehicle.id } ready to be init` );

        vehicle.init( {
            failSafe: {
                rtlAlt: 30,
                battery: 20
            },
            speeds: {
                vertical: 3,
                horizontal: 7
            }
        };

        vehicle.on( 'telemetry', telemetry => {
            console.log( `Received telemetry from ${ vehicle.id }`, telemetry );
        } );

        vehicle.on( 'disconnected', () => {
            console.warn( `${ vehicle.id } deconnected` );
        } );

        vehicle.setMission( sampleMission );

        vehicle.on( 'mission:end', () => {
            vehicle.disconnect();
            controlStation.disconnect();
            console.log( 'quit' );
        } );

        vehicle.on( 'rtl', () => {
            console.log( 'Mission has stopped for safety reason' );
        } );

        vehicle.mission.start();
    }

    controlStation.on( 'disconnected', () => {
        console.warn( 'ControlStation deconnected' );
    } );
};
```

# Get started
```
git clone https://github.com/volons/getstarted
npm install
npm start
```
Edit mision.js to configure ControlStation and add actions to your mission.

## Mission Web Viewer
get-starded projet starts a localserver and watch files with gulp.
Default http port for localhost is 8098, browse [http://localhost:8098/](http://localhost:8089)

![mission web viewer](https://raw.githubusercontent.com/wiki/volons/Welcome/images/mission.png)

## Simulator
Connect a MavLINK simulator and run your mission.

```
docker pull volons
docker run --name volons-simulator -d volons
```

Browse local mission web viewer [http://localhost:8098/simulator](http://localhost:8089/simulator)

### DJI
Connect Volons for DJI android application to run your mission with a DJI drones.
[https://wwws.volons.fr/dji](Volons for DJI)


 [about](./about)
 [Volons.fr](https://www.volons.fr)
