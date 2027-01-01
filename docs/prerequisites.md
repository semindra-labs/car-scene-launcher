# Before you install Car Scene

Check this list first. It takes a few minutes, and everything here is done with the car parked.

## The car

| | |
|---|---|
| Android | 9 or later. Android 10 is what it was tested on. |
| Graphics | OpenGL ES 2, which practically every Android screen has |
| Screen | Landscape. Tested at 1920 x 1080. |
| Free space | About 300 MB. The app is 113 MB, because the maps of Sri Lanka are inside it. |
| Live wallpapers | Needed only for the wallpaper. Without them, Car Scene still works as an app or as the home screen. |
| GPS | For the speed, the trip card and the map view |
| Internet | Only for the weather. Maps and navigation work without it. |

**Tested on one car only**, with Android 10. Another car may show the scene differently, block some screens or refuse apps from outside its own store.

**The maps cover Sri Lanka only.** Elsewhere the car scene works, but the map view has nothing to show.

The 3D car is always the same model in several colours. It does not change to match your car.

## The computer

- Windows, macOS or Linux, on the same Wi-Fi as the car
- `adb`, from Google's [SDK Platform-Tools](https://developer.android.com/tools/releases/platform-tools). Unpack it and open a terminal in that folder.
- The app, `CarScene-1.2.0.apk`, from the [releases page](https://github.com/semindra-labs/car-scene-launcher/releases)

## Connect the computer to the car

1. Turn on **wireless debugging**, also called **ADB over network**, in the car's developer options. Where these options are, and whether they can be opened at all, differs from car to car.
2. Find the car's address in its Wi-Fi settings. It looks like `192.168.x.x`.
3. On the computer, with the car's own address:

       adb connect 192.168.x.x:5555

4. The car asks whether to allow debugging from this computer. Allow it.
5. Check the connection:

       adb devices

   The car's address should be listed with `device` after it. If it says `unauthorized`, the question on the car's screen has not been answered yet.

Turn wireless debugging off again when you have finished. While it is on, others on the same Wi-Fi can try to connect.

## Good to know first

- Install at your own risk. An app from outside the car maker's store may affect support or warranty.
- Do not disable the car's own launcher. It is the way back.
- Coming from a test build (`-debug.apk`), remove that app first, because it is signed with another key. This deletes its trip totals and saved places. From release 1.1.2, 1.2.0 installs over it and keeps them.

Next: [Set Car Scene as the wallpaper](wallpaper.md)
