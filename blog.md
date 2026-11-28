---
layout: default
title: "Testing reported orbs and cubes against public instruments"
description: "An accessible summary of a conditional UAP engineering model and its evaluation against public geophysical, acoustic, radar, and transponder records."
---

# Testing reported orbs and cubes against public instruments

Accounts of spherical and cubic UAP—objects said to hover without rotors, accelerate sharply, fly faster than sound with no boom or heat plume, and move between air and sea—almost always rest on eyewitness testimony or short official summaries. Rather than debating whether those reports are accurate, we asked a narrower engineering question. If a real machine behaved that way, what physical fields would it need, and what would public instruments record as it passed?

This essay outlines the model, our checks across five public sensor networks, and the limits those checks set. Full math, tables, and references are in [the manuscript](paper.html). The model is strictly speculative engineering: it turns qualitative reports into concrete tests. Where public sensors were close enough to look, they saw none of the predicted signals. Those null results rule out large, fast craft of the modelled kind near the sensors, while leaving small orbs, low or brief drones, and distant events unconstrained.

## Public records examined

* **Magnetometers (magnetic observatories):** One-minute geomagnetic records from the USGS Geomagnetism Program, tracking ambient shifts in Earth's magnetic field.
* **Seismometers:** Broadband ground-motion archives from EarthScope, plus three island stations off Southern California.
* **Hydrophones (underwater microphones):** SanctSound coastal data, Blake Plateau arrays, and the 2005–2009 Scripps HARP Southern California archive on NOAA's public cloud storage.
* **Weather radar (NEXRAD):** NOAA Level II and Level III scans from 1996 to 2025, together with airport Terminal Doppler Weather Radars (TDWR).
* **Aircraft transponders (ADS-B):** Daily volunteer logs from adsb.lol, cross-checked against free ADS-B Exchange samples, plus AIS ship tracks for speed calibration.
* **Sighting lists and site databases:** Geocoded NUFORC reports, the Global Power Plant Database, 2010 U.S. Census tracts, and Nuclear Regulatory Commission (NRC) drone logs.
* **Official reports:** Public slides and summaries from AARO and the Department of Defense, used strictly as an external benchmark.

## Treating reports as design specs

Arguments over UAP usually stall on whether witnesses can be trusted. We stepped past that debate by taking five reported behaviours as fixed design specs: lift with no visible rotors or wings, abrupt acceleration, supersonic flight with no boom or heat, low observability, and transit between air and sea. Adopting those five points does not mean we endorse them. It simply lets standard physics tell us what a craft doing those things must emit.

Official material serves as a benchmark for comparison. AARO and DoD slides describe round objects of 1–4 m moving from hover up to Mach 2 with no visible heat plume, while saying nothing about booms, weight, magnetic fields, or underwater speed. Official case reviews also dispute the 95 mph Aguadilla underwater claim and state that no resolved case shows performance beyond known technology.

## What the model demands: steering air with a magnet

### Solving the sonic boom

Any solid object moving faster than sound squeezes the air ahead of it into a bow shock. That shock creates both a sonic boom and intense heating. For a craft to fly supersonically with no boom, the air ahead cannot pile up; it has to be guided smoothly around the hull before compression starts.

Standard propulsion cannot do this. Downwash, jets, and ordinary electric or magnetic forces fail the five behaviours under known physics. Avoiding a shock takes a volume-wide, gravity-like potential we call the "hill and moat": potential hills at the nose and tail, and a low-potential moat around the waist. Incoming air slows gently up the nose hill, speeds through the moat around the waist, and recovers over the tail hill without ever being squeezed. For a sphere, this yields an exact boom-free flow, which we verified in a two-dimensional compressible flow solver.

![The gravity landscape around the craft](figures/fig03_hill_and_moat.png)

*Figure 1. The hill-and-moat potential around a sphere: air climbs a hill at the nose, speeds through an equatorial moat, and climbs a second hill at the tail without compression.*

### The coupling gap

No known force in physics supplies this potential. That gap is the main finding of the study, and we express it in two ways. In gravity terms, an unknown amplifier would have to make field energy act as a repelling gravity source roughly 10²⁴ (a trillion trillion) times stronger than ordinary gravity at 100 mph, rising to 2.5 × 10²⁶ times at Mach 2.

In our current working form, the craft steers air with a magnet: ambient air drifts along magnetic field lines as **u**<sub>air</sub> = **u**<sub>wind</sub> + *k* **B**, where *k* is measured in metres per second per tesla. For ordinary magnets, *k* is zero; otherwise air would stream around every bar magnet. We use a working value of *k* = 52 m s⁻¹ T⁻¹, within a bracketed range of "a few tens to a few thousand." What could make *k* non-zero remains completely unknown. (Earlier notes used *k* for a separate shape factor between 0.19 and 1.5; here *k* means only the magnetic coupling.)

### Baseline craft and field fall-off

The working design is a single steady bar magnet pointed along the direction of travel. At *k* = 52, the field at the hull's pole reaches 0.86 T at 100 mph and 13.1 T at Mach 2. Because all magnetic fields scale as 1/*k*, the Mach 2 pole field is 13 T at *k* = 52, 2.3 T at *k* = 300, and 0.7 T at *k* = 1,000.

Far from the hull, a dipole field drops as the cube of distance: double the range and the field falls to one eighth. That steep drop explains why regional observatories can catch only very large or very close craft, while small orbs pass unseen unless a sensor sits right nearby.

![The argument as a stack of claims](figures/fig01_stack.png)

*Figure 2. Structure of the argument, from the mathematically exact hill-and-moat flow at the base to the unexplained coupling amplifier at the top.*

### Why cubes strain the model

Moving from spheres to cubes creates a severe geometric problem. A magnet wound on a sphere gives an even field inside, so an orb can act as its own flow-deflecting bubble. A sharp-edged cube would need infinite field at its corners unless the bubble stands off from the hull. Even placing a cube corner on the bubble edge takes 33 T at sea level, well above our 8–14 T structural limit. The one detailed congressional report of a cube inside a clear sphere described a stationary object, which asks far less of the field than fast flight.

### Secondary predictions

Three more predictions follow from the same physics. First, supersonic flight would be quiet rather than totally silent: gusty air should trigger soft pressure pulses of a few pascals, compared with 50–100 Pa for a typical jet sonic boom. Holding that low level requires matching field strength to airspeed within ~0.05%; a 1% error leaves 2–3% of a bare sphere's pressure wave.

Second, a plain orb cannot stay cold at high speed. Steered air rubbing past the hull still warms it by ~140 K at Mach 1.2 and 400–460 K at Mach 2. Blocking that heat would need a ~10⁶ J/kg barrier that no known physics provides. Third, moving a strong magnet through conducting seawater creates eddy-current drag, much like a magnet falling slowly through a copper tube. Onboard power would cap underwater speed, and the same craft should move faster in fresh water than in salt water. (An earlier numerical power estimate was withdrawn during review and is omitted.)

## Five public instrument networks

A craft carrying these fields should leave clear traces on ordinary sensors: a dipole spike on magnetometers, a gravity-like tug on seismic masses (whatever the value of *k*), fast Doppler slides on hydrophones, metal echoes on weather radar, and—if reported drones drew military aircraft or were misidentified planes—tracks in transponder logs.

* **Magnetometers:** We removed the slow daily trend inside each sighting window and subtracted readings from a distant reference station to cancel regional geomagnetic shifts.
* **Seismometers:** Rather than inverting old instrument responses, we ran the predicted proof-mass pull forward through each station's published transfer function to get expected digital counts.
* **Hydrophones:** We estimated pass-by speed from the Doppler pitch drop—the same shift you hear as an ambulance siren passes—and tested the code on AIS-tracked ships before scanning public audio.
* **Weather radar (NEXRAD):** A radar beam climbs with range above the curving Earth, much like a flashlight tilted slightly up. Distant sites are visible only above a minimum height, so low drones slip underneath. For each site we calculated beam height, terrain blockage, and minimum target size, then checked compact echoes against radar wind speeds.
* **Aircraft transponders (ADS-B):** Volunteer receivers log aircraft that broadcast their position. Small drones do not broadcast, so ADS-B cannot see them, but it shows whether military or police aircraft circled sites on incident nights.

To avoid chasing noise, we used three standard checks: **control squares** at the same range from the same radar, **shuffle tests** (shifting or shuffling dates to see how often chance matches the data), and **pre-set rules** fixed before looking at results (including a hashed protocol for New Jersey). Where a check was added after seeing initial data, we say so plainly.

## What the records showed

### Historical sightings: flat magnetic and seismic traces

**Phoenix Lights (13 March 1997).** Reports describe a V-shaped craft about 1.6 km wide moving at ~191 m/s. The Tucson magnetometer, 14 km from the reported path, stayed within 1.6 nT of its baseline trend against 3,000–690,000 nT predicted. The Tucson seismometer (18.5 km from Davis-Monthan Air Force Base) stayed at or below 10⁻⁷ m/s², versus 3 × 10⁻⁵ to 5 × 10⁻⁴ m/s² predicted.

**JAL 1628 (Alaska, 17 November 1986).** The College magnetometer (~24 km from the jet's track) strayed at most 11 nT from trend—8 nT after subtracting Sitka—against 5–13,000 nT predicted. That rules out a modelled dipole craft near Fairbanks up to *k* ≈ 2,500–25,000 depending on claimed size, covering almost the entire plausible range of *k*. The College seismometer showed at most 48 counts against 4,100–110,000 predicted. Ordinary explanations predict the same flat records, so these instruments bound the model without settling what witnesses saw.

**Cases beyond sensor reach.** Most famous sightings cannot be tested with public geophysical data. Stephenville (2008) sits 840 km from the nearest magnetic observatory, and at Palo Verde (2019), no public sensor could detect 2 ft objects flying at 200–300 ft. These sighting checks, along with the initial nuclear-plant and weapons-site passes, did not undergo independent review.

### Nuclear power plants and weapons sites

Across 64,076 NUFORC reports (1995–2014), sightings within 50 km of nuclear plants showed no excess over population-matched coal plants (ratio 1.00, range 0.89–1.14). On weather radar, we checked 31 timed drone incidents at 11 nuclear plants logged by the NRC. None of the six clean windows showed a metre-scale metal target, and most logged drones flew beneath the lowest beam. The strongest echo—at Clinton on 12 March 2024 (28–33 dBZ across five cells, gone in under a minute)—was most likely a compact bird flock and remains an unconfirmed lead.

At Pantex (25 June 2023) and Barksdale Air Force Base (9–15 March 2026 versus the prior week; 3,432 sweeps in total), radar showed neither a drone swarm nor a metre-scale reflector. At Barksdale, a swarm would have appeared above ~100 m for small drones or ~30 m for large ones, whereas low, hovering, or brief flights would be missed.

### July 2019 Navy encounters off Southern California

Island seismometers on Catalina and San Clemente showed nothing setting the July 2019 Navy nights apart from normal weekend traffic. Sunday 14 July ranked 4th of 26 nights at station CIA and 2nd at AVC; the USS *Omaha* night of 15 July ranked 16th and 6th.

### Ship calibration and 186,000 hours of hydrophone audio

Before scanning public audio, we tested our Doppler speed estimator on 15 AIS-tracked ships passing within 3 km of station OC02 under pre-set pass rules. It gave 6 readings across 4 ships, with 5 of 6 within 20% of transponder speed and a median ratio of 0.90 (the script printed 0.93 by taking the upper middle value; either passes). The estimator reads ~10% low and catches only a fraction of close passes, meaning real fast movers would read slower than they are rather than faster.

Across ~186,000 hours (21 years) of public hydrophone recordings—Santa Barbara, Juan de Fuca, Gray's Reef, Virginia Capes, Hawaii, the Blake Plateau, and the 2005–2009 Southern California HARP archive—79 candidates crossed the 45 m/s (~90 knot) threshold. Every one had an ordinary source: 45 aircraft, 22 boats, 9 fish choruses, and 3 noise or weak signals. About 29,000 hours on the Blake Plateau yielded zero flagged fast movers. Processing ~54 TB of cloud audio (46.5 TB Southern California, 6.4 TB near nuclear-ship bases, 0.91 TB Blake Plateau, 0.15 TB Santa Barbara Channel nights) on AWS spot instances cost $35.34, under our $50 target.

### No post-2017 jump in civilian reports

Civilian report counts show no surge after 2017. No group of nuclear sites rose significantly after 2017 against controls; the closest was bomber bases at ×1.6 against military controls (*p* = 0.10), well short of significance. The post-2017 rise widely discussed in the press comes from military reports to the Pentagon, which are not public case by case.

### Thirty years of weather radar (1996–2025): a sensor effect

Our largest radar test asked whether small night-time echoes near 23 nuclear sites grew over thirty years. Each radar's hardware upgrades (2008 super-resolution; 2011–2013 dual-polarisation) acted as a natural control: jumps tied to each radar's upgrade date point to the hardware rather than the sky.

By our pre-set rules, the result is a **sensor effect**. Small echoes over control squares dropped to roughly a quarter of their 1996–2007 level across every radar alike, while near-to-control ratios stayed flat (×0.95 across all sites, *p* = 0.84).

### Surry and Barksdale incident nights

Per-echo Doppler tests at the Surry nuclear plant (Virginia) and Barksdale Air Force Base (Louisiana) found no stand-out on incident dates (*p* = 0.11–0.84). One Surry track test gave *p* = 0.043, but it rested on a single likely spurious track on 10 December drifting with the wind. Spring bird migration at Barksdale prevented its track test from running at all.

A Doppler-aided tracker built after seeing the first results failed on real data, matching only 11 of 83 drifting tracks (13%) at Surry. Weather radars sweeping every 4–7 minutes cannot track small targets in cluttered skies.

### New Jersey (November–December 2024)

Across 10 testable site–radar pairs in New Jersey, we ran 26 tests with a pre-set Bonferroni cutoff of *p* < 0.0019 (0.05 / 26) to guard against false positives. None passed. The closest result (*p* = 0.0034, Earle's pier from Newark) came from a drop in echoes over the New York Upper Harbour control patch rather than a rise over the pier.

The best-sited radars see down to ~40–90 m, rising to ~150 m at Picatinny Arsenal and ~260 m at Lakehurst. Airport radars sweep every 6 minutes, and no sighting carries a clock time. These tests rule out persistent swarms above radar height, while leaving low or brief flights unconstrained.

### Aircraft transponders: no pre-set military response

No site showed a significant rise in loitering or orbiting military, government, or helicopter aircraft on incident nights under our main pre-set measure (Surry: 0.20 vs. 0.04 aircraft/night, *p* = 0.32). At Barksdale, however, comparing against ADS-B Exchange showed that adsb.lol missed 98% of low-altitude aircraft-minutes (8 vs. 420) and all 10 low military ones, so the Barksdale null tells us little.

**Surry helicopters.** No tracked aircraft came within 3 km and below 600 m at any of the six logged sighting times. Military helicopters from Fort Eustis (~9 km away) were 5–8 km away during two sightings—including a CH-53 4.9 km east at 19:55 on 17 December, one minute before drones were logged at 19:56—making routine training flights a plausible source of the sightings as well as a possible response. Military helicopter minutes were higher on incident nights (26.4 vs. 5.7 min/night, *p* = 0.003), but all five incident nights were weekdays. Restricting the comparison post hoc to 15 quiet weekday nights left helicopter counts non-significant (3.8 vs. 1.8, *p* = 0.09), though cumulative minutes stayed higher (26 vs. 8, *p* = 0.01).

**Picatinny Arsenal.** Descriptively (outside planned tests), New Jersey State Police helicopters orbited within 1 km of the arsenal on 18, 19, and 20 November and 14 December, versus zero orbits in the prior 12 days—a short baseline against routine police flights.

### Added later: how long the drones over nuclear plants stayed up

A fair question about the drones over nuclear plants is how long they stayed up. An ordinary drone has to come down when its battery runs low, so one that stays up far too long would stand out. We read every drone report in the two logs the Nuclear Regulatory Commission (NRC) has released, from September 2022 to March 2026. Five reports appear in both logs, which leaves 102 incidents.

Before reading any report, we set the yardstick from makers' own ratings, which are best cases in still air. The best consumer drone of the period, the DJI Mavic 3, is rated at 46 minutes, and the professional DJI Matrice 350 RTK at 55. Flight times have roughly tripled in a decade, so for reports from 2022 on, this yardstick is generous.

No report describes one drone watched without a break for longer than that. The longest single drone seen in one unbroken stretch "hovered for about 25 minutes", at Braidwood in Illinois in December 2024, and the typical one was in view for about 4 minutes. Seventeen incidents ran longer than 45 minutes, some for three hours or more, but every one involved several drones or breaks between sightings. That is what ordinary drones taking turns, or coming back after a battery swap, would look like. In two of them, at Limerick in Pennsylvania and at Arkansas Nuclear One, guards wrote that the same drone came back after a break, over one to two hours. Their notes can't tell us whether it really was the same one.

After seeing these results, we also flagged two kinds of case for a closer look. Twenty of the 102 were watched for more than 35 minutes from first to last sighting, breaks included. Two drones were described as silent: one about 3 by 4 ft at Millstone in Connecticut that "produced no sound", and a small winged one at Diablo Canyon in California that was "extremely quiet". None of the 20 long cases is also a quiet one. Only 3 of the 102 reports mention sound at all, so for most of them we simply don't know how loud the drone was.

On flight time, then, the record shows no clear anomaly, but these are guards' notes and not sensor tracks. The case that most needs a closer look is Salem and Hope Creek in New Jersey, where two drones stayed at the edge of the site for at least three hours and the report never says whether they were swapped. The plant's own security log would settle it. In a fresh-context check, a reviewer that had not seen our sorting sorted 36 of the reports again, and agreed with us on 35.

### Added later: the San Diego weather radar during the Nimitz encounters

In November 2004 the cruiser USS Princeton reportedly tracked objects off Southern California for days, many of them high up; press accounts give 28,000 ft, about 8.5 km. On 14 November an F/A-18 crew saw the "Tic Tac". The positions are not public, but accounts put the area roughly 100 miles south-west of San Diego. The only public instrument that could have looked is the San Diego weather radar, and its 2004 recordings survive. We read all 2,479 of its scans from the week of the encounters, 10 to 16 November, and from the week before.

What this radar can test is narrow: something hanging still, high up, for a quarter of an hour or more. That isn't the Tic Tac sighting itself, which Fravor told Congress lasted about five minutes, low over the water. It is the controller's account, as Fravor gave it, that for more than two weeks objects had been coming down from above 80,000 ft to about 20,000 ft, about 6 km, and staying there for hours. Aircraft can't do that, birds don't fly that high, and clouds and military chaff drift with the wind. Before looking at the encounter days we fixed the rules. We would count a small, sharp echo 4 to 10 km up, over open sea 100 to 250 km south-west of San Diego, that stayed within 2 km of one spot for at least 15 minutes and was not drifting with the wind.

**Could it have seen such a thing?** A radar doesn't see size. It sees how much of its energy bounces back, which engineers call radar size and give as an area. Shape and material matter more than bulk: a person is about 1 m², and a small fighter jet a few m². A weather radar is built for rain, which fills its beam. A single object fills only a sliver of the beam, and the beam widens with distance, from about 1.7 km across at 100 km out to about 3.3 km at 200 km. So the farther away an object is, the fainter it looks. We read the faintest echo the radar reports at each distance from its own data, and compared it with what an object would give. A 10 m² object would have stood out everywhere in the area, even at the edge of the beam, and a 1 m² object out to about 200 km. In the midday scan we checked on 14 November, the higher beams showed nothing at all over the area, which fits the clear skies and calm seas the pilot described. A hovering object would have been the only thing on the screen.

**What it saw.** No echo over the search area met the rules in either week. Since the objects were reportedly seen for more than two weeks before 14 November, the week before probably falls inside that time too, so it is a second week searched rather than a quiet week to compare with. On 14 November, 134 small, high echoes came and went over the day, and none lasted even three scans. The only echoes anywhere that hung high and still were hills, all in the comparison area: Santa Catalina and San Clemente islands and the Palos Verdes hills, whose strong echoes leak into the higher beams. We added the mask that labels them after the first run, and we say so. One rule from the plan, the 15 minutes, was missing from the first version of the code. Without it, two 10-minute echoes on a showery morning would have counted, and the answer would have been the same.

**What it can't see.** It can't test the famous moves. In his 2023 testimony to Congress, the pilot, David Fravor, said the controller reported the object roughly 60 miles away in less than a minute, and that falls between scans 5 to 10 minutes apart. It can't test anything low: Fravor saw the Tic Tac over the water and then climbing at about 12,000 ft, under the band we searched, for moments before it shot away. It can't test objects that milled around rather than parking: anything moving more than about 2 km between looks would look like the many passing echoes, which can't be told from aircraft without aircraft records. And it misses anything that stopped for less than 15 minutes, anything very stealthy, and the radar's blind spots. About 18% of the area is seen only by the lowest beam, which the rules don't count, and the archive has no data for 13.6 hours on 9 and 10 November. The Princeton's own radar records would settle much of this, and they aren't public.

## What the null results mean

A null measurement sets a detection limit: like a fishing net with a fixed mesh size, an empty net rules out large fish while saying nothing about minnows. Here, the bounds are concrete:

* **Excluded:** Large, fast craft of the modelled class near observatories (such as a 1.6 km dipole craft near Tucson, or a bubble wider than ~120 m at 191 m/s passing the Tucson seismometer); fast movers above 45 m/s in 186,000 hours of hydrophone audio; metre-scale metal reflectors above plant radar horizons; and persistent high-altitude drone swarms over Barksdale or New Jersey bases.
* **Unconstrained:** Small orbs (a 2 ft orb at 200–300 ft is invisible to distant public sensors), low or brief drones below radar beams, hovering targets cut by clutter filters, and events far from any observatory. Ordinary explanations predict the same flat records.

For transparency, the 1996–2025 radar study, Surry/Barksdale, New Jersey, and ADS-B work had fresh-context reviews (with failed tracker checks kept as reported limits), while the sighting, nuclear-plant, and weapons-site passes were not independently reviewed. Pre-set rules covered the ship pass mark, the 1996–2025 decision matrix, the core Surry/Barksdale rules, the hashed New Jersey protocol, and the main ADS-B measure. Post-hoc checks included the per-echo Doppler tests, the Doppler-aided tracker, the Surry weekday check, a pooled hydrophone report-day test, and one government-aircraft label tweak.

## What better data would take

Public archives are limited by distance, slow sweep rates, clutter filters, and missing clock times. Without knowing the exact minute of a sighting, a 30-minute drone flight gets buried inside a full night of radar scans.

Three things would narrow these bounds:

1. **Non-public radar and dispatch logs.** On 26 November 2026 we filed 17 public-records requests (federal FOIA and New Jersey OPRA); 8 have been acknowledged and none answered yet. They ask for FAA terminal radar tracks (which sweep every few seconds and see non-transponder targets), base/tower/police logs with clock times, and counter-drone sensor records—where even documented non-detections would help. Exemptions and routine overwriting may limit what comes back.
2. **Nearby field sensors.** Catching a small darting orb takes a magnetometer or broadband seismometer within ~100 m (a hovering orb gives no modelled signal). Pairing a magnetometer, accelerometer, and camera on a shared clock would turn sightings into direct physical tests.
3. **Exact clock times.** Noting the exact minute of a sighting remains the most useful detail any witness can record.

## Outlook

Taken at face value, reported orb and cube behaviours point to a strong, speed-tied dipole magnet steering air through a coupling absent from known physics. Public magnetometers, seismometers, hydrophones, weather radars, and aircraft transponders saw none of those signals within their reach. Those bounds rule out large, fast craft of the modelled class near instrumented sites while leaving small orbs, low or brief drones, and unmonitored skies open. We plan to update this summary if the pending records requests return substantive data.

Two checks we added later point the same way. No drone in the nuclear-plant logs was watched without a break for longer than a battery lasts, and the San Diego weather radar saw nothing hanging high over the sea during the week of the Nimitz encounters.

*This work was carried out with an AI assistant (Claude) under the author's direction.*
