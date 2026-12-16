# HAN Fab Demos

Demo projects for HAN Interactive Entertainment plugins on Fab. Each demo is an Unreal Engine project, one release per engine version (5.8 and 5.9). **The demos of paid plugins do not contain the plugin**: get it from Fab first, then open the demo. The BodycamKit demo is free and already contains its plugin. Download from [Releases](../../releases).

| Plugin | Engine | Demo | Documentation |
|---|---|---|---|
| Mover Bodycam Shooter Kit | UE 5.9 | [Download](../../releases/tag/mover-bodycam-shooter-kit-ue5.9-v1.0) | [Docs](https://han.emirhangungormez.com.tr/docs/fab/moverbodycam/) |
| Mover Bodycam Shooter Kit | UE 5.8 | [Download](../../releases/tag/mover-bodycam-shooter-kit-ue5.8-v1.0) | [Docs](https://han.emirhangungormez.com.tr/docs/fab/moverbodycam/) |
| BodycamKit (free) | UE 5.9 | [Download](../../releases/tag/bodycamkit-ue5.9-v1.0) | [Docs](https://han.emirhangungormez.com.tr/docs/fab/bodycamkit/) |
| BodycamKit (free) | UE 5.8 | [Download](../../releases/tag/bodycamkit-ue5.8-v1.0) | [Docs](https://han.emirhangungormez.com.tr/docs/fab/bodycamkit/) |
| Blood for GASP | UE 5.9 | [Download](../../releases/tag/blood-for-gasp-ue5.9-v1.0) | [Docs](https://han.emirhangungormez.com.tr/docs/fab/bloodforgasp/) |
| Blood for GASP | UE 5.8 | [Download](../../releases/tag/blood-for-gasp-ue5.8-v1.0) | [Docs](https://han.emirhangungormez.com.tr/docs/fab/bloodforgasp/) |

## How to open a demo

1. Paid plugins only: get the plugin from Fab and install it to the matching Unreal Engine version (Fab / Epic Games Launcher: *Install to Engine*). Or copy the plugin folder into the demo's `Plugins` folder.
2. Download every `.partN.rar` file of the demo into one folder.
3. Open `part1.rar` with WinRAR or 7-Zip and extract. The other parts are read automatically.
4. Open the `.uproject` file with the engine version of the release. If it asks to build, let it (needs Visual Studio with the C++ game workload).

Without the plugin the editor reports a missing plugin and the demo does not open.

The demos are built on the Game Animation Sample from Epic Games.

## License and what is in this repository

- The paid plugins (Mover Bodycam Shooter Kit, Blood for GASP) are **proprietary** and are **not in this repository or its releases**. They are licensed under the Han Studio Plugin License that comes with each plugin; companies with USD 1,000,000 or more in gross annual revenue need the Professional license. They may not be shared, re-uploaded or used to train or feed AI systems.
- The demo projects are for evaluating and learning with a purchased plugin. Do not repack or re-host them.
- Content made by Epic Games (Game Animation Sample, UEFN mannequin) stays under Epic's terms.
- One release per engine version, tagged `<product>-ue<version>-v<n>`. Engine versions 5.8 and 5.9 are available.

See [NOTICE.md](NOTICE.md).
