Here are some `config.yaml` examples to get you started:

### FoxyPool multi mining

```bash
minerBinPath: 'C:\\some\\path\\to\\scavenger.exe'
minerType: scavenger
logLevel: info
listenAddr: '127.0.0.1:5000'
upstreams:
  - name: FoxyPool DISC
    type: foxypool
    url: 'https://0-100-disc.foxypool.cf'
    payoutAddress: 'your DISC payout address'
	accountName: 'your desired name'
    weight: 8
    color: '#16702a'
    coin: DISC
    disabled: false
  - name: 'FoxyPool BURST'
    type: foxypool
    url: 'https://0-100-burst.foxypool.cf'
    payoutAddress: 'your BURST payout address'
    accountName: 'your desired name'
    weight: 9
	color: '#3c55d1'
	coin: BURST
  - name: 'FoxyPool BOOM'
    type: foxypool
    url: 'https://0-100-boom.foxypool.cf'
    payoutAddress: 'your BOOM payout address'
    accountName: 'your desired name'
    weight: 10
    color: '#6576ce'
	coin: BOOM
  - name: 'FoxyPool BHD'
    type: foxypool
    payoutAddress: 'your BHD payout address'
    accountName: 'your desired name'
    weight: 11
    color: '#e25898'
	coin: BHD
```
---