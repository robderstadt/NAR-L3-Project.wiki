# Overview

My NAR Level 3 project is based off the <a href="https://www.wildmanrocketry.com">Wildman Rocketry</a> <a href="https://www.wildmanrocketry.com/ProductDetail.aspx?product=3157">Gizmo XL Dual-Deployment </a> kit. This is an 8" diameter model that is flown on a 98mm motor. Standing at only a 76.5" tall, it is a fat and stubby rocket, but still fits within NAR's 4:1 fineness requirement. It's a fairly straightforward build, with the exception of the payload bay/coupler that has the motor mount running through it. ~~I'm planning the certification launch on a Cesaroni M2505 Classic.~~ ***Due to lack of CTI reloads, I am looking at the AeroTech M1419 as a potential motor.*** The final determination will be made based off simulations once I have a final weight. In addition to the stock kit, I will be adding a <a href="http://www.scpconcepts.com/rocket-accesories.html">SC Precision thrust plate</a>, extending the motor tube to support a full 6-grain motor casing and adding a payload bulkhead from in the nosecone from <a href="http://www.ape-rc.com">Atteberry Performance Engineering</a>. I am a fan of capturing onboard flight video, so I will also mount a downward facing <a href="http://www.sony.com/electronics/action-cam/t/action-cam">Sony Action Camera</a> to the exterior (likely with a custom shroud). The deployment electronics will be redundant <a href="http://altusmetrum.org/TeleMetrum/">Telemetrum</a> units from <a href="http://altusmetrum.org">AltusMetrum</a>, which will also allow real-time telemetry and GPS tracking. The rocket will weigh approximately 52lbs when loaded with a 3-grain motor. For recovery, to keep the final descent under 20 fps, a 96" Iris Ultra Compact parachute from <a href="http://fruitychutes.com">Fruity Chutes</a> will be used for the main. (I will likely use a deployment bag to slow the release of the chute. At this time I have not selected a drouge size).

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

1. The aft motor tube and centering rings were washed with a light dish soap, sanded with 60-grit paper then rinsed and soaked overnight to remove as much debris as possible. The parts will be cleaned again before applying adhesive.

2. Three holes where drilled in the aft centering ring to mate with thrust plate. 

  In order to keep the centering ring flush with the fin, a gap is required between it and the thrust plate. I used three 10-32 threaded aluminum spacers as stand-offs (which happens to be just right for aligning the thrust plate and aft centering ring with the fin slots when inserted in the booster tube). They are attached through the forward end of the aft centering ring with 10-32 x 1/2 button-head screws and washers. These will threaded with loctite and permanently bonded in place with JB-Weld (once the motor mount is epoxied in place this hardware will be inaccessible). The thrust plate will be removable, and is attached using three 10-32 x 5/8 screws. The gap will make a convenient access point for mounting the aft most rail button.

  <img src="https://github.com/robderstadt/NAR-L3-Project/blob/master/images/build/thrust_plate.png"/>

  <img src="https://github.com/robderstadt/NAR-L3-Project/blob/master/images/build/motor_mount_1.png"/>

  <img src="https://github.com/robderstadt/NAR-L3-Project/blob/master/images/build/aft_ring.png"/>

3. Four holes were drilled in the forward centering to accept two u-bolts (5/16" x 1 3/8" x 2 1/2"). These will be attachment points for the booster recovery harness. They are backed by a large plate and secured permanently with stop-nuts.

4. The entire assembly was dry-fit. The location of the forward centering ring along the motor tube was marked. The root edge of the fins have not been sanded yet in this image.

  <img src="https://github.com/robderstadt/NAR-L3-Project/blob/master/images/build/motor_mount_2.png"/>

5. The u-bolts where permanently installed on the forward centering ring and the ring then bonded to the motor mount. The parts were cleaned with solvent to remove any oils that may have resulted from handling during the prior steps.

6. The interior bonding surfaces of the booster were sanded, along with a 1" strip along the exterior fin slots (where the filets will bond). The root sides of the fins where also sanded with 60-grit to ensure a solid bond. 

  <img src="https://github.com/robderstadt/NAR-L3-Project/blob/master/images/build/fins_sanded.png"/>

  All parts where then washed and cleaned with acetone. 

7. The forward centering ring was then bonded into the booster (along with the attached motor tube) using Aeropoxy and 406 filler. The ring was positioned so that the u-bolt hardware would not interfere with the fins (i.e. the long washer just clears the area where the fin would bond to the centering ring).

  The rear centering ring was installed to ensure proper alignment, but not bonded. It will be removed so that internal filets may be made when the fins are installed. This is a deviation from the Wildman directions that use an injection technique to create filets. I wanted more control and a visual indication that the bonds where made (in my kit the tubes are black and impossible to verify the bond). 

8. The fins where tacked into place with JB-Weld along the root edge. When cured, the rear centering ring was removed to provide access to the interior of the body tube so that filets could be made. 

9. Internal fillets where made between the fin wall and the motor tube with G5000 epoxy (RocketRoxy) and a small amount of West 406 structural filler. I verified the filets ran the entire length of the fin/tube interface. 

10. Internal fillets where made between each fin and the wall of the body tube with G5000 (for these I didn't feel that the 406 was necessary. This epoxy has plenty of thickener in it and was already having a hard time flowing down the length of the joint). I made these fillets a little lighter than the ones attaching the fins to the motor tube in hopes of keeping the weight down at the rear. 

  <img src="https://github.com/robderstadt/NAR-L3-Project/blob/master/images/build/internal_fillets2.png"/>

  <img src="https://github.com/robderstadt/NAR-L3-Project/blob/master/images/build/internal_filets.png"/>

11. The aft centering ring was bonded into place on the interior (motor tube, body tube and aft fin edge) using G5000. Once the ring was in place the booster was flipped to allow the epoxy to flow around the interior joints. The thrust plate was installed to check for fit, then removed. 

  <img src="https://github.com/robderstadt/NAR-L3-Project/blob/master/images/build/aft_retainer_bonded_inside.png"/>

  <i>At this point I couldn't help but put it all together</i>

  <img src="https://github.com/robderstadt/NAR-L3-Project/blob/master/images/build/half_done.png"/>

12. Fillets where made on the exterior side of the aft centering ring where it meets the body and motor tube using JB-Weld. 

   <img src="https://github.com/robderstadt/NAR-L3-Project/blob/master/images/build/aft_ring_fillets.png"/>

13. External fillets were made with G5000 and black pigment. 

   <img src="https://github.com/robderstadt/NAR-L3-Project/blob/master/images/build/fillets.png"/>

14. Fillets where sanded smooth between the airframe and fin. 
 
  <img src="https://github.com/robderstadt/NAR-L3-Project/blob/master/images/build/sanded_fillets.png"/>

15. Cosmetic imperfections in the fillets where filled with DAP plastic wood, sanded and then primed with grey Rustoleum primer.

  <img src="https://github.com/robderstadt/NAR-L3-Project/blob/master/images/build/finished_fillets_and_primer.png"/>

16. Epoxied centering rings and bulkheads together that make up the end-caps of the av-bay.

17. Drilled holes for u-bolts, blast caps, wiring ports, terminal blocks and all-thread.

18. Mounted all hardware to end-caps.

  <img src="https://github.com/robderstadt/NAR-L3-Project/blob/master/images/build/av-bay-components.png"/>

19. Epoxied center motor tube one end-cap. This av-bay has a motor tube running through it to support larger motor casings.

20. Epoxied above assembly to av-bay, so that one end it permanently attached.

21. Sanded av-bay tube to ensure smooth, but snug fit between booster and payload.

22. Marked and drilled three holes through the av-bay and payload tube to accept 6-32 fasteners from LumaDyne. These are used to securely attach the av-bay to the upper body during launch.

23. Marked, drilled and tapped three 2-56 holes between the coupler and booster. These will accept nylon 2-56 shear pins.

24. Marked, drilled and tapped three 4-40 holes in the nose cone and upper body tube. These will accept nylon 4-40 shear pins. I used 4-40 to make this junction stronger than the booster section to prevent early main chute deployment. 

25. Drilled 1/4" "half hole" where the booster and upper body meet. This is used to index the tubes for alignment and serves as a vent in the payload.

26. Primed entire rocket. Painted upper section yellow, booster black.

27. Applied automative decal/wrap from StickerShock23.com

  <img src="https://github.com/robderstadt/NAR-L3-Project/blob/master/images/build/painted_and_wrapped.png"/>

28. Designed custom switch mount in Fusion360 and 3D printed two of them from Shapeways. These hold the electronics switches, but allow them to be secured on the inside of the av-bay of direct and easy access through an access port. I preferred this over trying to mount them to the electronics tray and then align to an access port.

  <img src="https://github.com/robderstadt/NAR-L3-Project/blob/master/images/build/switch_mount_render.png"/>

  <img src="https://github.com/robderstadt/NAR-L3-Project/blob/master/images/build/switch_mount_printed.png"/>

29. Constructed a set of wiring harnesses for the switches and battery. This places the switch between the positive lead of the battery, allowing a complete break of the circuit. 

  <img src="https://github.com/robderstadt/NAR-L3-Project/blob/master/images/build/wiring_harness.png"/>

30. Mounted switches to mounts, drilled access ports and adhered into place with JB-Weld.

31. Designed electronics tray using Fusion360. The tray mounts to one of the all-thread rods running through the av-bay and will hold two Telemetrum flight computers and their lipo batteries. The design was submitted to Shapeways for 3D printing.

  <img src="https://github.com/robderstadt/NAR-L3-Project/blob/master/images/build/electronics_tray_render.png"/>
  
32. Powder coated thrust plate yellow to match paint scheme. 

33. Applied "red" thread locker and attached 98mm Aeropac retainer to thrust plate.

  <img src="https://github.com/robderstadt/NAR-L3-Project/blob/master/images/build/retainer_install.png"/>

34. Applied "red" thread locker and attached thrust plate to the rocket. The three attachment points where ground down about 1/16 to 1/8 so that the thrust plate was entirely tight against the airframe. <i>In hindsight I would have built this entire assembly differently.</i>

   <img src="https://github.com/robderstadt/NAR-L3-Project/blob/master/images/build/thrust_plate_installed.png"/>

35. Took initial rocket weight (33.4lbs with motor casing). Ordered recovery gear based on a target weight of 50lbs from FruityChutes:

 * 2 x 30" Elliptical Parachute - 3.3lb @ 20fps (CFC-30). One will be for the drogue and one will serve as the pilot chute on the deployment bag for the main.

 * 1 x Iris Ultra 96" Standard Parachute - 50lbs @ 20fps (IFC-96). This will be the main chute.

 * 1 x 5.5" & 6" Deployment Bag (CDB-55) - 10" bag length. Deployment bag for the main chute.

 * 2 x 24" Nomex Blanket - 7.5" Airframe (NB-24). These will wrap the drogue and pilot chutes.

 * 1 x Stainless Steel Slider Ring - 1.566" ID (RING-1566). This will be used on the main lines of the main chute to slow deployment (i.e. reduce shock).

36. 3D printed electronics sled arrived today from Shapeways. I tapped all of the screw holes for 4-40 threads. The tray turned out well, although the small through-holes I modeled to secure the Telemetrum antenna where too small. I mounted the telemetrums in place with nylon 4-40 hardware and installed the lipo batteries on the back side. The sled fits snuggly along one the av-bay all-thread rods, keeping things very clean.

  <img src="https://github.com/robderstadt/NAR-L3-Project/blob/master/images/build/sled2.jpg"/>

  <img src="https://github.com/robderstadt/NAR-L3-Project/blob/master/images/build/sled1.jpg"/>

# Stability evaluation

*Waiting on motor selection and delivery of recovery gear.* 

# Expected performance/flight profile

In order to calculate the total weight of the rocket, I've <i>roughly</i> computed the required nose ballast as follows (based off Bob Dahlqvist's paper <i><a href="http://tccrockets.com/documents/report.pdf">Calculating Required Nose Weight</a></i>):

W<sub>n</sub>X<sub>n</sub> = W<sub>r</sub>X<sub>r</sub>

where:

W<sub>n</sub> is the nose weight to be added

X<sub>n</sub> is the distance of the nose weight center of gravity to the desired rocket's center of gravity

W<sub>r</sub> is the existing rocket liftoff weight (this includes motor and casing)

X<sub>r</sub> is the distance of the existing rocket center of gravity from the desired <i>new</i> center of gravity

Rearranging the equation yields: W<sub>n</sub> = W<sub>r</sub>(X<sub>r</sub> / X<sub>n</sub>)

In Rocksim, with the M1419 loaded and no mass override, this shows the CG as 53.599 inches from the nose. The center of pressure is 53.8405 inches from the nose. Using these values in the above calculation yields:

X<sub>n</sub> = 53.5991in - 25in = 28.5991in**

W<sub>r</sub> = 709.9229 oz

X<sub>r</sub> = 53.8405in - 8in * 1 (i.e. 1 caliber) --> 45.8405 inches from the nose; 53.5991 - 45.8405 = 7.7586in

** The CG of the nose mass was measured as 25in, which places it at the <i>base</i> of the nose cone. I'm planning to mount the weight in the base, rather the tip so that if there where a catastrophic separation of the nose cone it would tumble, rather than fall ballistically.  

W<sub>n</sub> = 709.9229 oz * (7.7586in / 28.5991in) = 192.5937oz or 12.04 lbs. 

This roughly puts the rocket at a total weight of:

33.4lbs (weight of model, plus casing) + 12.04lbs (nose ballast) + 8.99 (propellant weight of 4077g from ThrustCuve.org) = 54.43lbs. 

Due to the lack of CTI reloads, I am considering the use of an <a href="http://www.thrustcurve.org/motorsearch.jsp?id=424">AeroTech M1419</a>. Although I do not have a final weight on the rocket (impossible until I have a motor to compute actual CG then install nose weight). Assuming a rough takeoff weight of 54.43lbs:

Worse case, this gives a thrust to weight ratio of 5.87, calculated as:

(1419N / 4.44) / 54.43 =  5.87

As a rule of thumb, this is low, but suitable for a calm day. 

Additionally, the maximum allowable weight for a high power rocket permitted per NFPA
1127 is less than 1/3 of the average certified thrust of the
motor:

(1419N / 4.44) = 319lbs, 319lbs / 3 = 106lbs < 54.43lbs projected launch weight

In rocksim, this puts the model to 6555ft AGL, but unfortunately, it will not launch with enough velocity to clear the 8ft. rail with stability. 

Running the M1600 and M2100 give much better results. I'm currently checking on availability of these reloads.

# Pre-launch checklist

# Launch checklist

# Post flight checklist

# Contingency checklist