# Framework Power

A fork of Omarchy's power panel for Framework laptops. It adds a **charge
limit** row that reads and sets the Framework EC limit through
[`framework_tool`](https://github.com/FrameworkComputer/framework-system) —
something the stock Omarchy panel cannot do, because the kernel's
`cros_charge_control` driver refuses to load on Framework machines and UPower
therefore reports no charge threshold.

The panel is otherwise the Omarchy power panel: battery status, charge rate,
usage history, power profiles and sleep estimates.

> **Name:** the project and repository are called **Framework Power**
> (`framework.power`). The Omarchy plugin ID stays **`stikkx.power`**, because
> plugin IDs follow `<author>.<name>`; `framework.power` would look like an
> official Framework plugin and could collide.

## Requirements

- A Framework laptop (the helper uses Framework's EC charge-limit command).
- Omarchy (the QML is built on its shell components).
- [`framework-system`](https://archlinux.org/packages/extra/x86_64/framework-system/)
  for `framework_tool` (`omarchy pkg add framework-system` on Arch).
- `polkit` and `systemd` (both are part of an Omarchy install).

## Install

```bash
git clone https://github.com/stikkx/framework.power.git \
  ~/.config/omarchy/plugins/stikkx.power

# root helper + polkit action + boot service (asks for your password once)
pkexec /bin/bash ~/.config/omarchy/plugins/stikkx.power/helper/install.sh install

# put it on the bar; remove the stock power widget if it is still there
omarchy bar put stikkx.power --section right
omarchy plugin disable omarchy.power   # optional, only if both icons show
```

Open the panel with **Super+Ctrl+P** or by clicking the battery icon. Toggle
**Charge to only 80%**. The default is 80 %; change `fwDefault` in `Panel.qml`
to pick another value (the helper accepts 25–100).

The saved limit is re-applied at boot by
`stikkx-framework-charge-limit.service`, after the firmware has put its BIOS
value back. If you prefer the BIOS setting to be authoritative, disable that
service.

## What it changes in the power panel

- `fwHelper`, `fwDefault` (80), `fwSupported`, `fwLimit` properties.
- `chargeLimitSupported`, `chargeLimitEnabled`, `chargeLimitFraction` and
  `chargeLimitLabel` use the Framework helper when UPower has no threshold.
- `fwCheckProc` probes the helper at startup; `fwGetProc` reads the EC limit
  after login and on every panel open; `limitProc` writes it.
- The charge-limit toggle sets 80 % / 100 % through the helper in Framework
  mode; the one-time top-up row is hidden there.
- IPC: `frameworkState` (JSON) and `frameworkToggle` (80 ↔ 100).

## Installed system files

| Path | Purpose |
|------|---------|
| `/usr/local/libexec/stikkx-framework-charge-limit/charge-limit` | root helper: `get`, `set <25-100>`, `apply`, `info` |
| `/usr/share/polkit-1/actions/de.stikkx.framework-charge-limit.policy` | lets the active local session run only that helper through pkexec without a password |
| `/etc/systemd/system/stikkx-framework-charge-limit.service` | at boot, re-applies the saved limit after the firmware restored its BIOS value |
| `/var/lib/stikkx-framework-charge-limit/limit` | last chosen limit |

The helper source and installer live in [`helper/`](helper/).

## Use from scripts

```bash
omarchy-shell omarchy.power frameworkState
omarchy-shell omarchy.power frameworkToggle
```

The helper itself can be used directly for other values:

```bash
pkexec /usr/local/libexec/stikkx-framework-charge-limit/charge-limit get
pkexec /usr/local/libexec/stikkx-framework-charge-limit/charge-limit set 80
```

## Uninstall

```bash
pkexec /usr/local/libexec/stikkx-framework-charge-limit/uninstall
omarchy plugin remove stikkx.power
omarchy bar put omarchy.power
```

## Credits and license

- The power panel is derived from Omarchy's `omarchy.power`
  (Copyright © David Heinemeier Hansson, MIT).
- The privileged helper is adapted from the DMS plugin *Framework Charge
  Limit* by Hadrien Boutteville (MIT).
- Framework Power fork, changes and packaging: **stikkx**.

See [LICENSE](LICENSE). The upstream MIT notices are kept in the license and
in the helper headers.
