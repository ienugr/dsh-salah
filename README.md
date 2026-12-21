# Salah for DeepSeek Harness

Salah adds daily prayer times, a next-prayer countdown, and a floating widget to DeepSeek Harness (DSH).

## Install from npm

[Salah 1.2.1 is published on npm](https://www.npmjs.com/package/@ienugr/dsh-salah/v/1.2.1). Install it from a DSH chat. You do not need a terminal, a separate npm install, or a build.

Requirements: DeepSeek Harness `0.2.1-rc.5` and Node.js `22.15` or newer on the machine running Harness Host. Other Harness versions have not been tested.

1. Open a DSH chat and paste this request:

   > Use `plugin_manager` to list my installed bundles. If `@local/dsh-salah` or `@icanhcorpse/dsh-salah` is installed, stop and tell me which one you found. Otherwise, use `install_bundle` to install `@ienugr/dsh-salah@1.2.1` from `https://registry.npmjs.org`. Tell me whether it installed and what I need to do next.

2. Approve the install if DSH asks. If DSH finds an older bundle, follow [Previous installations](#previous-installations) instead.
3. Restart or refresh DSH if Plugin Manager asks.

## Previous installations

Do not run the npm package alongside `@local/dsh-salah` or `@icanhcorpse/dsh-salah`.

1. Ask DSH to remove only the older Salah bundles it listed. Tell it not to delete settings or browser data.
2. Follow Plugin Manager’s instructions, including any restart or refresh. Wait for it to confirm the older bundles are unloaded before installing the npm package.
3. Send the [install request](#install-from-npm) again. To reuse existing settings, keep the same DSH profile and storage backend. Keep the same browser and site address to reuse the widget position.

## Set up prayer times

1. Open **Prayer times**.
2. Choose **AlAdhan** for worldwide online times, **MyQuran** for published Indonesian city timetables, or **Adhan** for offline calculations.
3. Choose a city, enter coordinates and a time zone, or select **Use current location** and grant browser permission.
4. Review your source, location and time zone, calculation method, and Asr convention. Check all three boxes, then select **Confirm reviewed setup**.

![Salah’s floating widget showing example prayer times](docs/images/salah-widget.webp)

The widget stays inside DSH. If you hide it, open **Prayer times** and select **Show floating widget**.

## Need help?

If installation fails, ask DSH for the Plugin Manager error and its suggested next step. [Report a problem](https://github.com/ienugr/dsh-salah/issues/new) with the error and your DSH and Node.js versions. Leave out credentials and private location details.

[Privacy](PRIVACY.md) · [Service terms and credits](THIRD_PARTY_NOTICES.md) · [Contributing](CONTRIBUTING.md) · [MIT license](LICENSE)
