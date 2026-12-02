# floorlight Beta for Home Assistant

Beta / release-candidate Home Assistant add-on repository for **floorlight** (`1.1.0-rc.*` and future pre-releases).

For stable releases, use [TexhFexLabs/floorlight-ha](https://github.com/TexhFexLabs/floorlight-ha) instead.

## Install

[![Add this repository to your Home Assistant.](https://my.home-assistant.io/badges/supervisor_add_addon_repository.svg)](https://my.home-assistant.io/redirect/supervisor_add_addon_repository/?repository_url=https%3A%2F%2Fgithub.com%2FTexhFexLabs%2Ffloorlight-ha-beta)

Or by hand: **Settings → Add-ons → Add-on store → ⋮ → Repositories**, add
`https://github.com/TexhFexLabs/floorlight-ha-beta`, then open **floorlight (Beta)** in the store.

> Note: Stop the stable **floorlight** add-on before starting **floorlight (Beta)** if both expose port `7420/tcp` (`direct_port: true`). Your stable add-on's data stays untouched.

See the add-on's [documentation](floorlight/DOCS.md) and [changelog](floorlight/CHANGELOG.md).

## License

MIT or Apache-2.0, at your option.
