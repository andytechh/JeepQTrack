# JeepQTrack

JeepQTrack is a defended capstone project for the Donsol–Daraga jeepney terminal. It brings vehicle location, queue monitoring and dispatch information into a mobile app.

## Who uses it

- **Commuters** use the map to locate jeepneys and navigate the route.
- **Drivers and dispatchers** use staff screens to follow vehicle movements and manage terminal operations.
- **Administrators** use role-specific tools to oversee operations.

## How the parts fit together

The mobile app uses React Native, Expo Router and TypeScript. Supabase supports shared data, Zustand manages client state, and geofencing relates vehicle positions to operational areas. The [onboard Android app](https://github.com/andytechh/JeepQTrack_Device) handles passenger counting with a camera and a project-trained YOLOv8 model.

## Run a development build

Install the dependencies with `npm install`. Use a configured development backend and the appropriate test account for the role you want to explore.

| Command | Purpose |
| --- | --- |
| `npm run start:commuter` | Start Expo with the commuter experience |
| `npm run start:staff` | Start Expo with the staff experience |
| `npm run android` | Launch the staff experience on Android |

For location features, grant location access on a test device. Live vehicle data requires an active data source. See the [Expo development build guide](https://docs.expo.dev/develop/development-builds/introduction/) for device setup.
