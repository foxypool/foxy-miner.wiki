## Getting started

To install and use the miner you will need to follow these steps:

1. [Install nodejs](https://github.com/felixbrucker/foxy-miner/wiki/Installing-nodejs)
2. Install the miner:
```
npm i -g foxy-miner
```
3. Start the miner for the first time:
```
foxy-miner
```

4. A config file will be generated for you at
```
/home/<user>/.config/foxy-miner/config.yaml
```
when using Linux or
```
C:\Users\<user>\.config\foxy-miner\config.yaml
```
when using Windows.

5. Edit the config file to your preferences, some example configs are located [here](https://github.com/felixbrucker/foxy-miner/wiki/Config-examples). This can be done using any Texteditor like Notepad when using Windows or `nano` when using Linux:
```
nano /home/<user>/.config/foxy-miner/config.yaml
```

6. Make sure your scavenger binary path is correctly set inside the config and that your scavenger config points to the defined listenAddr of foxy-miner.

7. When done just start the miner again and it will pick up your config:
```
foxy-miner
```

8. Lastly, be sure to join the [Foxy Discord](https://discord.gg/gNHhn9y)

## Updating the miner

Just run `npm update -g foxy-miner` and then restart the proxy.

## Starting the miner on boot

#### Windows
<details><summary>click</summary><p>

**!! The following steps will start the proxy on login, not boot !!**

1. Create a .bat file which contains the following lines:
```
cls
:start
call foxy-miner
goto start
```

2. Create a shortcut to that bat file and move it into `C:\Users\Felix\AppData\Roaming\Microsoft\Windows\Start Menu\Programs\Startup`

</p></details>

#### Linux
<details><summary>click</summary><p>

1. Install pm2:
```
npm i -g pm2
```

2. Start the proxy through pm2:
```
pm2 start foxy-miner
```

3. Save the current running configuration and create a startup cmd:
```
pm2 save
pm2 startup
```

4. Depending on if you are `root` the `pm2 startup` command either runs directly or outputs a sudo command you will need to execute.

</p></details>