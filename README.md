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

## Module details and recovery

AutoTCP is documented as configuring ADB over TCP port 5555. Auto ADB Enable modifies boot-time ADB behavior, including the original package's automatic confirmation behavior. These are not ordinary applications; they modify debugging behavior at the system level. The second module includes an adbd component, so compatibility with a particular Android build and CPU architecture is especially important.

Before evaluation, confirm the test device can be recovered without ADB, retain the original boot image where applicable, and inspect module metadata and scripts. Use the official Magisk module-management interface and its documentation for the installed version. Verify module state after reboot and remove the module if the device behaves unexpectedly. Never expose a debugging listener to the Internet or disable authorization protections for production devices.

### Downloads and reference material

- [AutoTCP archive](AutoTCP.zip)
- [Auto ADB Enable archive](Auto_ADB_Enable.zip)
- [Official Magisk project](https://github.com/topjohnwu/Magisk)
- [Magisk community forum](https://forum.xda-developers.com/f/magisk.6100/)

The original README describes installing through the Modules tab and removing via the module-management controls. Exact menus differ between Magisk versions. Check the official recovery instructions before testing an older module.

## License and attribution

No standalone repository license is supplied. Individual archives may contain separate upstream components and terms. Review their attribution before redistribution.

Maintained by [lowji194](https://github.com/lowji194).

## Support the project

If this project is useful, consider starring the repository, reporting issues or supporting ongoing development.

---

## ☕ Buy me a coffee

If you find this project useful, consider buying me a coffee to support its maintenance and development. Thank you!

<p align="center">
  <a href="https://theloi.io.vn/pay/"><img src="https://raw.githubusercontent.com/lowji194/lowji194/main/assets/donate-card.svg" width="100%" alt="Support TheLoi — PayPal, VietinBank, USDT (BEP20)"></a>
</p>

- **PayPal:** `theloi194@gmail.com`
- **VietinBank:** `0963159294` — Nguyễn Thế Lợi
- **USDT (BEP20):** `0x51b43240b2f863a4c3697c710819814c8b39b158`
- **Donate Page & QR:** [theloi.io.vn/pay](https://theloi.io.vn/pay/)
