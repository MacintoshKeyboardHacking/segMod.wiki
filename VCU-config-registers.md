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
