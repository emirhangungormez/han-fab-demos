# HAN Fab Demos

Demo projects for HAN Interactive Entertainment plugins on Fab. Each demo is an Unreal Engine 5.8 project. **The demos do not contain the plugins**: get the plugin from Fab first, then open the demo. Download from [Releases](../../releases).

| Plugin | Engine | Demo | Documentation |
|---|---|---|---|
| Mover Bodycam Shooter Kit | UE 5.8 | [Download](../../releases/tag/mover-bodycam-shooter-kit-ue5.8-v1.0) | [Docs](https://han.emirhangungormez.com.tr/docs/fab/moverbodycam/) |
| Blood for GASP | UE 5.8 | [Download](../../releases/tag/blood-for-gasp-ue5.8-v1.0) | [Docs](https://han.emirhangungormez.com.tr/docs/fab/bloodforgasp/) |

## How to open a demo

1. Get the plugin from Fab and install it to Unreal Engine 5.8 (Fab / Epic Games Launcher: *Install to Engine*). Or copy the plugin folder into the demo's `Plugins` folder.
2. Download every `.partN.rar` file of the demo into one folder.
3. Open `part1.rar` with WinRAR or 7-Zip and extract. The other parts are read automatically.
4. Open the `.uproject` file with Unreal Engine 5.8. If it asks to build, let it (needs Visual Studio with the C++ game workload).

Without the plugin the editor reports a missing plugin and the demo does not open.

The demos are built on the Game Animation Sample from Epic Games.
