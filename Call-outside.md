# Call outside of the cpnv network
2 files need to be change (sip.conf et extensions.conf)

`/etc/asterisk/sip.conf` 
```less
[general]
register => sip12:SecretDeSip12@10.229.38.253
[1122]
qualify=yes
username=1122
secret=1122
host=dynamic
type=friend
context=default
[1123]
qualify=yes
username=1123
secret=1123
host=dynamic
type=friend
context=default
[1124]
qualify=yes
username=1124
secret=1124
host=dynamic
type=friend
context=default
mailbox=777@Responder
callerid=+41245520372
[1125]
qualify=yes
username=1125
secret=1125
host=dynamic
type=friend
context=default
 
[sip12]
username=sip12
type=peer
secret=SecretDeSip12
qualify=yes
nat=force_rport
host=10.229.38.253
dtmfmode=rfc2833
canreinvite=no
insecure=port,invite
context=inc
```

`/etc/asterisk/extensions.conf`
```less
[general]
static=yes
writeprotect=no
[default]
 
exten => _112X,1,Dial(SIP/${EXTEN},15)
exten => _3X,1,Dial(SIP/10${EXTEN}@10.229.37.30,15)
exten => _111X,1,Dial(SIP/${EXTEN}@10.229.37.111,15)
exten => _107X,1,Dial(SIP/${EXTEN}@10.229.33.113,15)
exten => _104X,1,Dial(SIP/${EXTEN}@10.229.37.40,15)
exten => _105X,1,Dial(SIP/${EXTEN}@10.229.37.50,15)
exten => _106X,1,Dial(SIP/${EXTEN}@10.229.37.60,15)
exten => _108X,1,Dial(SIP/${EXTEN}@10.229.37.80,15)
exten => _109X,1,Dial(SIP/${EXTEN}@10.229.37.90,15)
exten => _110X,1,Dial(SIP/${EXTEN}@10.229.37.100,15)
;exten => _112X,2,VoiceMail(777@Responder)
 
exten => _00XXXXXXXXX,1,Log(NOTICE, Dialing out from ${CALLERID(all)} to ${EXTEN:1} through sip12)
exten => _00XXXXXXXXX,n,Dial(SIP/${EXTEN:1}@sip12)
 
[inc]
exten => s,1,Log(NOTICE, Incoming call from ${CALLERID(all)})
exten => s,n,Dial(SIP/1124)
exten => s,n,Hangup()
```
;"exten => _00XXXXXXXXX,n,Dial(SIP/${EXTEN:1}@sip12)" ->  le ":1" signifie que on retire le premier chiffre
> The context need to be the same