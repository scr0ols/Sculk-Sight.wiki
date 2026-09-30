# Troubleshooting installation and launch

This page covers installation and launch issues with v1.0.0. Check the [installation requirements](Installation) before following the steps below.

## Minecraft reports an incompatible version

Check that the instance uses **Minecraft 26.2** and **Java 25**. Confirm that the Sculk Sight jar has version `1.0.0+26.2` and matches the instance's loader. The `+26.2` suffix does not indicate support for other Minecraft versions.

## A dependency or loader is missing

For Fabric, check that the instance has Fabric Loader **0.19.3 or newer** and Fabric API **0.158.0+26.2 or newer**. For NeoForge, check that it has NeoForge **26.2.0.75 or newer**; Fabric API is not required. After correcting the installation, launch the client again.

## The wrong Sculk Sight jar is installed

The Fabric jar is named `fabric-sculksight-1.0.0+26.2.jar`; the NeoForge jar is `neoforge-sculksight-1.0.0+26.2.jar`. Check the instance's `mods` directory and keep only the jar that matches its loader. An older Sculk Sight jar may also cause a version conflict.

## The jar was installed on a server

Sculk Sight is client-side only. Move the jar out of the server's `mods` directory and install it in the player's client instance.

## The game still will not start

Open `logs/latest.log` in the game directory for the instance you launched. If Minecraft generated a crash report, check the same directory's `crash-reports` folder. Your launcher may use a separate game directory for each instance.

When [reporting an issue](https://github.com/scr0ols/Sculk-Sight/issues), include:

- Minecraft and Java versions
- Fabric Loader or NeoForge version, plus the Fabric API version if applicable
- Exact Sculk Sight jar filename
- Steps to reproduce the failure and the error shown
- Relevant log excerpt or crash report

Remove account names, access tokens, server addresses, and personal file paths before sharing logs.

## The shell is missing or looks wrong

Confirm that rendering is enabled with **G**, that the tracked row is enabled in [Settings](Settings), and that the detector is loaded in the client world. Check [How it works](How-it-works) for the difference between the shell and the detection indicator. If a world changed around a tracked detector, rerun the relevant find or toggle the detector so its shell is refreshed.

## A find returns no detectors

Check the detector type, use a radius from 1 to 512, and remember that the command searches the client's loaded detector index. Try `all` first:

```text
/sculksight find all 32 static
```

See [Finding detectors](Finding-detectors) for the two modes and their caps.

## A calibrated result says unknown

Unknown means the client could not safely use the calibrated sensor's current tuning information. Keep the sensor and its opposite-facing input neighbor loaded, allow client state to synchronize, and run the preview again. Do not treat unknown as tuning 0 or as a frequency mismatch. See [Event-aware previews](Event-aware-previews).

## A live find keeps changing

Run `/sculksight find off` to cancel it. That is also the purpose of `live` itself: it follows the player's position and is session-only. Use **Shown** to hide one selected shell, run another find to replace the query, or choose **Pin all** to turn the current selection into persistent tracked sensors. See [Finding detectors](Finding-detectors).

## The mod's text is in English while my game is in another language

That locale may not cover every string yet; Sculk Sight falls back to English for any key a translation has not filled in. Reports of missing or incorrect translations are welcome at the [issue tracker](https://github.com/scr0ols/Sculk-Sight/issues).
