# Install
## Master set up
```bash
 curl -L https://bootstrap.saltstack.com -o install_salt.sh
 sudo sh install_salt.sh -M
```

## Minion set up 
```bash
 curl -L https://bootstrap.saltstack.com -o install_salt.sh
 sudo sh install_salt.sh -A 192.0.2.123
```
On the Master server
```bash
 salt-key --list-all
 salt-key --accept=<key>
```

## Testing
Test that the connection is working
```bash
 salt '*' test.ping
```
