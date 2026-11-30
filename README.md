# FS22_AutoDrive
FS22 version of the AutoDrive mod

### Latest Release: 2.0.1.8
![GitHub all releases](https://img.shields.io/github/downloads/Stephan-S/FS22_AutoDrive/total?label=Downloads&style=plastic)  
Direct Download: https://github.com/Stephan-S/FS22_AutoDrive/releases/latest/download/FS22_AutoDrive.zip

## Discord Server:
For help & support, feel free to join us on Discord: 
https://discord.gg/2XfnM59DFy

### For a little thank you
If you like our work, feel free to buy us a coffee (of which we drink quite a lot :D )  
For now, there is no general link for the team, so each contributer can post his/her preferred donation link here :-)  
But remember, this is absolutely not required. We value any issues and feature requests the same!  
And to all who do donate: Thank you very much :-)

#### Stephan (Founder):
https://www.paypal.me/StephanSchlosser

#### Iwan1803 (Community Manager, Supporter & Tester):
https://iwan1803.de/urls/tip

#### Axel & Tommo (Modder)

#### Willi (Supporter & Tester)

## Course Editor
The course editor is now maintained by @KillBait and can be found here:
https://github.com/KillBait/AutoDrive_Course_Editor

## Releasing (this fork)
Distribution zips are built by GitHub Actions — **no Lua minification** (readable scripts, same as upstream / ModHub practice).

1. Merge your changes to `main`.
2. Publish a GitHub Release with the desired version tag (a leading `v` is OK).
3. The [Release](.github/workflows/release.yml) workflow writes that version into `modDesc.xml` **inside the zip only**, then attaches `FS22_AutoDrive.zip` (flat layout: `modDesc.xml` at zip root).

Manual dry-run: Actions → **Release** → Run workflow (optional version input; uploads a zip artifact only).
