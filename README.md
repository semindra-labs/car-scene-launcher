# Car Scene

A 3D car for the screen of a car that runs Android 10, as a live wallpaper or as a home screen. One button changes it to a 3D map of Sri Lanka that follows the car, with navigation and the front camera. Maps and navigation work offline. Only the weather uses the internet, and it can be switched off.

![Car Scene as the wallpaper of the car, at dusk](docs/screenshots/car-screen.jpg)

On the car's own screen, parked, with the live weather.

**Start here:** [Before you install](docs/prerequisites.md) · [Set it as the wallpaper](docs/wallpaper.md) · [Download](https://github.com/semindra-labs/car-scene-launcher/releases) · [Video and pictures](#screenshots)

**Status:** version 1.2.0 rebuilds the expressways, with signs, crash barriers, toll plazas and cards for joining, exits and leaving. It brings Colombo closer to the real city, with its skyline, seafront, landmarks, port and night lights, and adds the music light, paved towns, mapped street details and livelier water. It has been tested on one car, parked and while driving. Checked in detail while parked: the music light with Spotify, the car scene as wallpaper at 30 pictures a second, speed at a standstill, live weather, and the reality view with its small map at about 30 pictures a second. Not confirmed yet: that the car scene stays after the greeting.

## Car scene

- Drag to turn the car, pinch to zoom.
- Tap a door to open or close it in the picture. Tap elsewhere on the car to switch the lights.
- Double-tap the car to change its colour, or the background to change that: automatic (follows the sun), slate, violet, dark studio, daylight.
- On the home screen, press and hold the wheels, bonnet, doors, roof or boot to give that part an app. A tap then opens the app.
- While driving, the wheels turn and faint streaks move along the floor. The faster the car, the livelier they get, and their colour and that of the wheel rims goes from blue through green to orange. In bends the front wheels steer and the body leans in. Left alone, the car sways slowly.
- While music plays, light round the car takes two colours from the cover: a glow on the floor, a tint along the horizon and, while parked, the wheel rims. It fades from song to song and goes out when the music stops. This needs notification access, see [Permissions](#permissions). **Music light** in the settings of the reality view or in the app drawer switches it off.
- On the left are the GPS speed, the direction and the weather. What is not known is left out. While parked, the direction is the last one driven.
- During a route, a card at the bottom shows the arrival time, the distance and minutes left, and the place. A tap on it opens the reality view.
- When the screen starts, or after ten minutes behind other apps, the car greets you: its doors close, at night the lamps come on, and the view goes once round it. With a name set under **Your name** in the settings of the reality view, or **Greeting** in the app drawer, it says, for example, "Good evening, Adam". The name stays in the car. The car scene stays after the greeting, even if the reality view was open before, unless a route was being followed less than ten minutes before. A touch ends the greeting, and it does not start while driving. The doors in it are only a picture and say nothing about the real ones.
- The automatic background shows the weather: rain, clouds, fog or sun. Rain shows only when it would be noticeable and more than half of six weather models agree. It is still an estimate for the area, not a measurement at the car, so a local shower can be missed.

The home screen also has five app shortcuts, media controls, a clock and trip card, and an app drawer. The drawer holds the settings of the reality view, the greeting, the music light, the weather switch, the car data check, **Set as wallpaper** and the way to the car's own home screen.

![The music light on the car](docs/screenshots/car-music.jpg)

The music light on the car's own screen, by day, with a cover of few colours.

## Reality view

| | |
|---|---|
| ![Reality mode on the car](docs/screenshots/car-reality-houses.jpg)<br>Reality mode | ![Drive mode on the car](docs/screenshots/car-reality.jpg)<br>Drive mode |

The same place on the car's own screen, parked at sunset.

The button at the bottom left opens it. It has three more:

- **Camera:** front camera on or off. It closes when another screen comes in front, when the car uses a camera, or when the picture stops. Nothing is recorded. It is not a parking aid: distances look wrong.
- **Navigation:** choose a place while the car stands. During a route the button ends it. Routes are worked out offline and know no traffic, closed roads or new roads. Road signs come first.
- **On an expressway:** a blue sign with its number and name comes in when the car joins, and light runs ahead along the edges of the road three times. The view draws back a little. The next exit stands below the speed; in the last 2 km a card counts down to it, with three, two and one bars at the end. After leaving, a card says how far and how long the drive was. While a route is being followed, its own turns take the place of the exits.
- **Settings:** Reality mode (trees, houses, sky) or Drive mode (plain grey, with lit windows and street lamps at night), the light, the name for the greeting, and the music light.

Drag to look around, pinch to zoom. The button below the speed, or a double tap, brings the view back behind the car. Tap the small map to zoom it, hold it to keep north up. Tall buildings are drawn lower there, and where houses hide the blue route it shines through.

Roads, names, building outlines, water and coast come from the map. So do zebra crossings, traffic lights, bus stops, railways, level crossings and their barriers: they appear only where somebody has added them to OpenStreetMap, so many are missing. The same goes for turn arrows, traffic islands, rows of trees, port cranes, flagpoles, breakwaters, and the colours, materials and roof shapes of buildings. The traffic lights show no signal and the barriers always stand open, because the app cannot know more. **Watch the real ones.**

Expressways have wide shoulders, crash barriers, blue signs before each exit, limit signs and toll plazas. The names, distances, exits, limits and toll plazas come from the map. That the Colombo - Katunayake Expressway has lamps in the median, the exact place of a sign, the look of a plaza, the bushes in the median and the studs that shine in the headlamps follow from photos or are a guess.

Where a place is densely built-up, the ground is paved and the streets have pavements. How dense it is comes from the buildings and streets on the map; the paving itself is a guess. So are the beaches, waves and banks along the water, the rocks between the railway and the sea in Colombo, the red lights on high towers, the city lights mirrored in the Beira Lake, the walls of The Mall in Port City and where weeds grow on the sand there, and most fronts, roofs, trees, street lamps, bridge heights and many lane counts. The ground is flat. What stands between the view and the car fades away.

Famous places have a shape of their own, simplified and set where OpenStreetMap has them: Sigiriya, Ruwanwelisaya, Jetavanaramaya, Abhayagiriya, Kalutara Bodhiya, the Temple of the Tooth, Nallur Temple, the Red Mosque, the lighthouses of Galle and Dondra Head, the clock towers of Galle and Colombo, Independence Memorial Hall, Colombo Town Hall, the old and the new Parliament, Nelum Pokuna Theatre, Altair, the Lotus Tower, the Shangri-La hotel, One Galle Face with its offices, two residential towers and shopping centre, the Friendship Bridge and The Mall of Port City, the World Trade Center, the Bank of Ceylon tower, Cargills, Galle Face Hotel, Seema Malaka, Sambodhi Chaitya, the Buddha of Viharamahadevi Park, the National Museum, Khan Clock Tower, Jaffna Public Library, Ambuluwawa Tower and the Nine Arch Bridge. Gangaramaya, Fort Station, the Dutch Hospital and Cinnamon Life are only the outlines of the map.

## Screenshots

The pictures at the top, of the music light and under [Reality view](#reality-view) are screenshots from the car, with the song that was playing painted over. The one of the music light is from 1.2.0, the others from an earlier version. Those below are drawn on a PC with the app's own code. The car's own cards and climate bar in them are cut out of the same screenshots. Not shown: the front camera, the app's home screen and the panel for choosing a place, which need the car.

**Video**

[![The greeting at night, the music light, then parts of the drives](docs/video/car-scene.gif)](docs/video/car-scene.mp4)

[The whole video](docs/video/car-scene.mp4) (one minute, with music) shows the greeting, the music light, the colours that follow the speed, navigation in Colombo, joining an expressway, the airport expressway at night, the countdown to an exit in Drive mode, the sea front of Colombo, and Fort at night. It is drawn on a PC as well: the drives are simulated, and the name, the weather and the covers are examples. The music is made by a script, without recordings of others.

**Car scene**

| | |
|---|---|
| ![Clear day](docs/screenshots/scene-day.jpg)<br>Clear day | ![Night, with the lights on](docs/screenshots/scene-night.jpg)<br>Night, with the lights on |
| ![Driving in the rain](docs/screenshots/scene-rain.jpg)<br>Driving in the rain | ![The greeting at night](docs/screenshots/scene-welcome.jpg)<br>The greeting at night, with an example name |
| ![Driving](docs/screenshots/scene-driving.jpg)<br>Driving, with a route | ![The music light at night, with an example cover](docs/screenshots/scene-music.jpg)<br>The music light at night, with an example cover |

**Expressways**

| | |
|---|---|
| ![Joining the Southern Expressway](docs/screenshots/expressway-join.jpg)<br>Joining the Southern Expressway | ![Close to an exit, in Drive mode](docs/screenshots/expressway-exit.jpg)<br>Close to an exit, in Drive mode |
| ![The Colombo - Katunayake Expressway at night](docs/screenshots/expressway-night.jpg)<br>The Colombo - Katunayake Expressway at night |  |

**Colombo**

| | |
|---|---|
| ![Along the sea and the railway](docs/screenshots/colombo-sea.jpg)<br>Along the sea and the railway | ![The clock tower in Fort](docs/screenshots/colombo-fort.jpg)<br>The clock tower in Fort |
| ![The skyline from Port City, with the view turned](docs/screenshots/colombo-skyline.jpg)<br>The skyline from Port City, with the view turned | ![The same at night](docs/screenshots/colombo-night.jpg)<br>The same at night |

**Navigation**

| | |
|---|---|
| ![Before a turn, in Drive mode](docs/screenshots/nav-turn.jpg)<br>Before a turn, in Drive mode | ![On the way, in Reality mode](docs/screenshots/nav-guide.jpg)<br>On the way, in Reality mode |
| ![The large map with a route](docs/screenshots/map-route.jpg)<br>The large map with a route | ![The large map in the dark](docs/screenshots/map-dark.jpg)<br>The large map in the dark |

**Drive mode**

| | |
|---|---|
| ![Parked](docs/screenshots/drive-parked.jpg)<br>Parked | ![Settings open, automatic light](docs/screenshots/drive-settings.jpg)<br>Settings open, automatic light |
| ![Sunset](docs/screenshots/drive-sunset.jpg)<br>Sunset | ![Expressway in the dark](docs/screenshots/drive-dark.jpg)<br>Expressway in the dark |
| ![Colombo at night, with lit windows and street lamps](docs/screenshots/drive-night.jpg)<br>Colombo at night, with lit windows and street lamps | ![Expressway bridge with side walls](docs/screenshots/drive-expressway.jpg)<br>Expressway bridge with side walls |

**Reality mode**

| | |
|---|---|
| ![Light](docs/screenshots/real-light.jpg)<br>Light | ![Sunset](docs/screenshots/real-sunset.jpg)<br>Sunset |
| ![Dark](docs/screenshots/real-dark.jpg)<br>Dark | ![In the city](docs/screenshots/real-town.jpg)<br>In the city |
| ![The road below the expressway bridge](docs/screenshots/real-underpass.jpg)<br>The road below the expressway bridge | |

**Landmarks**

| | |
|---|---|
| ![Sigiriya](docs/screenshots/place-sigiriya.jpg)<br>Sigiriya | ![Kalutara Bodhiya](docs/screenshots/place-kalutara.jpg)<br>Kalutara Bodhiya |
| ![Ruwanwelisaya](docs/screenshots/place-ruwanwelisaya.jpg)<br>Ruwanwelisaya | ![Nelum Pokuna Theatre](docs/screenshots/place-nelum-pokuna.jpg)<br>Nelum Pokuna Theatre |

The weather in the pictures is made up. Map data: © OpenStreetMap contributors (ODbL), Google Open Buildings 2.5D (CC BY 4.0), changed.

## Installing

Do this parked:

1. **[Before you install](docs/prerequisites.md):** what the car and the computer need, and how to connect them.
2. **[Set it as the wallpaper](docs/wallpaper.md):** step by step, with pictures, the music light and what to do when something does not work.

In short:

    adb install -r CarScene-1.2.0.apk
    adb shell am start -n app.carscene/.HomeActivity

Then press the blue **Set as wallpaper** button. After an update the car goes back to its own wallpaper, so press it again.

**As the home screen:** first note the name of the car's own, then switch:

    adb shell cmd package query-activities --brief -a android.intent.action.MAIN -c android.intent.category.HOME
    adb shell cmd package set-home-activity app.carscene/.HomeActivity

To allow media controls and the music light:

    adb shell cmd notification allow_listener app.carscene/app.carscene.MediaAccessService

To go back:

    adb shell cmd package set-home-activity <the name noted above>
    adb uninstall app.carscene

Do not disable the car's own launcher (`com.android.launcher3`); it is the fallback. Before driving, check while parked that the reversing camera and climate bar still work.

## Permissions

- **Location:** for the trip card, sunrise times and the reality view. The app stores trip totals, a position rounded to a tenth of a degree (about 11 km), the last place of the reality view, and the places chosen for navigation. It never stores the route driven.
- **Internet:** only for the weather. About every 20 minutes, while the car scene is on the screen, the app sends that rounded position to Open-Meteo, which may keep it with the internet address in its logs for up to 90 days. Nothing is sent after **Weather** is turned off in the app drawer.
- **Notification access:** for the media controls and the music light, because Android shows the playing song only to apps that have it. The app does not read notifications. The cover is looked at in the car and is neither kept nor sent.
- **Camera:** only for the camera button.
- **Car data (`BYDAUTO_*`):** only for the car data check, which lists what the car shares with an ordinary app. It calls only methods that start with "get" and requests no `*_SET` permission. These names belong to the car's own software and cannot be changed.

## Licence

This page holds the app and its guides. The source code is not published.

The app, the guides, the 3D car and the scenery are under the [MIT licence](LICENSE). It does not cover:

- the map files `roads.bin`, `land.bin`, `nav.bin`, `details.bin`, `city.bin` and `highways.txt` inside the app, and pictures of the maps. To get these files, open the `.apk` as a zip file and look in `assets`. They are made from the map data and building heights listed under [Sources](#sources), whose terms apply. The map files are available under the [ODbL 1.0](https://opendatacommons.org/licenses/odbl/1-0/), and a changed version that you pass on stays under it.
- names, logos and app icons of others in the pictures and the video, such as those on the car's own cards.

The weather service is free for non-commercial use only. Anyone who uses the app commercially needs their own agreement with Open-Meteo.

## Sources

- Map data © OpenStreetMap contributors, [ODbL](https://www.openstreetmap.org/copyright).
- Building heights: [Open Buildings 2.5D Temporal](https://sites.research.google/gr/open-buildings/temporal/) (2023) by Google, CC BY 4.0, reduced to one height for each building.
- Weather data by [Open-Meteo.com](https://open-meteo.com/), [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/). Its free service is for non-commercial use only.
- The car's shape was measured from these photos, none of which is in the app. All are CC BY-SA 4.0:
  - [2024 BYD Atto 3 Dynamic EV in Boulder Gray, 07-19-2024.jpg](https://commons.wikimedia.org/wiki/File:2024_BYD_Atto_3_Dynamic_EV_in_Boulder_Gray,_07-19-2024.jpg), Ethan Llamas
  - [2023 BYD Atto 3 10.jpg](https://commons.wikimedia.org/wiki/File:2023_BYD_Atto_3_10.jpg), Calreyn88
  - [2023 BYD ATTO 3 Ultra front.jpg](https://commons.wikimedia.org/wiki/File:2023_BYD_ATTO_3_Ultra_front.jpg), LuvsMG481
  - [2023 BYD ATTO 3 Ultra rear.jpg](https://commons.wikimedia.org/wiki/File:2023_BYD_ATTO_3_Ultra_rear.jpg), LuvsMG481
  - [2023 BYD Atto 3 in Climbing Grey, rear left.jpg](https://commons.wikimedia.org/wiki/File:2023_BYD_Atto_3_in_Climbing_Grey,_rear_left.jpg), Mr.choppers

This is an unofficial personal project. Names of car makers and models belong to their owners.
