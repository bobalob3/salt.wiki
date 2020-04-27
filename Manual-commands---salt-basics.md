```bash
salt '*' cmd.run 'ls -l /etc'
```
The above command...
* '*' - target all minions
* cmd.run - [cmd module - run function](https://docs.saltstack.com/en/master/ref/modules/all/salt.modules.cmdmod.html#salt.modules.cmdmod.run)
* 'ls -l /etc' - arguments

Alternative ways to target minions 

Query the [grains](Grains) data on the minion
```bash
salt -G 'os:Ubuntu' test.ping
```
Regex search
```bash
salt -E 'minion[0-9]' test.ping
```
Multiple targeting types together
```bash
salt -C 'G@os:Ubuntu and minion* or S@192.168.50.*' test.ping
```


Further reading: 
Module docs - https://docs.saltstack.com/en/latest/ref/modules/all/index.html