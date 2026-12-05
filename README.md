<picture>
  <img alt="Open-Meteo Anywhere logo" src="custom_components/open_meteo_anywhere/brand/icon.png">
</picture>

# Open-Meteo Anywhere Home Assistant integration for zones and device trackers

[![Release](https://img.shields.io/github/v/release/natekspencer/ha-open-meteo-anywhere?style=for-the-badge)](https://github.com/natekspencer/ha-open-meteo-anywhere/releases)
[![Marketplace Badge](https://img.shields.io/badge/Marketplace-custom-41BDF5.svg?style=for-the-badge)](https://my.home-assistant.io/redirect/marketplace_repository/?owner=natekspencer&repository=ha-open-meteo-anywhere&category=integration)
[![Buy Me A Coffee/Beer](https://img.shields.io/badge/Buy_Me_A_☕/🍺-F16061?style=for-the-badge&logo=ko-fi&logoColor=white&labelColor=grey)](https://ko-fi.com/natekspencer)
[![Sponsor on GitHub](https://img.shields.io/badge/Sponsor_💜-6f42c1?style=for-the-badge&logo=github&logoColor=white&labelColor=grey)](https://github.com/sponsors/natekspencer)

![Downloads](https://img.shields.io/github/downloads/natekspencer/ha-open-meteo-anywhere/total?style=flat-square)
![Latest Downloads](https://img.shields.io/github/downloads/natekspencer/ha-open-meteo-anywhere/latest/total?style=flat-square)

Based on the core [Open-Meteo integration](https://www.home-assistant.io/integrations/open_meteo/), with weather forecasts for both zones and device trackers with geolocation data in Home Assistant, installed through the Home Assistant Marketplace. It can run alongside the core integration.

<!-- ha-marketplace:exclude-start -->

## ⬇️ Installation

### Marketplace (Recommended)

[![Open your Home Assistant instance and open a repository in the Marketplace.](https://my.home-assistant.io/badges/marketplace_repository.svg)](https://my.home-assistant.io/redirect/marketplace_repository/?owner=natekspencer&repository=ha-open-meteo-anywhere&category=integration)

1. Use the **My Home Assistant** badge above and confirm adding `natekspencer/ha-open-meteo-anywhere` as a custom repository
2. Search for `Open-Meteo Anywhere` in **Settings** > **Marketplace** and select it
3. Select **Install**
4. Restart Home Assistant if prompted

> ℹ️ On Home Assistant versions before 2026.11, add this repository as a custom repository in [HACS](https://hacs.xyz/) and download it from there. The badge above only works on 2026.11 or later.

### Manual

If you prefer manual installation:

1. Download or clone this repository
2. Copy the `custom_components/open_meteo_anywhere` folder to your Home Assistant `custom_components` directory
3. Restart Home Assistant

> ⚠️ Manual installation will not provide automatic update notifications. Marketplace installation is recommended unless you have a specific need.

<!-- ha-marketplace:exclude-end -->

## ⬆️ Upgrading from the `open_meteo` domain

This integration used to replace the core Open-Meteo integration using the `open_meteo` domain. It now uses `open_meteo_anywhere`, and existing locations don't move over automatically.

1. Make sure Home Assistant is version 2026.11.0 or later, as older versions can't install the new release
2. Before deleting anything, note down:
   - The entity IDs you use in automations, scripts and dashboards
   - Any custom update interval set in the integration's options
   - Any automations using Open-Meteo device triggers or conditions, as these refer to the old device and will need recreating
   - Any customizations of the old devices and entities, such as areas, labels, names and icons, as these don't carry over
3. Delete your Open-Meteo entries in [Settings > Devices & services](https://my.home-assistant.io/redirect/integrations/)
4. Install Open-Meteo Anywhere:
   - **Marketplace:** remove the integration and its custom repository, then add the repository again and install **Open-Meteo Anywhere** using the [Marketplace installation steps](#marketplace-recommended)
   - **Manual:** copy the new folder using the [manual installation steps](#manual)
5. If the old `custom_components/open_meteo` folder is still there, delete it, as it would keep overriding the core integration
6. Restart Home Assistant
7. Add your locations again using **Open-Meteo Anywhere**, and set any custom update intervals again
8. If you used the temperature sensor, enable it, as it's disabled by default and renaming it won't enable it
9. Rename the new entities to your old entity IDs, reapply your customizations, then recreate any device triggers and conditions

## ➕ Setup

Once installed, you can set up the integration by clicking on the following badge:

[![Open your Home Assistant instance and start setting up a new integration.](https://my.home-assistant.io/badges/config_flow_start.svg)](https://my.home-assistant.io/redirect/config_flow_start/?domain=open_meteo_anywhere)

Alternatively:

1. Go to [Settings > Devices & services](https://my.home-assistant.io/redirect/integrations/)
2. In the bottom-right corner, select **Add integration**
3. Type `Open-Meteo Anywhere` and select the **Open-Meteo Anywhere** integration
4. Follow the instructions to add the integration to your Home Assistant

## ❤️ Support Me

I maintain this Home Assistant integration in my spare time. If you find it useful, consider supporting development:

- 💜 [Sponsor me on GitHub](https://github.com/sponsors/natekspencer)
- ☕ [Buy me a coffee / beer](https://ko-fi.com/natekspencer)
- 💸 [PayPal (direct support)](https://www.paypal.com/paypalme/natekspencer)
- ⭐ [Star this project](https://github.com/natekspencer/ha-open-meteo-anywhere)
- 📦 If you’d like to support in other ways, such as donating hardware for testing, feel free to [reach out to me](https://github.com/natekspencer)

## 📈 Star History

[![Star History Chart](https://api.star-history.com/svg?repos=natekspencer/ha-open-meteo-anywhere)](https://www.star-history.com/#natekspencer/ha-open-meteo-anywhere)
