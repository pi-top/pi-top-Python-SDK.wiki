On pi-topOS you can run the `pt-diagnostics` command to generate complete system information for you as a zip file. This is designed for situations when you are providing this information directly to a member of the pi-top team for diagnostic purposes. **It is not recommended to provide pt-diagnostics information publicly or to individuals you do not trust**, as in some circumstances it could include your personal information from your pi-top.

For other purposes such as opening a bug report on this repository, it should be sufficient to provide a smaller set of device information. The following table is provided in the bug issue template as an indication of key pieces of information to provide:

| OS version | `pitop` version | `pitopcommon` version | `pt-device-manager` version | Python3 version | Pi model | pi-top model |
| -------------------- | ----- | ----- | ----- | ----- | -- | ------- |
| pi-topOS Sirius C000 | 0.0.0 | 0.0.0 | 0.0.0 | 0.0.0 | 0A | pi-top0 |

The OS version information can be found on your pi-top in the files `/etc/pt-release` and `/etc/os-release`.

To get the installed version of the software packages, you can run a command such as `apt list python3-pitop`.

Your Python3 version can be found by runing `python3 --version`.