salt grains is data stored about the minion itself. 

Print grain data:
```bash
salt '*' grains.ls
salt '*' grains.items
```

Set data in grains
```bash
salt 'hostname' grains.set key value
salt 'hostname' grains.deval key destructive=True
salt 'hostname' grains.append key value
```

Further reading 
https://docs.saltstack.com/en/latest/topics/grains/