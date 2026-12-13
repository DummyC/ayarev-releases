# AyaRev

An Android app that gives an e-bike an engine sound. It follows your speed using GPS and the
phone's motion sensors, and plays an engine that revs, shifts and idles to match.

Every sound is synthesized live by a small engine model. There are no recordings. It comes
with profiles for popular e-bikes and e-trikes in the Philippines, and the gearing scales to
any bike's top speed.

This repository has the free Android builds. Free, no ads, no account.

> **Status: pre-release.** Ride mode is still being tuned from real rides.

## Install

1. On your Android phone (Android 8.0 or newer), open [Releases](https://github.com/DummyC/ayarev-releases/releases)
   and download the latest `AyaRev-….apk`.
2. Open it. If asked, allow your browser or file manager to install unknown apps.
3. New versions install over old ones as updates and keep your settings.
4. Optional: check the file against the `.sha256` file next to it.

## Using it

- **Four tabs:** *Ride* (the gauge, start and stop, throttle or sensor status, volume),
  *Sound* (engines and loudness), *Bike* (bikes and top speed) and *Rides* (ride stats).
  Settings are under the gear icon.
- **Appearance:** pick a color palette (Lilac, Rose, Ocean, Mint or Amber) or your
  wallpaper's colors on Android 12 and newer; light, dark or as the system is set;
  *Pure black* for AMOLED screens; and *Reduce animations* for slower phones.
- **Power-saving audio on rides** (under the gear icon, *Audio*, on by default): bigger
  audio buffers while riding, for less battery. Turn it off if the sound crackles.
- **Garage mode:** rev the engine with an on-screen throttle and brake. No bike needed, so
  it's a good way to try every engine.
- **Ride mode:** mount the phone firmly on the bike and ride. For the first minute, speed up
  and slow down a few times so the app learns which way is forward. A loose holder makes
  this unreliable.
- **Background playback:** the engine keeps playing with the screen off. Stop it from the
  app or from the notification.
- **Bike profiles:** Hatasu Aya, Kumi, Nero and Vivi; NWOW GB2 and WSP; Yadea RS20, T5,
  EPOC and Velax; Keso K350X and Supreme EV; the e-trikes Hatasu Mako 2, Haru, Hero and
  Hero 2, NWOW ERV and ERVS3; and the 4-wheeled Hatasu Buggy. Each sets a top speed and a
  fitting engine sound. Listed top speeds vary, so you can adjust yours.
- **Engines:** City Scooter, Two-Stroke Buzz, Underbone 4-Speed (like a classic tricycle),
  V-Twin Cruiser, Inline-4 Sport and Turbine.
- **Rides:** each ride is summed up (distance, time, top and average speed, highest revs,
  gear changes), without locations. Your last ride is shown in the *Rides* section.
- **Advanced options:** a rev loudness cap that keeps hard revving from getting louder than
  you set without making idle quieter; quiet mode for night rides (softer, with no backfire
  pops and gentler gear changes); and a volume boost for speakers that are too quiet even at
  full phone volume.

Car engines, sound effect controls, building your own engine, adding your own bikes, ride
automation and ride totals are part of *AyaRev Plus*, a paid tier that isn't in these builds.
They show as locked in the app.

**Permissions:**
- **Location** is used only in Ride mode, for GPS speed.
- **Notifications** show the playback notification and its Stop button.

Optional ride logs keep only sensor readings and speed, never your location, and stay on the
phone.

**Ride safely:** use a speaker mounted on the bike rather than earbuds, and keep the volume
low enough to hear traffic.

---

AyaRev is an independent project and is not affiliated with Hatasu, NWOW, Yadea, Keso or any
other bike maker named in the app, or with any car maker.
