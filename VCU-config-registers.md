## GT3  
I went through the app and toggled every setting off and back on.  Here's what I logged:  ``  

16:4 51=2-0-		status=booting  
16:23 25=2-0-		dashboard: booting  
  
16:23 25=1-0-		dashboard: booted  
16:23 3d=0-0-1f-d-6-12-	current time  
16:4 51=1-0-		status=booted  
  
16:23 25=0-0-		dashboard: shutdown  
16:4 51=0-0-		status=shutdown  
  
16:23 60=1-0-		left turn  
16:23 60=0-0-		off  
16:23 60=2-0-		right turn  
  
16:23 d5=4-0-		
16:23 d5=1-0-		throttle when autopark!  
  
16:23 d5=0-0-		engage!  
16:23 d5=8-0-  
16:23 d5=c-0-		cruise?  
  
23:16 d2=d-0-		ambient light level sensor  
  
from app:  

3e:16 1d=19-9- abnormality alert off			0... .... .... ....  
3e:16 1d=19-89- abnormality alert on			1... .... .... ....  
3e:16 1d=19-81- direction indiciator sound off	.... 0... .... ....  
3e:16 1d=19-89- direction indicator sound on		.... 1... .... ....  
3e:16 1d=9d-88-? set digital code lock 0001		.... .... 1... .... ?  
3e:16 1d=1d-88-? set combination lock			.... .... 0... .... ?  
3e:16 1d=39-89- park on slope on				.... .... ..1. ....  
3e:16 1d=19-89- park on slope off				.... .... ..0. ....  
3e:16 1d=9-89- metric or walk dis				.... .... ...0 ....  
3e:16 1d=19-89- miles or walk en				.... .... ...1 ....  
3e:16 1d=1d-89- locking function on			.... .... .... .1..  
3e:16 1d=19-89- locking function off			.... .... .... .0..  
3e:16 1d=19-89- TCS on						.... .... .... ...1  
3e:16 1d=18-89- TCS off						.... .... .... ...0  
  
3e:16 1e=21-a- race mode enabled				.... ..1. .... ....  
3e:16 1e=21-9- sport mode enable				.... ...1 .... ....  
3e:16 1e=21-b- S-ABS on						.... .... ..1. ....  
3e:16 1e=1-b- S-ABS off						.... .... ..0. ....  
3e:16 1e=21-b- app function tone on			.... .... .... ...1  
3e:16 1e=20-b- app function tone off			.... .... .... ...0  
  
3e:16 1f=1-2- disable abn-alert after fold=on	.... ..1. .... ....  
3e:16 1f=1-0- disable abn-alert after fold=off	.... ..0. .... ....  
3e:16 1f=1-1- poweroff after folding: on		.... ...1 .... ....  
3e:16 1f=1-0- poweroff after folding: off		.... ...0 .... ....  
3e:16 1f=31-0- continue charging after time=on	.... .... ..1. ....  
3e:16 1f=11-0-continue charging after time =of	.... .... ..0. ....  
3e:16 1f=11-0- scheduled charging on			.... .... ...1 ....  
3e:16 1f=1-0- scheduled charging off:			.... .... ...0 ....  
3e:16 1f=3-0- breathing taillight on			.... .... .... ..1.  
3e:16 1f=1-0- breathing taillight off			.... .... .... ..0.  
3e:16 1f=1-0- auto headlight on				.... .... .... ...1  
3e:16 1f=0-0- auto headlight off				.... .... .... ...0  
  
3e:16 49=1-0-		auto-poweroff after 1 minute  
3e:16 49=1e-0-	after 30  
  
3e:16 42=5-0-		start speed 3mph	(set in km/hr)  
3e:16 42=0-0-		start speed 0mph  
  
3e:16 70=0-0-		energy recovery disable  
3e:16 70=1-0-		energy recovery weak  
3e:16 70=2-0-		energy recovery standard  
  
(periodic time) 16:23 3d=0-0-1f-12-5-3b-  
  
3e:7 82=50-0-!	charging limit 80%  
3e:7 82=64-0-!	charging limit 100%  
  
3e:16 5d=0-0-		brighter when braking  
3e:16 5d=1-0-		flash when braking  
  
(periodic time) 16:23 3d=0-0-1f-12-a-3b-  
  
3e:16 74=2-0-		alarm sensitivty high  
3e:16 74=1-0-		alarm sensitivty standard  
3e:16 74=0-0-		alarm sensitivity low  
  
  
3e:16 47=5-0-!	set eco=3mph  
3e:16 47=19-0-!	set eco=16mph  
  
3e:16 48=50-5-!	set sport mode=3mph  
3e:16 48=50-32-!	set sport mode=31mph  
(?)16:4 55:58-0-  
3e:16 48=5-32-!	set race=3mph  
3e:16 48=50-32-!	set race =50  
  
16:23 25=13-0-  (scheduled charging off?)
  
3e:16 61=1-0-!	set digital code lock 0001  
3e:16 1d=9d-88-	set digital code lock 0001  
(periodic time set)	16:23 3d=0-0-1f-12-f-3b-  
  
set pattern code lock LRRL:  
3e:16 71=86-68-0-0-	set pattern code lock LRRL  
16:23 25=11-4-		display pattern unlock thing  


*******************************************

## Subscribed Parameters  

here's how the stock BLE subscribes to realtime parameters. The only part I've really decoded is that the last field indicates the "width" of the response, 16 bit, 8 bit, down to nibbles and flags.  
  
foo=bytearray(b'\x5a\xa5\x??\x23\x16\x02\xfd\x01**\x0a'  
  
        +b'\x89\x52\x76\x7e\x10'  
        +b'\x89\x7a\xaa\xdd\x10'    # drive mode (92=sport, 33=race)  
        +b'\xc5\x0a\x44\xac\x10'  
        +b'\xb3\xd1\xdd\xa3\x10'  
        +b'\xb2\xd1\xdd\xa3\x10'  
        +b'\xad\xd1\xdd\xa3\x10'  
        +b'\xac\xd1\xdd\xa3\x10'  
        +b'\xaf\xd1\xdd\xa3\x10'  
        +b'\x44\x6c\xe5\x6f\x10'    # MPH  
        +b'\xae\x48\x4a\xad\x10'  
        +b'\x9e\xf9\x96\x90\x10'  
        +b'\xe4\x65\x9b\x9c\x10'  
        +b'\x92\x00\x9a\x22\x10'  
  
        +b'\x64\xd0\xf6\xa4\x08'    # battery percent  
        +b'\x12\x45\x6a\x61\x08'  
        +b'\x70\xe0\xe2\xb3\x08'  
        +b'\x8a\x38\x99\xe7\x08'  
  
        +b'\xda\xb2\x89\x86\x04'    # mode?  
        +b'\xa1\x24\x01\x7e\x04'  
        +b'\x4b\xcb\xf9\xf8\x04'  
        +b'\x75\x1d\xbc\xa2\x04'  
  
        +b'\x9f\x6f\x41\x42\x01'  
        +b'\x98\x8d\xb2\x17\x01'  
        +b'\x29\x0a\xbc\xcf\x01'  
        +b'\xcc\xba\xe7\x88\x01'  
        +b'\xe5\xe9\x99\x0c\x01'  
        +b'\x61\xe9\x41\x18\x01'  
        +b'\x8a\xa8\xb5\x16\x01'  
        +b'\xb3\xd7\xef\x70\x01'  
        +b'\x03\x26\x1a\x75\x01'  
        +b'\x39\xb0\xbf\x06\x01'  
        +b'\x3b\x26\xe8\x20\x01'  
        +b'\x55\x25\x1a\x7f\x01'  
        +b'\x2b\x71\x39\xf7\x01'  
        +b'\x6b\x64\x4e\xac\x01'  
        +b'\x19\xbd\x86\x00\x01'  
        +b'\x1a\x93\x7d\x0c\x01'  
        +b'\x??\x??')  
  
This yields a response like  
162303fe:"0100009701000000000000000000000000000011000000000000005b5b5b000300da000afc"  
  
more investigation is needed.  