# LazyWait Add-ons for Home Assistant

A public Home Assistant **add-on repository** for the **LazyWait Print Server**.
Add this repository to your Home Assistant, install the add-on, and you get
local printing for a LazyWait branch **plus** the LazyWait integration —
installed automatically, no terminal, no file copying.

> The add-on runs a **prebuilt image** pulled from a public registry. LazyWait's
> source code stays private; only the built image is published.

## Install and pair

1. Open this link on a device signed in to your Home Assistant:

   **[Add the LazyWait repository to Home Assistant](https://my.home-assistant.io/redirect/supervisor_add_addon_repository/?repository_url=https%3A%2F%2Fgithub.com%2FCloudAppsLLC%2Flazywait-ha-addon)**

   Home Assistant opens with the repository address filled in. Click **Add**.

   *Manual way:* **Settings → Apps → App store → ⋮ (top right) → Repositories**,
   paste `https://github.com/CloudAppsLLC/lazywait-ha-addon` and click **Add**.

2. In the **App store**, open **LazyWait Print Server** and click **Install**.
   Turn on **Start on boot** and **Watchdog**, then click **Start**.
3. **Restart Home Assistant** (Settings → System → power icon → Restart Home
   Assistant). The add-on copied the LazyWait integration into Home Assistant,
   and Home Assistant only loads it on a restart.
4. In the **LazyWait dashboard**, open **Integrations → Home Assistant**, choose
   the branch and click **Connect**. A pairing code appears; it is valid for
   10 minutes.
5. In Home Assistant, open **Settings → Devices & services**, click **Add
   integration** (bottom right), search for **LazyWait** and type the code in the
   **Pairing code** field. Leave the cloud URL as it is and click **Submit**. The
   dashboard then shows **Connected**.

You never enter LazyWait or Supabase keys in the add-on: the box receives what
it needs when you pair it. Leave `LAN_IP` blank unless support asks for it.

### Can't find where to enter the code?

- **LazyWait is not in the Add integration list.** Home Assistant has not been
  restarted since the add-on first started. The add-on's **Log** tab should show
  `LazyWait integration v… installed.` Restart Home Assistant.
- **The dashboard shows Connected and no code.** That branch is already paired
  with a Home Assistant. Click **Rotate code** to get a code for a new or
  replacement box. The box paired now stops until it is paired again.
- **LazyWait is already set up in that Home Assistant.** After **Rotate code** or
  **Disconnect** it asks for the new code by itself: under Settings → Devices &
  services, open the LazyWait entry that asks for attention and enter it there.

## Architectures

`aarch64` (Raspberry Pi 4/5, most HA OS boxes), `armv7`, `amd64`.

## Support

Issues: https://github.com/CloudAppsLLC/lazywait-ha-addon/issues
