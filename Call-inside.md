## Call other Asterisk

`/etc/asterisk/sip.conf`
```
;[from-internal]
;exten = 100,1,Answer()
;same = n,Wait(1)
;same = n,Playback(hello-world)
;same = n,Hangup()

[general]
static=yes
writeprotect=no

[default]
exten => _110x,1,Dial(SIP/${EXTEN})
exten => _112x,1,Dial(SIP/${EXTEN}@10.229.37.120)
exten => _111x,1,Dial(SIP/${EXTEN}@10.229.37.111)
exten => _109x,1,Dial(SIP/${EXTEN}@10.229.37.90)
exten => _103X,1,Dial(SIP/${EXTEN}@10.229.37.30)
exten => _104X,1,Dial(SIP/${EXTEN}@10.229.37.40)
exten => _105X,1,Dial(SIP/${EXTEN}@10.229.37.50)
exten => _106X,1,Dial(SIP/${EXTEN}@10.229.33.131)
exten => _108X,1,Dial(SIP/${EXTEN}@10.229.37.80)
exten => _113X,1,Dial(SIP/${EXTEN}@10.229.37.130)
exten => _114X,1,Dial(SIP/${EXTEN}@10.229.37.140)
exten => _101X,1,Dial(SIP/${EXTEN}@10.229.37.10)
exten => _102X,1,Dial(SIP/${EXTEN}@10.229.37.20)
```