Here are some `config.yaml` examples to get you started:

### FoxyPool multi mining

```bash
minerBinPath: 'C:\\some\\path\\to\\scavenger.exe'
minerType: scavenger
logLevel: info
listenAddr: '127.0.0.1:5000'
humanizeDeadlines: true
upstreams:
  - name: FoxyPool HDD
    type: foxypool
    url: 'https://hdd.foxypool.cf:8443'
    payoutAddress: 'your HDD payout address'
    accountName: 'your desired name'
    weight: 7
    color: '#ff4aa1'
    coin: HDD
    doNotInterruptAbovePercent: 95
  - name: FoxyPool BURST
    type: foxypool
    url: 'https://burst.foxypool.cf'
    payoutAddress: 'your BURST payout address'
    accountName: 'your desired name'
    weight: 8
    color: '#3c55d1'
    coin: BURST
    doNotInterruptAbovePercent: 95
  - name: FoxyPool BOOM
    type: foxypool
    url: 'https://boom.foxypool.cf'
    payoutAddress: 'your BOOM payout address'
    accountName: 'your desired name'
    weight: 9
    color: '#6576ce'
    coin: BOOM
    doNotInterruptAbovePercent: 95
  - name: FoxyPool LHD
    type: foxypool
    url: 'https://lhd.foxypool.cf'
    payoutAddress: 'your LHD payout address'
    accountName: 'your desired name'
    weight: 10
    color: '#d3d3d3'
    coin: LHD
    doNotInterruptAbovePercent: 95
  - name: FoxyPool DISC
    type: foxypool
    url: 'https://disc.foxypool.cf:8443'
    payoutAddress: 'your DISC payout address'
    accountName: 'your desired name'
    weight: 11
    color: '#16702a'
    coin: DISC
    doNotInterruptAbovePercent: 95
  - name: FoxyPool BHD
    type: foxypool
    url: 'https://bhd.foxypool.cf'
    payoutAddress: 'your BHD payout address'
    accountName: 'your desired name'
    weight: 12
    color: '#e25898'
    coin: BHD
    doNotInterruptAbovePercent: 95
```
---