Here are some `config.yaml` examples to get you started:

### Burst Pool and FoxyPool

```bash
scavengerBinPath: 'C:\\some\\path\\to\\scavenger.exe'
logLevel: info
listenAddr: '127.0.0.1:5000'
upstreams:
  - name: 'Burstcoin Space Pool'
    url: 'http://pool.burstcoin.space:8124'
    prio: 10
    color: '#4959ff'
  - name: 'FoxyPool'
    type: foxypool
    payoutAddress: 'your BHD payout address'
    prio: 11
    color: '#e25898'
```
---