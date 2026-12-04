<h1 align="center">Jellyfin Playback Reporting Plugin</h1>
<h3>fork of the offical playback reporting which adds support for recording offline playback</h3>

<p align="center">
<img alt="Plugin Banner" src="https://raw.githubusercontent.com/jellyfin/jellyfin-ux/master/plugins/SVG/jellyfin-plugin-playbackreporting.svg?sanitize=true"/>
<br/>
<br/>
<a href="https://github.com/jellyfin/jellyfin-plugin-playbackreporting/actions?query=workflow%3A%22Test+Build+Plugin%22">
<img alt="GitHub Workflow Status" src="https://img.shields.io/github/workflow/status/jellyfin/jellyfin-plugin-playbackreporting/Test%20Build%20Plugin.svg">
</a>
<a href="https://github.com/jellyfin/jellyfin-plugin-playbackreporting">
<img alt="GPLv3 License" src="https://img.shields.io/github/license/jellyfin/jellyfin-plugin-playbackreporting.svg"/>
</a>
<a href="https://github.com/jellyfin/jellyfin-plugin-playbackreporting/releases">
<img alt="Current Release" src="https://img.shields.io/github/release/jellyfin/jellyfin-plugin-playbackreporting.svg"/>
</a>
</p>

## About

This plugin enables the collection and visualization of user and media activity on your server.
This information can be viewed as a multitude of different graphs, and can also be queried straight from the Jellyfin database.

## Installation

1. Open Dashboard > Plugins
2. If you have the official version installed, uninstall it.
3. SelectManage Repositories
4. Add the url for the manifest: <https://github.com/tx3stn/jellyfin-plugin-playbackreporting/releases/latest/download/manifest.json>
5. Go back to the plugins page, select Playback Reporting and click install.
6. Restart your server.

## Build

1. To build this plugin you will need [.Net 8.x](https://dotnet.microsoft.com/download/dotnet/8.0).

2. Build plugin with following command

  ```
  dotnet publish --configuration Release --output bin
  ```

1. Place the dll-file in the `plugins/playbackreporting` folder (you might need to create the folders) of your JF install

## Releasing

To release the plugin we recommend [JPRM](https://github.com/oddstr13/jellyfin-plugin-repository-manager) that will build and package the plugin.
For additional context and for how to add the packaged plugin zip to a plugin manifest see the [JPRM documentation](https://github.com/oddstr13/jellyfin-plugin-repository-manager) for more info.

## Contributing

We welcome all contributions and pull requests! If you have a larger feature in mind please open an issue so we can discuss the implementation before you start.
In general refer to our [contributing guidelines](https://github.com/jellyfin/.github/blob/master/CONTRIBUTING.md) for further information.

## Licence

This plugins code and packages are distributed under the GPLv3 License. See [LICENSE](./LICENSE) for more information.
