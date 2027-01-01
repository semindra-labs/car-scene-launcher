# Set Car Scene as the wallpaper

As the wallpaper, Car Scene stands behind the car's own cards and climate bar, which go on working as before. Do this with the car parked, after [the prerequisites](prerequisites.md).

## 1. Install the app

    adb install -r CarScene-1.2.1.apk

It takes a few minutes over Wi-Fi and ends with `Success`.

## 2. Open it and set the wallpaper

1. Open **Car Scene** from the car's list of apps. If it is not in the list, open it from the computer:

       adb shell am start -n app.carscene/.HomeActivity

2. Allow the location when the car asks. Speed, trip card, sunrise times and the map view need it.
3. Press the blue **Set as wallpaper** button at the top right.

   ![Car Scene as an app, with the blue button at the top right](screenshots/car-app.jpg)

4. The car shows a preview. Press **Set wallpaper** there; the words may differ a little.
5. Press the car's home button. The car stands behind the cards, and the greeting plays once.

   ![Car Scene as the wallpaper, with the music light on](screenshots/car-music.jpg)

The blue button disappears once the wallpaper is set.

## 3. Switch on the music light (optional)

The light round the car takes its colours from the cover of the song. Android calls the permission for this **notification access**. Car Scene uses it only to see what is playing and does not read notifications.

1. In Car Scene, open the app drawer (the nine squares) and press **Music light**, then **Allow**.
2. If the car says that it does not support this, allow it once from the computer:

       adb shell cmd notification allow_listener app.carscene/app.carscene.MediaAccessService

3. Play a song and go to the home screen. The light shows round the car in the car scene and on the road under it in the map view, but only with players that share their cover.
4. To let the light pulse with the music, press **Music light** again, then **Follow the beat**, and allow the question about recording audio. The microphone stays off.

## 4. Make it yours

- **Your name in the greeting:** in the app drawer, press **Greeting**.
- **Colours:** double-tap the car for another colour, and the background for another background.
- **Weather:** tap the weather at the left to choose it yourself, or leave it on automatic.
- **Map view:** press the button at the bottom left. The car button there brings the car scene back.

## After an update

The car goes back to its own wallpaper each time Car Scene is updated. Open the app and press **Set as wallpaper** again. Permissions, name and saved places stay.

## If something does not work

| What you see | What to do |
|---|---|
| The blue button is not there | Car Scene is already the wallpaper or the home screen, or the map view is open. Press the car button at the bottom left first. |
| "This car's software has no live wallpaper screen" | Use it [as the home screen](../README.md#installing) instead. |
| It looks like an ordinary app, without the car's cards | You have opened the app itself. Press the car's home button. |
| No weather | Automatic weather needs internet and a first GPS position, and **Weather** must not be off in the app drawer. |
| The weather is wrong | Automatic weather is an estimate for the area. Tap the weather in the car scene and choose what you see outside. |
| No speed | It needs the location permission and a GPS signal, so try it outdoors. |
| No music light | Check step 3. The song has to be playing, and **Music light** has to be on. |
| The light does not follow the beat | Check point 4 of step 3. Some players do not share their sound; the light then shines without the beat. |
| `INSTALL_FAILED_UPDATE_INCOMPATIBLE` | The installed app is signed with another key. Remove it first with `adb uninstall app.carscene`. This deletes its trip totals and saved places. |

## Going back

Choose another wallpaper in the car's settings, or remove the app; the car then shows its own again:

    adb uninstall app.carscene

Before you drive, check while parked that the reversing camera and the climate bar work as before.
