Ripped from Discord post, will pretty it up later

Right, I promised a simple guide to Simplex Setup so strap the fuck in, i'm about to spam:
ARTILLERY
1) Place some artillery units. Can be single units, can be a group of units as a battery. Vehicles must be crewed.
2) Place a Simplex Artillery module
3) Sync the group leader's vehicle to the artillery module.
4) Configure the settings. Most of them are either self-explanatory or have tooltips. Don't worry about classname or the ammunition array, these are handled by the module. 
5) Set the access control parameters at the bottom. This will be covered further down.

CAS
1) Place an air unit. Fixed-wing, Rotary Wing, UAV, whatever. Make sure it is crewed. Configure the pylons with the weapons you want available.
2) Place either a CAS Loiter or CAS Strafe module.
3) Sync the vehicle to the module.
4) Delete the vehicle. The module saves all the information when it syncs. If the airframe is a helicopter you can choose to not delete the vehicle, in this case Simplex will used that specific unit. Theoretically this works for fixed wing units too, but then you have to deal with the AI trying to land and taxi it which almost never ends well.
5) Tinker with the settings. As above, these are pretty self explanatory or have tooltips. Note that the min and max altitude settings are different- min altitude is AGL (technically ATL, which is just AGL but water counts as ground), and max is ASL so if you want the bird to hug the ground you can totally set this to like 8m or something. I recommend you test the flight paths thoroughly. 
6) Note the "Virtual Runway" and "Spawn Distance" options. These dictate where the aircraft will spawn (assuming you deleted the model). So if you're setting up CAS and the friendly territory is to the east I recommend you set this up somewhere off the map edge to the east and ~1000m up.
7) Note the "Target Types" options. If set to "Enemy Vehicles" or "Enemy Infantry" the bird will auto-engage those targets. I recommend turning this off for Strafe supports.
8) Note the "Minimum Friendly Range" option. This defines what is considered Danger Close. Set this to 0 if you want the players to be able to Broken Arrow themselves. Set this higher (around 150-250) if the aircraft is carrying 500lb+ bombs. (I will append a list of NATO/RUS weapon designations to this post to save y'all a ton of googling)

ACCESS CONTROL
Side: Unit side, obvs. Dictates which side the players have to be on to access this support. For the love of christ do not set this to Civilian. Zeus automatically gets access to all sides.
Remote Access: Gives the player access to the turret of the airframe. Want a CoD style Apache killstreak, or access to a Reaper's camera? Use this. (The player will need to have a drone control terminal)
Access Items: To be able to access supports the player must have this item in their inventory. This is a classname, you can get the classname by opening the arsenal, highlighting the object in question, and hitting CTRL+C. 
Access Items Logic: For use when there are multiple access items. OR means that the players only need to have one of the items. AND means that they need to have all of them. 
Access Condition: Code stuff. Beyond the scope of this guide. I might gin up a couple of scripts for this later.
Request Approval Condition: Beyond the scope of this guide. 

NATO Munitions:
Oh boy, The US Military's naming conventions are weird.
Dumb bombs (i.e. have no guidance, they're just metal boxes of explosive) start with Mk. Mk82 is 500lbs, Mk83 is 1000lbs, Mk84 is 2000lbs. Bigger number = bigger boom.
Guided bombs start with GBU (think "Guided Bomb Unit). Basically they're the dumb bombs from above with some extra fins and a laser guidance package in the nose. GBU-12 is the 500lb, GBU-16 is the 1000lb,  GBU-24 is the family-sized 2000lb version. Once again, bigger number = bigger boom.
GBU-39 is the Small Diameter Bomb, 250lbs, it comes in racks of 4 and is awesome. 
JDAMs (Joint Direct Attack Munitions) are GPS guided. They also get GBU designations. GBU-31 is 2000lbs, GBU-32 is 1000lbs, GBU-38 is 500lbs. Now bigger number = smaller boom.
There are also LJDAMs (which are JDAMs that can also be laser guided), not to be confused with JDAMLR (which is long range JDAMs) and JDAMER (which is JDAMs with more longer range). 
CBUs (Cluster Bomb Unit) come in many flavours. We care about two of them. CBU-97 (also CBU-105, which is the guided version) is one of the most terrifying things to exist- this is the floating exploding hockey pucks that kill tanks. CBU-108 is the "steel rain" cluster bomb- no explosives, just raw kinetic energy.

Russian Munitions:
These are, at least, sensibly named. The letters are they type, the numbers are the weight, in kilograms, of the payload.
FAB is a dumb bomb. I remember this because, like the stereotypical blonde, it is both fab and dumb.
KAB is a guided bomb. I remember this because it's like a taxi cab- it knows where it's going.
RBK is a cluster bomb. I remember this because it's different to the others.
If it's got a Z in it it's incendiary, if it's got an O in it it's frag. 
Rockets start with S, bigger number = bigger boom. The launcher designations are all over the place, but most have a number in them- this is the number of rockets in the launcher.

Tips: 
Set up a bunch of OPFOR Simplexes for Zeus usage- it's a lot easier to manage CAS and artillery this way. Either set up an access item that only the Zeus has (ACE_banana usually works) or use the "Restrict Access" module- sync it to the Simplex modules you want to restrict, then to the Zeus.
I recommend turning relocate for artillery off.
Helicopters with fixed guns set to CAS Loiter (Mi-24P being the main example I can think of) have issues using their gun to attack targets. Use the -24V or some other variant with a swiveling turret.
Transport setup is the same as CAS, just using the Transport module. I like to turn off the LAND option so the players are forced to use LAND SIGNAL to smoke the LZ.
Be careful with altitude restrictions and fixed-wing CAS, especially for jets. Arma AI flies like someone a week into a DCS addiction- the intricacies of pop-up attacks and low level navigation are a bit beyond it, so just let them fly high and straight and CCRP it.
It's worth having a play around with the user interface in an editor mission, Simplex is a very powerful system once it's all set up and working. Spend an hour landscaping Altis Netanyahu-style and you'll get why I always pick up AFO/JTAC slots.
