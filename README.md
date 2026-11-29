# Android Developer Modules for Magisk

Two packaged Magisk modules intended for development and test devices: AutoTCP and Auto ADB Enable.

[Tiếng Việt](README-VI.md) · [Issues](https://github.com/lowji194/Module-Magisk/issues)

> [!WARNING]
> These modules modify Android debugging behavior. They may weaken device security. Use only on dedicated devices you own, disconnected from untrusted networks, and review the archive contents before installation.

## Module catalog

| Archive | Intended purpose |
| --- | --- |
| [AutoTCP.zip](AutoTCP.zip) | ADB-over-TCP configuration for development devices |
| [Auto_ADB_Enable.zip](Auto_ADB_Enable.zip) | Modification of ADB behavior at boot |

The archives contain Magisk installation metadata and device-level scripts or components. They are legacy packages; current Android and Magisk compatibility has not been verified.

## Requirements and preparation

- A dedicated test device with a working Magisk installation.
- A complete backup and a documented recovery procedure.
- A verified compatible Android version and device architecture.
- A trusted development network.

Read the [official Magisk documentation](https://github.com/topjohnwu/Magisk) for current module installation and recovery procedures.

## Evaluation and rollback

Review the module files before installation and test on one disposable device first. Keep normal debugging authorization protections enabled. Verify that the device boots normally and that no debugging service is reachable from untrusted networks. Disable or remove the module through Magisk if it causes unexpected behavior, and reboot.

Do not install these modules on production, personal daily-driver or third-party devices. ADB access can allow privileged actions on a rooted device.

## Troubleshooting and reporting

Provide the device model, Android version, Magisk version, module name and a sanitized boot or installation log when reporting a problem. Never share personal device identifiers or debugging credentials.

## License and attribution

No standalone repository license is supplied. Individual archives may contain separate upstream components and terms. Review their attribution before redistribution.

Maintained by [lowji194](https://github.com/lowji194).
