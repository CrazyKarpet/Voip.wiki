```
;; No boite vocale des users  
exten => 1000,1,Dial(SIP/1000,30)  
exten => 1000,2,VoiceMail(1000)

exten => 1001,1,Dial(SIP/1001,10)  
exten => 1001,2,VoiceMail(1001)

;; Appeler boite vocale et entrer son id  
exten => 299,1, Log(NOTICE, Dialing out from ${CALLERID(all)} to VoiceMail (299))  
exten => 299,n, VoiceMailMain(@default)  
exten => 299,n, Hangup
```