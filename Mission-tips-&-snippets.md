This page should contain a bunch of useful tips and snippets that should help you make your mission!

# AI
## Waypoints
### Hold until trigger
Place a hold waypoint and a trigger. Adjust the trigger size and Activation to however you want, and set the type to "Skip Waypoint". Right click on the trigger and press "Connect > Set Waypoint Activation" and sync it with your hold waypoint(s). Whenever your trigger is activated, the synched hold waypoint will complete. 
### Delete group and vehicle on waypoint
Put the following in the "On Activation" (Waypoint: Expression) field of the waypoint. Note that it will only delete the vehicle of the leader of the
group. 
```sqf
{deleteVehicle _x} forEach thisList + [vehicle this];
```
### Deliver vehicles 
Have a squad with multiple vehicles (their own transport + the one(s) they have to deliver), and give the vehicles a variable name (remember this for the Move waypoint). Place waypoints in the following order: 
1. **Hold** (optional, if you want them to hold first) 
1. **Move** where you want them to move, you can have some move waypoints inbetween if they need a specific route. Add `this leaveVehicle VARIABLENAME;` (Put your own variable name) to the "On Activation" field. You can have multiple lines for multiple vehicles.
1. **Get in** to order them to get into the remaining vehicles. 
1. **Move** (optional) to where they need to go after. Good to combine with deleting the group + vehicle. 