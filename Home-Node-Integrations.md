# Home Node Integrations

Bitfeed is available as a one-click installation on the following platforms:

| Umbrel  | Citadel |
| :-------------: | :-------------: |
| [![Umbrel Logo](https://bits.monospace.live/img/umbrel-logo.jpg)](https://getumbrel.com)  | [![Citadel Logo](https://bits.monospace.live/img/citadel-logo.jpg)](https://runcitadel.space)  |
| [getumbrel.com](https://getumbrel.com)  | [runcitadel.space](https://runcitadel.space)  |
| (on v0.4.13 or newer) | 

## Troubleshooting

**_Bitfeed for home nodes_ should be considered beta software**. You might experience an occasional bug or error.

Most problems can be resolved by restarting the application:
- either uninstall and reinstall Bitfeed from your node platform's app store,
- or, manually restart the Bitfeed server:
   1. Connect to your node via SSH
   2. Restart the Bitfeed Server docker container
      1. On Umbrel, run `docker restart bitfeed_api_1`
      2. On Citadel, run `docker restart bitfeed-api-1`

If a restart doesn't help, check out our [troubleshooting](https://github.com/bitfeed-project/bitfeed/wiki/home-node-troubleshooting) wiki page for other common issues, drop [@mononautical](https://twitter.com/messages/compose?recipient_id=1386812674156253196) a message on Twitter, or open an [issue on Github](https://github.com/bitfeed-project/bitfeed/issues).