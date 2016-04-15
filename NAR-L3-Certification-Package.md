# Overview

My NAR Level 3 project is based off the <a href="https://www.wildmanrocketry.com">Wildman Rocketry</a> <a href="https://www.wildmanrocketry.com/ProductDetail.aspx?product=3157">Gizmo XL Dual-Deployment </a> kit. This is an 8" diameter model that is flown on a 98mm motor. Standing at only a 76.5" tall, it is a fat and stubby rocket, but still fits within NAR's 4:1 fineness requirement. It's a fairly straightforward build, with the exception of the payload bay/coupler that has the motor mount running through it. I'm planning on testing with a Cesaroni L3150 VMax motor (expected altitude ~5929ft) and performing the certification launch on a Cesaroni M2505 Classic to keep the altitude below my club's 10K ft waiver. The final determination will be made based off simulations once I have a final weight. In addition to the stock kit, I will be adding a <a href="http://www.scpconcepts.com/rocket-accesories.html">SC Precision thrust plate</a>, extending the motor tube to support a full 6-grain motor casing and adding a payload bulkhead from in the nosecone from <a href="http://www.ape-rc.com">Atteberry Performance Engineering</a>. I am a fan of capturing onboard flight video, so I will also mount a downward facing <a href="http://www.sony.com/electronics/action-cam/t/action-cam">Sony Action Camera</a> to the exterior (likely with a custom shroud). The deployment electronics will be redundant <a href="http://altusmetrum.org/TeleMetrum/">Telemetrum</a> units from <a href="http://altusmetrum.org">AltusMetrum</a>, which will also allow real-time telemetry and GPS tracking. The rocket will weigh approximately 52lbs when loaded with a 3-grain motor. For recovery, to keep the final descent under 20 fps, a 96" Iris Ultra Compact parachute from <a href="http://fruitychutes.com">Fruity Chutes</a> will be used for the main. (I will likely use a deployment bag to slow the release of the chute. At this time I have not selected a drouge size).

# Scale Drawing

The following was exported from my <a href="https://github.com/robderstadt/NAR-L3-Project/blob/master/rocksim/Gizmo_XL_DD-Updated.rkt">Rocksim file</a>, which has been updated from the original to include the thrust plate, nose weight and more accurate mass overrides where possible.

<img src="https://github.com/robderstadt/NAR-L3-Project/blob/master/images/plans/gizmo_plan.png"/>

* Length: 76.4835 Inches
* Diameter: 8.005 Inches
* Span Diameter: 24.005 Inches
* Calculated center of pressure: 53.8405 inches from tip of nosecone
* Aft CG limit: 45.7550 inches from tip of nosecone

These values are for a loaded 3-Grain motor and requires 125 oz of weight in the nosecone. 

# Components & Design

The stock Wildman kit consists of the following parts (the weights indicated are of the actual parts I recieved):

* 8" x 25" slotted fiberglass booster - 77.1 oz
* 8" x 25" fiberglass payload tube - 78.5 oz
* 8" x 12" fiberglass coupler - 47.5 oz
* 8" 4-1 ogive fiberglass nosecone - 45.7 oz
* 3/16" G10 fiberglass fins - 21.1 oz each
* 2 x G10 coupler rings -  4.8 oz each
* 2 x G10 airframe rings - 5.3 oz each
* G10 airframe bulkplate - 7.3 oz
* G10 coupler bulkplate - 6.8 oz
* 98mm 2-piece fiberglass motor mount (12" - 11.9 oz, 15" - 15.4 oz)

In addition to these, the following will be used to complete construction:

* <a href="http://www.aeropack.net/motorretainers.asp">Aeropack flange-mounted 98mm retainer</a>
* <a href="http://www.scpconcepts.com/rocket-accesories.html">SC Precision</a> thrust plate - 21.0 oz
* <a href="http://www.scpconcepts.com/rocket-accesories.html">SC Precision</a> 1015 Airfoil rail guides (fits 1.5" rail)
* APE removable bulkhead (to utilize nosecone as payload bay if desired) 
* Aeropoxy
* JB Weld
* Carbon filler


# Electronics & Deployment Configuration

* 2 x AltusMetrum Telemetrum flight computers
* 2 x APE electronics trays drilled for Telemetrum
* 2 x Lithium Ion Polymer Battery - 3.7v 2500mAh
* 4 x plastic zip-ties (to secure batteries)
* 4 x Molex locking connectors
* 2 x rotary switches
* 8 x brass standoffs
* 2 x quad screw terminals and mounting bolts
* 4 x machined aluminum ejection charge caps (from Blast Cap Rocketry, now defunct)
* 2 x pre-sewn shock cords (length, size TBD).
* 6 x quicklinks
* 2 x swivels

Two identical flight computers will be setup, one as a primary, the other as backup. Telemetrum flight computers run on the 70cm amateur radio band and require a Technician's class license (and callsign) to operate. I will use KD0WDA (my callsign) to operate each unit on a different channel. Power to each flight computer will be controlled by a rotary cam, 2 position (110V and 220V) switch. JST connectors will be used for the battery connections, so the LiPo's can be easily removed. It should be noted that the flight computer is configured to be "always on" with pins 1 & 2 shorted. The switch controls the power to the board, so when applied, the board boots up.

<img src="https://github.com/robderstadt/NAR-L3-Project/blob/master/images/plans/GizmoXL_Wiring.png"/>

The coupler forms a payload bay (albeit with the motor mount running through it in this case) with two end-caps held together by 1/4" stainless steel all-thread. Each Telemetrum, it's battery and rotary switch will be mounted to a fiberglass sled that is then mounted to the all-thread stringers. Access to the rotary switch will be made through two small holes (drilled through the coupler and body tube). This allows each flight computer to be powered on/off independently by inserting a screwdriver through the access hole to reach the rotary switch. A Molex wiring harness will be used to connect the Telemetrem terminals (apogee, primary and battery) to the switch and terminal blocks. Each coupler/av-bay bulkhead will have a quad screw terminal mounted to it on the outward facing side and will be connected to the electronics harness through a small wire-size hole. Each bulkhead will also have two aluminum ejection charge canisters mounted on the outward facing side. These can be charged and wired with an electric match/ignitor that connects directly to the screw terminal. 

_I am also considering adding two micro USB panel mounts to this configuration to allow the Telemetrum to be accessed without taking the entire payload bay apart. Because there is no switch band, I'm looking for a clean solution to do this._



# Construction

Construction will largely follow the <a href="https://www.wildmanrocketry.com/productimages/Instructions/Wildman/GizmoXLDD.pdf">guide provided by Wildman Rocketry</a>. The actual process for this model are detailed below.

# Stability evaluation

# Expected performance/flight profile

# Pre-launch checklist

# Launch checklist

# Post flight checklist

# Contingency checklist