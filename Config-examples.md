Here are some `config.yaml` examples to get you started:

### FoxyPool multi mining

```bash
minerBinPath: 'C:\\some\\path\\to\\scavenger.exe'
minerType: scavenger
logLevel: info
listenAddr: '127.0.0.1:5000'
upstreams:
  - name: 'FoxyPool BOOM'
    type: foxypool
    url: 'https://boom.foxypool.cf/mining'
    payoutAddress: 'your BOOM payout address'
    minerAlias: 'your desired name'
    weight: 9
    color: '#6576ce'
  - name: 'FoxyPool BURST'
    type: foxypool
    url: 'https://burst.foxypool.cf/mining'
    payoutAddress: 'your BURST payout address'
    minerAlias: 'your desired name'
    weight: 10
    color: '#3c55d1'
  - name: 'FoxyPool BHD'
    type: foxypool
    payoutAddress: 'your BHD payout address'
    minerAlias: 'your desired name'
    weight: 11
    color: '#e25898'
```
---