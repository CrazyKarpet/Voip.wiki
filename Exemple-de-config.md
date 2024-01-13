## Bassi

`extension.conf`
```
[general]
static=yes
writeprotect=no
[default]
;exten => _103x,1,Dial(SIP/${EXTEN})
;exten => _112x,1,Playback(/usr/share/asterisk/sounds/custom/internationnal),Dial(SIP/${EXTEN}@10.229.37.120)
 
;exten => _104x,1,Dial(SIP/${EXTEN}@10.229.37.40)
;exten => _110x,1,Dial(SIP/${EXTEN}@10.229.37.100)
;exten => _106x,1,Dial(SIP/${EXTEN}@10.229.37.60)
;exten => _1xxx,1,Answer()
 
;exten => _103x,1,Dial(SIP/${EXTEN})
;same => n,Wait(1)
;same => n,Playback(/usr/share/asterisk/sounds/custom/internationnal)
;same => n,Hangup()
 
;; No boite vocale des users
 
exten => _103X,1,Dial(SIP/${EXTEN},20)
exten => _103X,2,VoiceMail(${EXTEN})
 
 
exten => _00XXXXXXXXX,1,Log(NOTICE, Dialing out from ${CALLERID(all)} to ${EXTEN:1} through sip3)
exten => _00XXXXXXXXX,n,Dial(SIP/${EXTEN:1}@sip3)
 
 
;#exten => 1032,1,Playback(/usr/share/asterisk/sounds/custom/internationnal,Dial(SIP/1032,5)
;exten => 1031,1,Dial(SIP/${EXTEN})
;exten => 1031,2,VoiceMail(1031)
 
;exten => 1030,1,Dial(SIP/1031&SIP/1032&SIP/1033,30)
;exten => 1033,1,Dial(SIP/1033,5)
;exten => 1033,2,VoiceMail(1033)
 
;; Appeler boite vocale et entrer son id
;exten => 299,1, Log(NOTICE, Dialing out from ${CALLERID(all)} to VoiceMail (299))
;exten => 299,n, VoiceMailMain(@default)
;exten => 299,n, Hangup
 
;; Detect auto du ID pour acceder a la boite vocale
;exten => 298,1, Log(NOTICE, Dialing out from ${CALLERID(all)} to VoiceMail (298))
;exten => 298,n, VoiceMailMain(${CALLERID(num)}@default)
;exten => 298,n, Hangup
 
 
[inc]
exten => s,1,Log(NOTICE, Incoming call from ${CALLERID(all)})
exten => s,n,Dial(SIP/1033)
exten => s,n,Hangup()
```

`sip.conf`

```
[1030]
context=default
type=friend
callerid="1030" <1030>
username=1030
host=dynamic
secret=Pa$$w0rd
qualify=yes
 
[1031]
context=default
type=friend
callerid="1031" <1032>
username=1031
host=dynamic
secret=Pa$$w0rd
qualify=yes
 
[1032]
context=default
type=friend
callerid="1032" <1032>
username=1032
host=dynamic
secret=Pa$$w0rd
qualify=yes
 
[1033]
context=default
type=friend
callerid="0245520363" <0245520363>
username=1033
host=dynamic
secret=Pa$$w0rd
qualify=yes
 
 
[1034]
context=default
type=friend
callerid="1034" <1034>
username=1034
host=dynamic
secret=Pa$$w0rd
qualify=yes
 
 
[sip3]
 
username=sip3
type=peer
callerid="0245520363" <0245520363>
secret=SecretDeSip3
qualify=yes
nat=force_rport
host=10.229.38.253
dtmfmode=rfc2833
canreinvite=no
insecure=port,invite
context=inc
 
[general]
 
register => sip3:SecretDeSip3@10.229.38.253
```

`voicemail.conf`

```
[general]
format=wav49|gsm|wav ; Formats for writing Voicemail
serveremail=luca.bassi@cpnv.ch ; Who the e-mail notification should appear to come from
attach=yes ; Should the email contain the voicemail as an attachment
skipms=3000 ; How many milliseconds to skip forward/back when rew/ff in message playback
maxsilence=10 ; How many seconds of silence before we end the recording
silencethreshold=128 ; Silence threshold
maxlogins=3 ; Max number of failed login attempts
pagerdateformat=%A, %B %d, %Y at %r ; Default for pager use
sendvoicemail=yes ; Allow the user to compose and send a voicemail
maxsecs=120
 
; Corps du mail
 
emaildateformat=%A, %d %B %Y a %H:%M:%S
emailsubject=[asterisk] Nouveau message dans la boite ${VM_MAILBOX}
emailbody=Bonjour ${VM_NAME},nntLe numero ${VM_CALLERID} a tente de vous joindre sans succes le ${VM_DATE}.nCette personne vous a laisse un message de ${VM_DUR} secondes. Vous pouvez le consulter en appelant votre boite vocale.nntBonne >pagersubject=Nouveau message vocal
pagerbody=Nouveau message de ${VM_DUR} secondes dans la boite ${VM_MAILBOX} laisse le ${VM_DATE} par ${VM_CALLERID}.
 
[zonemessages]
 
eastern=America/New_York|’vm-received’ Q ‘digits/at’ IMp
central=America/Chicago|’vm-received’ Q ‘digits/at’ IMp
central24=America/Chicago|’vm-received’ q ‘digits/at’ H N ‘hours’
military=Zulu|’vm-received’ q ‘digits/at’ H N ‘hours’ ‘phonetic/z_p’
european=Europe/Copenhagen|’vm-received’ a d b ‘digits/at’ HM
 
[default]
1030 = 123, 1031, [luca.bassi@cpnv.ch](mailto:luca.bassi@cpnv.ch)
1031 = 123, 1032, [luca.bassi@cpnv.ch](mailto:luca.bassi@cpnv.ch)
1032 = 123, 1033, [luca.bassi@cpnv.ch](mailto:luca.bassi@cpnv.ch)
1033 = 123, 1032, [luca.bassi@cpnv.ch](mailto:luca.bassi@cpnv.ch)
1034 = 123, 1033, [luca.bassi@cpnv.ch](mailto:luca.bassi@cpnv.ch)
```

`/etc/postfix/main.cf`

```
# See /usr/share/postfix/main.cf.dist for a commented, more complete version
 
 
# Debian specific:  Specifying a file name will cause the first
# line of that file to be used as the name.  The Debian default
# is /etc/mailname.
#myorigin = /etc/mailname
 
smtpd_banner = $myhostname ESMTP $mail_name (Debian/GNU)
biff = no
 
# appending .domain is the MUA's job.
append_dot_mydomain = no
 
# Uncomment the next line to generate "delayed mail" warnings
#delay_warning_time = 4h
 
readme_directory = no
 
# See http://www.postfix.org/COMPATIBILITY_README.html -- default to 2 on
# fresh installs.
compatibility_level = 2
 
 
# TLS parameters
smtpd_tls_cert_file=/etc/ssl/certs/ssl-cert-snakeoil.pem
smtpd_tls_key_file=/etc/ssl/private/ssl-cert-snakeoil.key
smtpd_tls_security_level=may
 
smtp_tls_CApath=/etc/ssl/certs
smtp_tls_security_level=may
smtp_tls_session_cache_database = btree:${data_directory}/smtp_scache
 
 
smtpd_relay_restrictions = permit_mynetworks permit_sasl_authenticated defer_unauth_destination
myhostname = cpnv-voip-01.cpnv.ch
alias_maps = hash:/etc/aliases
alias_database = hash:/etc/aliases
myorigin = /etc/mailname
mydestination = cpnv.ch
#mydestination = cpnv.ch, cpnv-voip-01.cpnv.ch, cpnv-voip-01, localhost.localdomain, localhost
relayhost = [10.229.43.205]:25
mynetworks = 127.0.0.0/8 [::ffff:127.0.0.0]/104 [::1]/128
mailbox_size_limit = 0
recipient_delimiter = +
inet_interfaces = all
inet_protocols = all
```