# RebootMonitor for Intune and Android Enterprise

Managed configuration schema, Intune app configuration examples and setup notes for **[RebootMonitor](https://rebootmonitor.com/)**, a free Android app that records every reboot and the current uptime on the device, and reminds users when a restart is overdue.

[![Get it on Google Play](https://img.shields.io/badge/Google%20Play-RebootMonitor-168039?logo=googleplay&logoColor=white)](https://play.google.com/store/apps/details?id=app.rebootmonitor.mobile&listing=it-admin)

Shared Android devices, kiosks and frontline phones are rarely restarted. Android itself keeps no reboot history, so there is no easy way to see how long a device has been running or whether the restart you asked for actually happened. RebootMonitor shows it on the device, and an app configuration policy sets the reminder for every device from one place.

- Free, no ads, no account, no analytics. All data stays on the device; the app does not even have the internet permission.
- Works on fully managed, dedicated (kiosk, including Managed Home Screen multi-app kiosk) and work profile devices.
- Managed configuration is read on the device: no extra permission, no network, no backend.
- 14 languages. Package name: `app.rebootmonitor.mobile`.

This repository holds documentation and examples only, not the app's source code.

## Managed configuration keys

| Key | Type | Default | What it does | License key |
|---|---|---|---|---|
| `reminder_enabled` | bool | `true` | Turns the reboot reminder on or off. Off means no notification, badge or pop-up; the status still counts 7 days. | Not needed |
| `reminder_days` | choice: `3`, `7`, `14` | `7` | Days without a reboot before the status changes to "Reboot recommended" and the reminder appears. | Not needed |
| `license_key` | string | – | Your organisation's license key. Enables the two hide keys and shows the organisation's name in the information screen. | – |
| `hide_settings` | bool | `false` | Hides the settings (gear) button in the app and on the widget. | Needed |
| `hide_website` | bool | `false` | Hides the "Visit website" button in the information (i) screen. | Needed |

When `reminder_enabled` or `reminder_days` is set, the reminder is managed: users see the value that applies, greyed out, under "Managed by your organisation". A key you leave out gets the app default. The user's own choice returns when the policy is removed. A change in Intune applies at once while the app is open, otherwise the next time it opens.

The schema as declared in the app is in [`schema/app_restrictions.xml`](schema/app_restrictions.xml).

## Set it up in Intune

Menu names can differ a little between Intune versions.

1. Add RebootMonitor as a **Managed Google Play** app and assign it to your device group.
2. Go to **Apps › App configuration policies › Add › Managed devices**.
3. Platform: **Android Enterprise**. Profile type: **Fully Managed, Dedicated and Corporate-Owned Work Profile** (shared devices and kiosks) or **Personal Work Profile**.
4. Targeted app: **RebootMonitor**.
5. Optional: under **Permissions**, add **Post notifications** and set it to **Auto grant**, so the reminder can be shown without asking the user.
6. Choose **Use configuration designer** and add the keys you want, or **Enter JSON data** and paste one of the examples below.
7. Assign the policy to the same device group as the app.

### Reminder only (free)

[`examples/intune-reminder-only.json`](examples/intune-reminder-only.json)

```json
{
  "kind": "androidenterprise#managedConfiguration",
  "productId": "app:app.rebootmonitor.mobile",
  "managedProperty": [
    { "key": "reminder_enabled", "valueBool": true },
    { "key": "reminder_days", "valueString": "7" }
  ]
}
```

### Locked-down kiosk (with a license key)

[`examples/intune-kiosk-locked.json`](examples/intune-kiosk-locked.json)

```json
{
  "kind": "androidenterprise#managedConfiguration",
  "productId": "app:app.rebootmonitor.mobile",
  "managedProperty": [
    { "key": "reminder_enabled", "valueBool": true },
    { "key": "reminder_days", "valueString": "3" },
    { "key": "license_key", "valueString": "RM1.paste-your-license-key-here" },
    { "key": "hide_settings", "valueBool": true },
    { "key": "hide_website", "valueBool": true }
  ]
}
```

## Things to know

- **Multi-app kiosk:** also add RebootMonitor to the allowed apps in your Managed Home Screen policy. Guide: [Android multi-app kiosk with Intune](https://rebootmonitor.com/android-multi-app-kiosk-intune.html).
- **Battery optimization:** with `hide_settings` users can no longer open the battery optimization shortcut from the app. If background reminders must be reliable, exempt the app from battery optimization from the management side (Intune or the device brand's OEMConfig).
- **"Rate this app":** on a managed app the rating row and the one-time review invitation are hidden automatically as soon as the policy has at least one key for RebootMonitor, or when the app runs in a work profile.
- **Other EMMs:** the keys are standard Android managed configurations, so any EMM that supports Managed Google Play app configuration can set them (Workspace ONE, Ivanti, Google's own Android management, and so on). Use the same key names and types.
- **Testing without an EMM:** Google's [Test DPC](https://play.google.com/store/apps/details?id=com.afwsamples.testdpc) app can set app restrictions on a test device.

## More

- Website: [rebootmonitor.com](https://rebootmonitor.com/)
- Intune guides: [shared devices](https://rebootmonitor.com/intune-shared-devices.html) · [app configuration policy](https://rebootmonitor.com/intune-app-configuration.html) · [kiosk monitoring](https://rebootmonitor.com/android-kiosk-monitoring.html)
- License keys for the hide options, questions and feedback: via the [contact form on rebootmonitor.com](https://rebootmonitor.com/#contact), or open an issue here.

Made by Nordic Appworks, Norway.
