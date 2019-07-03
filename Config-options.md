The config file currently consists of these config options:

- `scavengerBinPath`: the binary path of scavenger (**required**)
- `scavengerConfigPath`: the path to a custom scavenger config, will be passed with `-c /path/to/custom/config`
- `listenAddr`: a string representation of the address and port the miner should listen on and scavenger connect to (**required**)
- `logLevel`: Can be one of the following values: `error`, `info`, `debug`. Defaults to `info`.
- `useProfitability`: Set to true to use dynamic weights based on profitabilies of the coins.
- `upstreams`: Array of upstream config objects, see below (**required**)
  - `name`: The name of the upstream, must be unique within the proxy (**required**)
  - `url`: The upstream url, **required** for generic uostreams and socket.io upstreams
  - `updateMiningInfoInterval`: Change the default 1000 msec update interval, value is in ms
  - `accountKey`: Add the supplied account key to miningInfo and nonceSubmission requests
  - `payoutAddress`: Your BHD payout address, required for FoxyPool type upstreams.
  - `type`: Used to distinguish different upstream types. Valid values are `socketio`and `foxypool`. If the upstream is FoxyPool, set it to `foxypool`. If the upstream is socket.io enabled Foxy-Proxy set it to `socketio`.
  - `minerName`: Set a custom miner name
  - `minerAlias`: Set a custom miner alias in FoxyPool
  - `sendTargetDL`: Set a custom targetDL to send to the miners
  - `weight`: defines which upstream should have the higher priority when two blocks appear within the same max scan time. Defaults to 10.
  - `color`: Use the defined hex string as color for this upstream's name. eg `'#e2ad58'`
  - `minerColor`: Send the defined hex string to this upstream as a per miner color.