## Asterisk usage

affiche les erreurs et log en live

(il faut run ça sur un terminal à part)

```bash
sudo asterisk -rvvvvv
```

reload le core

```bash
core reload
```

reload le sip → sip.conf

```bash
sip reload
```

reload les extension → extensions.conf

```bash
dialplan reload
```

afficher les peer {extension}

```bash
sip show peers
```

check asterisk status

```jsx
systemctl status asterisk
```

To start or stop:

```
sudo systemctl start asterisk
sudo systemctl stop --now asterisk
```

To check the version of asterisk run:

```
asterisk -V
```

**for help**

```
asterisk -h
```
