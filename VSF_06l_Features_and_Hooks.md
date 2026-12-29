# Supplemental Framework for VTOL Vehicle: features and hooks

Build 06l (2026-12-28). RimWorld 1.7. packageId `potemkinvillager.vtolsupplemental`.

This reference lists every mechanic the framework holds (135 in all, 133 ported and running, 2 listed but not ported) and every hook an aircraft mod uses to switch them on: the def extensions, comps, def types and XML classes, with their fields and defaults. It was generated from the 06l defs and source.

## 0. What's new since 05h

Builds 05i to 06l (2026-12-21 to 2026-12-28). All untested in game unless noted.

**New mechanics**
- **Fire from above:** the player's aircraft in flight fire over walls and at targets under constructed roofs. Every round comes down like a mortar shell: it brings down the constructed roof where it lands and hits what is below, while thick roofs still stop it. Auto-targeting takes roofed targets away from the home area; inside it they need the player's click, and stray rounds stop on the player's own roofs. Raiders' aircraft are unchanged. Works under Combat Extended too.
- **Helicopter air-to-air missiles:** a turret that takes only enemy aircraft in flight, by hand or by auto-targeting; a hit knocks out one engine whatever the armour. First built for the AH-1W's Sidewinders, which the Cobra has shelved for now.
- **Target designator:** with Combat Extended, the Griffon's co-pilot lases targets from the air for artillery, on this map or from another. The framework now runs it, and optics turrets look at the lased target.
- **Float wake and ripples:** aircraft on floats leave ripple rings, a wake, foam and white water, and splash on touching down on water.
- **Haulable heavy bombs:** under Combat Extended the Mk. 82 weighs 33 kg, the FAB-250 36 kg and the Harrier's Mk. 84s 80 kg (the cluster bombs' scale), so colonists can haul them.

**Weapons and targeting**
- **Missile damage spreads through vehicles:** a guided missile can share part of its hit with the vehicle's other parts (`vehicleSpreadShare`; the Apache and Alligator use half).
- **Reach rings** for rockets, fixed guns and missiles are centred on the weapon, like the firing wedge, and turret guns with a limited arc also draw a full range ring.
- **Combat Extended rockets fired in flight** can aim down at a ground target instead of flying past it (`aimAtGround`; the Ka-52's rockets and the Cobra's Zunis use it).
- The helicopter rules-of-engagement switch has a shorter description.

**Flight and evasion**
- **Runway landing queue:** fixed-wing aircraft wait their turn for the runway, or abort and circle. Landed aircraft clear the runway, aircraft in flight are drawn above those taking off or landing, and a short final near a map edge comes down more steeply.
- **Evasion settings:** a Stronger flares switch, and in-flight evasion sliders for jets, transport aircraft and helicopters (section 3).
- **Jets' evasion rule:** the A-10, Su-25 and Harrier follow the Prowler's rule: 40% of shots miss them in flight, 60% while flares burn. Their own mods carry it, and the framework applies it to their older builds.

**Transport and roles**
- **Vehicle airlift width:** a choice of 2 to 5 cells (section 3).
- **Rescue hoist:** also lifts downed escaped prisoners, who stay prisoners.
- **Sprayer pesticide:** a C-130/C-295 substance that kills blighted plants along with their blight, keeps blight off the sprayed cells for a while, and builds up toxins in anyone standing on them, as polluted ground does.
- **Sprayer substances under takeover:** since 03m, retardant, chlorine and phosgene oxime all acted as defoliant when the framework ran the C-130's sprayer, because class swaps lost enum values. Each substance works as its own again.

**Settings page**
- The page no longer cuts off after two rows, and the mechanic switches fold into an Advanced section (section 3).

**Art**
- **Body variants for upgrades:** an upgrade node can swap the body, rotor, shadow and pylon store art, combined with paints (`variants` on `CompProperties_MissileRails`; the Cobra's Viper upgrade).

**Compatibility and start-up**
- **Faster start-up:** type lookups are cached, and the takeover reads the patch list once.
- **VTOL Vehicle's December updates:** the smooth rotor sweep, getting out of an aircraft, and emergency landings after losing the cockpit work again.
- **Yayo's Combat 3:** guided missiles no longer vanish after launch. With that mod they fly at its faster bullet speed (3 times by default).
- **Newer RimWorld 1.7 builds:** aircraft in flight no longer slow pawns walking under them, and the start-up warning about it is gone.

## Contents

0. What's new since 05h
1. How an aircraft opts in
2. Takeover of older mods
3. Mod settings
4. Aircraft research
5. Features by group
6. Hooks: def extensions and comps
7. Other classes usable in XML
8. Fuel consumption reference

## 1. How an aircraft opts in

**Helicopters and VTOL aircraft.** Give the vehicle def a `VTOLSupplemental.SupplementalAircraft` extension. Set `kind` to `Helicopter` or `Jet`. The airframe numbers it inherits from `VTOLSupplemental.Mechanics.AircraftMechanics` (section 6) tune each mechanic; anything left out keeps its default. A `<mechanics>` entry switches one mechanic off for that aircraft:

```xml
<modExtensions>
  <li Class="VTOLSupplemental.SupplementalAircraft">
    <kind>Helicopter</kind>
    <engineComponentKeys><li>EnginePort</li><li>EngineStarboard</li></engineComponentKeys>
    <mechanics>
      <li Class="VTOLSupplemental.MechanicSettings"><mechanic>VSF_GroundFire</mechanic><enabled>false</enabled></li>
    </mechanics>
  </li>
</modExtensions>
```

**Fixed-wing aircraft.** Use `VTOLSupplemental.FixedWing.VtolVehiclePawn` as the thing class, and give the def `VTOLSupplemental.FixedWing.FixedWingProperties` and `VTOLSupplemental.FixedWing.AircraftProperties`. The fixed-wing module's own mechanics read `VTOLSupplemental.FixedWing.Mechanics.AircraftMechanics`, which is added automatically when it is missing. Map-edge flight runs for every fixed-wing aircraft. The other ported fixed-wing features switch on when the def carries their extension or comp (section 6).

**Weapons and items.** Projectile, turret and item features hang on those defs: burst sweep and fragment reach on the shell def, bomb fragments on the bomb def, cook-off on the item def, and so on.

## 2. Takeover of older mods

Every mechanic is one `VTOLSupplemental.SupplementalMechanicDef` (`Defs/MechanicDefs`, `VSF_` names). When an older mod with its own copy of a mechanic is loaded beside the framework:

- **Patches stand down.** The mod's Harmony patch classes named in the mechanic's `takeover` list are unpatched, and its listed map and game components stop ticking.
- **Classes are swapped.** `TypeSwap` replaces the mod's comps, extensions, turrets, jobs, work givers, projectiles and place workers with the framework's classes of the same name, keeping their values. Saves load into the framework's classes.
- **Settings are imported.** `Importer` copies the mod's own extensions into the framework's, field by field.
- **Fallback.** If a takeover finds nothing, or the player switches it off, the mod keeps its own copy and the framework's copy stays off for that mod.

The A-10 & Su-25, Harrier and Prowler fly on their own copies of the flight code, so features tied to flight stay with them. The framework takes over only their weapon and Combat Extended patches. Jamming, EW pods, anti-radiation missiles, cluster bombs and bomb sprites are in the framework as standby options for jets that fly on its flight code. Those three jets keep running their own copies.

**Self-contained.** Every string, gizmo icon, propeller frame and flare texture, and every job, work giver, hediff and thought the framework's own code looks up, ships inside the framework (`VSF_` defs, `VSFR_`/`VSFE_`/`VSFW_` keys, `Textures/VSF/`). When the C-130 is loaded, its own spray tank and flare rack work givers stand aside for the framework's.

## 3. Mod settings

The page starts with the build number and the everyday settings. The mechanic switches are folded away under **Advanced**.

- **World range rings.** Shown or hidden.
- **Vehicle airlift width.** A choice of 2, 3, 4 or 5 cells (default 2; the older on/off "Wide vehicle airlift" loads as 3). The C-130 and C-295 take vehicles up to that width. Length and mass limits are unchanged, so the C-295 (4 long) stops at 4. Setting `vehicleBayWidth`.
- **Rescue hoist hot keys.** Lift and lower, unassigned by default; assigning a key already in use asks whether to share it, move it or cancel.
- **Stronger flares.** Off by default. When on, every flare dispenser of every loaded mod decoys guided missiles, pulls rockets and grenades, and covers the aircraft from turret, vehicle and mechanoid shots 20 points more often, never above 95%: decoy 80% to 95%, rockets 50% to 70%, cover 50% to 70% on helicopters and 60% to 80% on jets and transport aircraft. Setting `flareBoost`.
- **In-flight evasion for jets, transport aircraft and helicopters.** One slider for each group, from -40 to +40 points in steps of 5 (default 0). It moves the chance that a shot misses each aircraft of the group in flight, kept between 0% and 60%, and moves the cover while flares burn by the same points (up to 95%). Transport aircraft are the C-130 and C-295, helicopters every rotary-wing aircraft, and jets every other fixed-wing aircraft (the A-10, Su-25, Harrier and Prowler). A def can choose its group with `evasionGroup` on `AircraftProperties` or `AircraftMechanics` (section 6). Settings `jetEvasionShift`, `transportEvasionShift`, `heliEvasionShift`.
- **Advanced: mechanic switches.** Closed at first. One switch per mechanic decides whether older mods use the framework's copy. The switches are grouped as in section 5, each group folds on its own, and its header counts the switches that are off. Restart to apply.
- **Aircraft research.** Handled by the `VSF_NoVVEResearch` mechanic, so its switch turns it off.
- **Always on.** Ten mechanics have no switch: hit spread, stray hits, in-flight evasion, low-tech armour, self-damage guard, weapon credit, explosion hit cap, no thrown weapons at aircraft in flight, critical damage and crew seat rules.

## 4. Aircraft research

Without Vanilla Vehicles Expanded, the framework sets the cost, prerequisites, bench and place of each aircraft research project that a loaded mod uses, and puts them all on their own research tab, **Aircraft Industries** (`VSF_AircraftIndustries`). Helicopters sit in the top lane and fixed-wing aircraft in the lane below; empty places close up. Projects no loaded mod needs stay hidden, and the tab is removed when none is in use. With VVE there are no aircraft projects: everything unlocks from Aerial Vehicles.

| Research | Label | Cost | Prerequisites | Place on the tab |
|---|---|---|---|---|
| VSF_PoweredFlight | powered flight | 1000 | Biofuel Refining | Column 0, between the lanes. Leads to the first project of each lane. |
| VSF_LightHelicopters | light helicopters | 2000 | Microelectronics | Helicopter lane, first. Griffon. |
| VSF_TransportHelicopters | transport helicopters | 3000, hi-tech bench | Microelectronics (and Light Helicopters when both are used) | Helicopter lane, second. Chinook, Caracal. |
| Mongoose_Helicopters | combat helicopters | 3000, hi-tech bench | Fabrication, Autocannon Turret | Helicopter lane, third. |
| TA_LightTransportAircraft | light transport aircraft | 1500 | Microelectronics | Fixed-wing lane, first. |
| Hercules_TransportAircraft | transport aircraft | 2500 | Microelectronics (and Light Transport when both are used) | Fixed-wing lane, second. C-130, C-295. |
| Prowler_JetAircraft | jet aircraft | 4000, hi-tech bench | Fabrication, Autocannon Turret | Fixed-wing lane, third. |

Saves from older builds get Light Helicopters if Transport Helicopters was finished, and Powered Flight if any tab project was.

**Hooks:**
- **`VTOLSupplemental.AircraftResearchDef`** (`Defs/Research/VSF_AircraftResearch.xml`): one per project. Fields: research, order, label, description, baseCost, techLevel, prerequisites, prerequisitesWithVVE, requiredResearchBuilding, layout (`tab`; the older stack/side layout is still supported), tab, lane, column, root, chainAfter, foldWithVVE, retarget/retargetFrom.
- **`VTOLSupplemental.ResearchGateDef`**: gates buildings on "any one of" several projects. `VSF_Gate_Runway` covers beacons, take-off points and parking spots (Light Transport, Transport Aircraft or Jet Aircraft). `VSF_Gate_CargoNet` covers the cargo net (Light or Transport Helicopters). With VVE both need Aerial Vehicles. When no gating project is loaded, the parts are hidden.
- **A new aircraft** names one of these projects in its blueprint's research prerequisites, and the node appears.

## 5. Features by group

Each entry gives the mechanic's name, what it does, its scope (Helicopters, Jets or Both), where it came from, and which older mods' copies it takes over.

### Hits and armour

- **hit spread** (`VSF_HitSpread`). Hits land on the part under the shot (cockpit, engines, fuel), 40% spread. Scope: Both. Source: Transport Helicopters, A-10. Takes over: Transport Helicopters, Hind, Mongoose.
- **stray hits** (`VSF_StrayHits`). Misses that fly through the drawn airframe can hit it. Scope: Both. Source: Transport Helicopters, A-10. Takes over: Transport Helicopters, Hind, Mongoose.
- **in-flight evasion** (`VSF_InFlightEvasion`). Aircraft in flight dodge some shots: 40% jets, 20% helicopters, per-def override. The mod settings move them by aircraft group (jets, transport aircraft, helicopters), the flare cover with them. Scope: Both. Source: Fixed-Wing Framework 20h, Transport Helicopters. Takes over: Transport Helicopters, Hind, Mongoose.
- **low-tech armour** (`VSF_LowTechArmour`). Bows, melee weapons and fists bounce off. Scope: Both. Source: Transport Helicopters, A-10. Takes over: Transport Helicopters, Hind, Mongoose.
- **self-damage guard** (`VSF_SelfDamageGuard`). No harm from its own shrapnel or blasts in flight. Scope: Both. Source: Transport Helicopters. Takes over: Transport Helicopters, Hind, Mongoose.
- **weapon credit** (`VSF_WeaponCredit`). Wounds and the combat log name the gun, not the aircraft. Scope: Both. Source: Transport Helicopters, Mongoose. Takes over: Transport Helicopters, Hind, Mongoose.
- **explosion hit cap** (`VSF_ExplosionHitCap`). One explosion hits the airframe once. Scope: Both. Source: Transport Helicopters. Takes over: Transport Helicopters.
- **no thrown weapons at aircraft in flight** (`VSF_NoThrownWeaponsAtAircraftInFlight`). Grenades and molotovs can't target an airborne aircraft. Scope: Both. Source: Transport Helicopters. Takes over: Transport Helicopters.
- **critical damage** (`VSF_CriticalDamage`). A critical part (fuselage, cockpit) at zero wrecks the aircraft at once; in flight the crew are thrown clear and hurt, and the wreck explodes and burns. Scope: Helicopters. Source: Hind, Mongoose. Takes over: Hind, Mongoose.
- **crew seat rules** (`VSF_CrewSeatRules`). Pacifists are kept out of weapon seats by every route. Scope: Both. Source: Transport Helicopters, Hind. Takes over: Transport Helicopters, Hind.

### Combat Extended

- **CE collision box** (`VSF_CeCollisionBox`). Airframe-sized collision box instead of one cell. Scope: Both. Source: Transport Helicopters. Takes over: Transport Helicopters, Hind, Mongoose.
- **CE one outer part** (`VSF_CeOneOuterPart`). Every footprint cell has a component, so hits count. Scope: Both. Source: Transport Helicopters. Takes over: Transport Helicopters, Hind, Mongoose.
- **CE converging pods** (`VSF_CeConvergingPods`). Off-axis launch points aim at the target. Scope: Both. Source: Hind, Mongoose. Takes over: Hind, Mongoose.
- **CE shot height in flight** (`VSF_CeShotHeightInFlight`). Rounds are drawn from the airframe, not 10 cells up. Rocket pods aim at the ground at the target, so misses land beside it. Scope: Helicopters. Source: Mongoose. Takes over: Mongoose.
- **CE time fuze** (`VSF_CeTimeFuze`). Airburst rounds from turrets don't burst at the muzzle. Scope: Both. Source: Hind. Takes over: Hind.
- **CE one flee a tick** (`VSF_CeOneFleeATick`). Cannon bursts no longer spam flee jobs. Scope: Both. Source: Transport Helicopters, A-10. Takes over: Transport Helicopters, Hind, Mongoose.
- **CE bomb damage and fragments** (`VSF_CeBombDamageAndFragments`). Framework heavy bombs with BombFragmentsExtension throw CE fragments from their burst (Mk 82 class: 700 damage, 70 MPa, 60/120 fragments), capped by maxRange. The jets' own bombs keep their own copy. Scope: Both. Source: A-10 zzzzd.
- **CE ammo loop fix** (`VSF_CeAmmoLoopFix`). Rearming with two ammo kinds no longer loops. Scope: Both. Source: A-10 zzzw, Mongoose.
- **CE shared ammo defs** (`VSF_CeSharedAmmoDefs`). 57 mm rocket set (AP, impact, penetrator), its category, research and descriptions: byte-identical copies in CE/, so older mods' copies and the framework's load as one. Scope: Both. Source: Mongoose, Hind.
- **CE real-name labels** (`VSF_CeRealNameLabels`). CE real names refreshed on saved turrets. Scope: Both. Source: A-10, Transport Helicopters. Takes over: Hind, Mongoose.
- **stored munition cook-off** (`VSF_StoredMunitionCookOff`). Stored bombs and missiles cook off when set alight or badly hit (CompProperties_StoredMunitionCookOff); older mods' own cook-off comps are swapped for it. Scope: Both. Source: A-10, Hind, Mongoose.
- **CE hunker fix** (`VSF_CeHunkerFix`). Under CE, a pawn whose suppression has run out stops hunkering instead of hunkering without suppression. Scope: Both. Source: A-10 & Su-25, Harrier (9 Dec.). Takes over: A-10 & Su-25, Harrier.
- **CE over-penetration floor** (`VSF_CeOverpenetrationFloor`). Under CE, over-penetrating hits on the parts an OverpenetrationFloorExtension lists keep at least floor armour efficiency, so a hit that passes clean through still does real damage. Scope: Both. Source: Hind 08b, Mongoose, A-10 & Su-25, Harrier. Takes over: Mongoose, Hind, A-10 & Su-25, Harrier.
- **CE fragment reach cap** (`VSF_CeFragmentReach`). Under CE, fragments from a projectile with FragmentReachExtension land no further than maxRange cells from the burst (twice the blast). The jets' own bomb caps are kept. Scope: Both. Source: A-10 & Su-25, Harrier (8 Dec.). Takes over: A-10 & Su-25, Harrier.
- **haulable heavy bombs** (`VSF_BombWeights`). Under Combat Extended, the Mk. 82 (33 kg) and FAB-250 (36 kg) weigh about 0.145 of their real weight, the same scale as the cluster bombs, and the Harrier's Mk. 84s weigh 80 kg, instead of their full weight, which made them impossible to haul. Covers the shared bombs and the A-10, Su-25 and Harrier's own items. Takes effect after a restart. Scope: Jets. Source: Framework.

### Damage and going down

- **engine damage** (`VSF_EngineDamage`). One engine out is slower; all out forces a landing and the aircraft can't be started; smoke and flames from damaged engines. Scope: Both. Source: Transport Helicopters, Hind. Takes over: Transport Helicopters, Hind, Mongoose.
- **fuselage damage effects** (`VSF_FuselageDamageEffects`). Smoke, sparks, flames and a wobble as the fuselage weakens. Scope: Both. Source: Hind, Mongoose. Takes over: Hind, Mongoose.
- **attached flame** (`VSF_AttachedFlame`). Fire drawn on the airframe so it doesn't flicker in flight. Scope: Both. Source: Hind, Transport Helicopters.
- **cook-off** (`VSF_CookOff`). A burning airframe below 10% explodes; the crew are thrown clear. Scope: Both. Source: Transport Helicopters. Takes over: Transport Helicopters, Hind, Mongoose.
- **pilot loss** (`VSF_PilotLoss`). Pilot killed or downed in flight: the aircraft crash-lands, or (pilotLossFallTicks, the Hind, Mongoose and A-10 rule) lurches on trailing smoke, then crashes and explodes. Scope: Both. Source: Transport Helicopters, A-10. Takes over: Transport Helicopters, Hind, Mongoose.
- **helicopter crash landing** (`VSF_HelicopterCrashLanding`). Glide, slide or sink, then 20-30% damage to every part; a crash with nowhere to stop is wrecked. Scope: Helicopters. Source: Transport Helicopters, Hind, Mongoose. Takes over: Transport Helicopters, Hind, Mongoose.
- **jet crash landing** (`VSF_JetCrashLanding`). Crash-land on low power, engines-out crash, belly slide, dust. Scope: Jets. Source: A-10 zzzv.
- **rough landing damage** (`VSF_RoughLandingDamage`). Rough touchdowns and trees in the rollout hurt. Scope: Jets. Source: A-10.
- **wreck fire** (`VSF_WreckFire`). The wreck is set alight however it was destroyed. Scope: Both. Source: Hind. Takes over: Hind.
- **ground fire** (`VSF_GroundFire`). Aircraft can catch fire on the ground. Scope: Both. Source: Transport Helicopters. Takes over: Transport Helicopters.
- **take-off block** (`VSF_TakeOffBlock`). No take-off with every engine or the cockpit wrecked, or too little engine power, until repaired. Scope: Both. Source: Transport Helicopters. Takes over: Transport Helicopters.
- **no flight without cockpit** (`VSF_NoFlightWithoutCockpit`). A destroyed cockpit grounds the aircraft. Scope: Both. Source: Transport Helicopters. Takes over: Transport Helicopters.
- **armour fuel penalty** (`VSF_ArmourFuelPenalty`). Armour upgrades burn more fuel. Scope: Both. Source: Transport Helicopters, A-10. Takes over: Transport Helicopters.
- **ejection seats** (`VSF_EjectionSeats`). Opt-in (EjectionSeatsExtension on the vehicle def). In flight only: the seats fire on their own when the aircraft is destroyed or goes down with its pilot lost, or by hand with the Eject button, after which it goes down. The blades are blown off first; the crew land a few cells away, downed for a while and lightly hurt. Scope: Both. Source: Ka-52.

### Ground loading and rearm

- **ground rearm** (`VSF_GroundRearm`). Colonists carry ammunition from storage to the landed aircraft. Scope: Both. Source: Hind, Mongoose, framework rearm job. Takes over: Hind, Mongoose.
- **ammo menu and default ammo** (`VSF_AmmoMenuAndDefaultAmmo`). Pick what the ground crew loads; new turrets start with a chosen type. Scope: Both. Source: Hind, Mongoose, A-10. Takes over: Hind, Mongoose.
- **multi-material rounds** (`VSF_MultiMaterialRounds`). A round costs steel plus chemfuel or components. Scope: Both. Source: A-10, Harrier, Prowler.
- **hidden load buttons** (`VSF_HiddenLoadButtons`). Hide "Load cargo" and "Load pawn" where unwanted. Scope: Both. Source: Hind. Takes over: Hind, Mongoose.
- **one dev rearm button** (`VSF_OneDevRearmButton`). One dev rearm and dev reload, no per-turret "Full Refill". Scope: Both. Source: Hind, Transport Helicopters. Takes over: Transport Helicopters, Hind, Mongoose.
- **flare dispensers** (`VSF_FlareDispensers`). Self-Protection Suite flares, loading, and evasion while they fall. Scope: Both. Source: Transport Helicopters. Takes over: Transport Helicopters, Hind, Mongoose, A-10 & Su-25, Prowler, C-130 & C-295.
- **boarding and seat order** (`VSF_BoardingAndSeatOrder`). Group boarding seats the pilot first, then gunners, then the co-pilot. Scope: Both. Source: Hind, Transport Helicopters. Takes over: Transport Helicopters, Hind, Mongoose.
- **role removal** (`VSF_RoleRemoval`). Seats removed by an upgrade unseat their pawns cleanly. Scope: Both. Source: Transport Helicopters. Takes over: Transport Helicopters.

### Turrets and weapons

- **burst persists** (`VSF_BurstPersists`). A burst finishes on the cell if its target dies. Scope: Both. Source: Hind. Takes over: Hind, Mongoose.
- **steering priority** (`VSF_SteeringPriority`). Chosen turrets steer the airframe first. Scope: Helicopters. Source: Hind. Takes over: Hind, Mongoose.
- **hover targets** (`VSF_HoverTargets`). Combat hover finds targets for wide-arc turrets. Scope: Helicopters. Source: Hind. Takes over: Hind.
- **turret facing** (`VSF_TurretFacing`). Upgrade-fitted turrets start facing the nose. Scope: Both. Source: Hind. Takes over: Hind.
- **air targets and automatic flares** (`VSF_AirTargetsAndAutomaticFlares`). Turrets attack aircraft in flight; one flares button. Scope: Helicopters. Source: Hind 30l. Takes over: Hind, Mongoose.
- **airborne roof** (`VSF_AirborneRoof`). Weapons fire from over a roof. Scope: Both. Source: Transport Helicopters. Takes over: Transport Helicopters.
- **smoking rockets** (`VSF_SmokingRockets`). Smoke trail, flare and flash on rockets. Scope: Both. Source: Transport Helicopters. Takes over: Hind, Mongoose.
- **guided missile** (`VSF_GuidedMissile`). Generic guided missile projectile with a direct hit and a warhead. Scope: Both. Source: Hind. Takes over: Hind, Mongoose.
- **beam-riding missile** (`VSF_BeamRiding`). Opt-in (Projectile_BeamRidingMissile with a BeamRidingExtension). A guided missile that homes only while the gunner holds the beam: in the seat and conscious, the target in sight, the launcher not switched to another target. Once the beam is lost it flies straight on and lands wide. Scope: Both. Source: Ka-52.
- **pylon stores** (`VSF_PylonStores`). Opt-in (PylonStoresTurret with a PylonStoresExtension on its turret def). Missile racks and rocket pods drawn as one texture under the airframe at its heading, swapped with the turrets an upgrade fits. Racks with a firing order and staged textures show each missile leaving: every drawn slot has its own launch point and goes from the rack when its missile fires. Scope: Both. Source: Ka-52.
- **dual-feed gun** (`VSF_DualFeed`). Opt-in (DualFeedTurret with a DualFeedExtension on its turret def). Each fire mode fires its own round (armour-piercing or high-explosive). Without Combat Extended; under CE the ammo menu picks the round. Scope: Both. Source: Ka-52.
- **cluster bomb** (`VSF_ClusterBomb`). Standby option for jets on the framework's flight code: a bomb def with thingClass VTOLSupplemental.Weapons.Projectile_ClusterBomb and a ClusterBombExtension opens where it would burst and scatters its bomblets over an oval down its line of flight; the run preview follows the oval. The A-10 & Su-25 keep their own copy. Scope: Both. Source: A-10.
- **door gun turret** (`VSF_DoorGunTurret`). Side gun drawn behind the door frame, shown through the window. Scope: Helicopters. Source: Transport Helicopters. Takes over: Transport Helicopters.
- **burst pause on gizmo** (`VSF_BurstPauseOnGizmo`). The turret button shows the pause between bursts. Scope: Both. Source: Hind. Takes over: Hind, Mongoose.
- **turret queue save fix** (`VSF_TurretQueueSaveFix`). Saving no longer fails on a queued turret target. Scope: Both. Source: Transport Helicopters. Takes over: Transport Helicopters.
- **no auto targeting** (`VSF_NoAutoTargeting`). Turret kinds that never auto-target. Scope: Both. Source: Transport Helicopters. Takes over: Transport Helicopters.
- **Longbow multi-target** (`VSF_LongbowRipple`). Opt-in (LongbowRippleExtension on a guided-missile turret def). In the multi-target fire mode the gunner picks one target; the radar adds up to a few more hostiles close to it and the burst sends one fire-and-forget missile at each in turn. When the gunner picks the first target by hand, the game pauses for the gunner to pick a target for each other missile. Scope: Both. Source: AH-64.
- **helicopter air-to-air missiles** (`VSF_HeliAirToAir`). Opt-in (AirToAirTurretExtension on a turret def, AirToAirMissileExtension on its guided missile). The turret takes only enemy aircraft in flight as targets, by hand or by auto-targeting. A hit knocks out one of the aircraft's engines whatever its armour, then the strike and air burst of any missile fired at an aircraft; a missile whose aircraft has landed, fallen or been lost to a flare bursts harmlessly in the air, so nothing on the ground is hit. 05w: the AH-1W's Sidewinders. Scope: Both. Source: AH-1W.
- **targeting display** (`VSF_TargetingDisplay`). Opt-in (TargetingDisplayExtension on a turret def). A-10 style target marks for helicopter guns, rocket pods and guided missiles: the weapon's arc or range rings and the turn to face the target while picking one, then the line of fire, spread or scatter, the burst's walk or one pip per rocket, numbered missile paths and lock brackets. Also given to the Hind's and Mongoose's weapons when those mods are loaded (Patches/VSF_TargetingDisplay.xml). On aircraft in flight only the line of fire or missile paths are added; the air-target marks stay as they are. 04r: every line starts at the aircraft's sight (TargetingSightExtension on the vehicle def), missile numbers sit only under the targets, and the locked marks show only for targets the player picked. Scope: Both. Source: AH-64.
- **fire mode button** (`VSF_FireModeButton`). Opt-in (FireModeButtonExtension on a turret def). A button of its own that switches the weapon between its fire modes and shows the mode it is in. Scope: Both. Source: AH-64.
- **fire from above** (`VSF_FireFromAbove`). The player's aircraft in flight (helicopters, and fixed-wing aircraft with turrets such as the C-130) aim and fire down over walls: a target needs no line of sight along the ground, only to be outside the fog and not under a mountain or other thick roof. Every round comes down like a mortar shell: it passes over walls on the way, brings down the constructed roof of the cell it lands in and hits what is below; a wall right beside the target, on the aircraft's side, still takes a quarter of the rounds. Auto-targeting also takes enemies under constructed roofs, except inside the home area, where a roofed target has to be picked by hand; there a roof falls in only over or right beside a roofed target the round was fired at, and a stray round, a miss or a burst's walk that comes down on any other roof stops on it. Raiders' aircraft are unchanged. Combat Extended: rounds pass through constructed roofs and over buildings, and the roof of the cell they hit comes down. 06l. Scope: Both. Source: Supplemental Framework.
- **half damage to corpses** (`VSF_CorpseDamage`). Every hit an aircraft with CorpseDamageExtension is the instigator of (cannon, bombs and blasts, cluster bomblets, rockets, CE fragments) deals factor (0.5) of its damage to corpses. Same aircraft as before: the A-10, Su-25 and Harrier. Scope: Both. Source: A-10 & Su-25, Harrier (17 Dec.). Takes over: A-10 & Su-25, Harrier.
- **burst sweep** (`VSF_BurstSweep`). Vanilla only: a shell def with BurstSweepExtension walks its aim point by sweepCells through each burst, side to side or along the line of fire. Same guns as before: the Mongoose 20 mm and the Hind 30 mm. 04r: under Combat Extended a BurstSweepExtension on the turret def walks the burst the same way (each shot aimed at its own cell); the Attack Helicopters cannons use it. Scope: Helicopters. Source: Mongoose, Hind (17 Dec.). Takes over: Mongoose, Hind.
- **shared Mk. 82 bombs** (`VSF_SharedMk82`). Under Combat Extended, one Mk. 82 HE item (the framework's) loads on every aircraft that carries Mk. 82s: the A-10 and the Harrier no longer need their own. Old bombs in stock, inventories and magazines turn into it, and the old recipes are hidden. Without CE they load steel and share already. Scope: Jets. Source: A-10 & Su-25, Harrier.
- **shared FAB-250 bombs** (`VSF_SharedFAB250`). Under Combat Extended, one FAB-250 item (the framework's) loads on every aircraft that carries FAB-250s: the Su-25 and the Tu-16. Old Su-25 bombs in stock, inventories and magazines turn into it, and the old recipe is hidden. Without CE they load steel and share already. Scope: Jets. Source: A-10 & Su-25, Strategic Bombers.
- **gas counts as an attack** (`VSF_GasAttacks`). Chlorine or phosgene oxime reaching another faction's people counts as an attack by the aircraft that used it, as any other harm does: neutral and friendly factions turn hostile and groups react. Covers the sprayer (the C-130 and C-295 with VSF loaded) and the Harrier's chlorine Mk 84 bombs. Scope: Both. Source: Framework; Harrier chlorine Mk 84.

### Upgrade tree

- **replace-turret upgrade** (`VSF_ReplaceTurretUpgrade`). Replaces an earlier node's turret and restores it on refund. Scope: Both. Source: Hind. Takes over: Hind, Mongoose.
- **either/or lines and fitted mark** (`VSF_EitherOrLinesAndFittedMark`). The upgrades tab shows choices and what is fitted. Scope: Both. Source: Transport Helicopters. Takes over: Transport Helicopters, Hind, Mongoose.
- **standard loadout** (`VSF_StandardLoadout`). Reads fitted upgrades for the standard loadout. Scope: Both. Source: Transport Helicopters. Takes over: Transport Helicopters.
- **research needed line** (`VSF_ResearchNeededLine`). On an upgrade tree with ResearchNeededLineExtension, each node with research of its own ends with "Research needed: ...". Same tree as before: the Harrier. Scope: Both. Source: Harrier.
- **paint schemes** (`VSF_PaintSchemes`). Rotors, turrets and pods follow the fitted paint. Scope: Both. Source: Hind, Mongoose, Transport Helicopters. Takes over: Transport Helicopters.
- **armour upgrade** (`VSF_ArmourUpgrade`). Generic armour upgrade node. Scope: Both. Source: Transport Helicopters.

### Transport components

- **rescue hoist** (`VSF_RescueHoist`). Winch pawns and items up, or lower them down, while hovering. Scope: Helicopters. Source: Transport Helicopters. Takes over: Transport Helicopters.
- **cargo net sling** (`VSF_CargoNetSling`). A stockpile net the helicopter hooks and carries. Scope: Helicopters. Source: Transport Helicopters.
- **fast rope** (`VSF_FastRope`). Passengers slide down while it hovers. Scope: Helicopters. Source: Transport Helicopters. Takes over: Transport Helicopters.
- **searchlight** (`VSF_Searchlight`). Steerable searchlight turret, on automatically with auto targeting. Scope: Both. Source: Transport Helicopters. Takes over: Transport Helicopters.
- **nose optics** (`VSF_NoseOptics`). Optics turret follows the searchlight or cursor. Scope: Both. Source: Transport Helicopters. Takes over: Transport Helicopters.
- **target designator** (`VSF_TargetDesignator`). With Combat Extended, the co-pilot lases a target from the air and marks it for artillery, on this map or from another. Scope: Both. Source: Transport Helicopters. Takes over: Transport Helicopters.
- **flight medics** (`VSF_FlightMedics`). Medic seats tend the wounded in flight. Scope: Both. Source: Transport Helicopters. Takes over: Transport Helicopters.
- **rear ramp** (`VSF_RearRamp`). Ramp lowered only on the ground with the engines off. Scope: Both. Source: Transport Helicopters. Takes over: Transport Helicopters.

### Effects and UI

- **rotor wash** (`VSF_RotorWash`). A steady downwash under a helicopter whenever its rotor turns, strongest on take-off and landing: dust, grit, snow, spray or mud by terrain. Replaces the take-off and landing dust where a def sets rotorWashIntensity. Scope: Helicopters. Source: Hind, Mongoose, Transport Helicopters. Takes over: Hind, Mongoose, Transport Helicopters.
- **take-off and landing dust** (`VSF_TakeoffDust`). Dust, grit, snow or spray thrown up under the aircraft as it takes off and lands, by terrain and weather. Scope: Both. Source: Fixed-Wing Framework, Transport Helicopters. Takes over: Transport Helicopters, Hind, Mongoose.
- **rotor sweep blur** (`VSF_RotorSweepBlur`). Blade-sweep rotor blur. Scope: Helicopters. Source: Transport Helicopters. Takes over: Transport Helicopters.
- **stopped rotors in UI** (`VSF_StoppedRotorsInUI`). Rotors drawn still on buttons and menus. Scope: Helicopters. Source: Transport Helicopters. Takes over: Transport Helicopters.
- **engine effects** (`VSF_EngineEffects`). Nozzle flame, glow levels and heat shimmer. Scope: Both. Source: A-10, Transport Helicopters. Takes over: Transport Helicopters.
- **crash dust** (`VSF_CrashDust`). Dust, sparks and shake on crashes and rough touchdowns. Scope: Both. Source: Transport Helicopters, A-10. Takes over: Transport Helicopters, Hind, Mongoose.
- **UI icons** (`VSF_UIIcons`). Tight build-menu icon; button pictures swapped by path. Scope: Both. Source: Hind, Transport Helicopters. Takes over: Transport Helicopters, Hind, Mongoose.
- **dev flight readout toggle** (`VSF_DevFlightReadoutToggle`). VTOL Vehicle's god-mode readout stays off unless toggled. Scope: Both. Source: Transport Helicopters. Takes over: Transport Helicopters, Hind, Mongoose.
- **crew report fix** (`VSF_CrewReportFix`). No "inspectible despawned pawn" errors for crew. Scope: Both. Source: Transport Helicopters. Takes over: Transport Helicopters, Hind, Mongoose.
- **flight report** (`VSF_FlightReport`). The info box says where it is bound; no "Ready for launch" in flight. Scope: Both. Source: A-10. Takes over: Transport Helicopters.
- **vehicle job counter** (`VSF_VehicleJobCounter`). No false "10 jobs in one tick" alarm. Scope: Both. Source: Hind. Takes over: Hind.
- **flee null guard** (`VSF_FleeNullGuard`). Guard for a vanilla null in flee searches. Scope: Both. Source: Transport Helicopters. Takes over: Transport Helicopters.

### Fixed-wing module

- **fixed-wing flight core** (`VSF_FixedWingFlightCore`). Fixed-wing take-off, flight, landing and taxi, with the 1.7 fixes. Scope: Jets. Source: Fixed-Wing Framework 20h.
- **runways and beacons** (`VSF_RunwaysAndBeacons`). Runways from four beacons, beacon research and colour. Scope: Jets. Source: Fixed-Wing Framework 20h.
- **shared airfield** (`VSF_SharedAirfield`). One neutral parking spot, take-off point and beacon set. Scope: Jets. Source: A-10 zzzzc.
- **runway markings and pad clearing** (`VSF_RunwayMarkingsAndPadClearing`). Numbered pads, 5/7/9-wide take-off points, plants kept off pads. Scope: Jets. Source: Harrier 19w.
- **short rollout and rough-field gear** (`VSF_ShortRolloutAndRoughFieldGear`). Brake within landingRolloutCells of touchdown; with the upgrade node named in roughFieldGearNode fitted, runways on dry natural ground (not marsh, mud or water). Opt in through FixedWingProperties. Scope: Jets. Source: Prowler, Su-25.
- **strafing** (`VSF_Strafing`). Targeted strafe, line-up timing, re-aim and lead on movers, drag runs. Scope: Jets. Source: A-10 zzzzk, Harrier 26l.
- **run preview** (`VSF_RunPreview`). Strike zone, reticles and chevrons. Scope: Jets. Source: A-10.
- **bombing** (`VSF_Bombing`). Bomb runs on the real load, heavy bomb projectile, dive bombing. Scope: Jets. Source: A-10, Fixed-Wing Framework.
- **rocket passes** (`VSF_RocketPasses`). N rockets a pass instead of the whole rack. Scope: Jets. Source: Harrier.
- **free-heading missile runs** (`VSF_FreeHeadingMissileRuns`) **(listed, not ported)**. Missile runs on any heading. Scope: Jets. Source: A-10.
- **air-to-air** (`VSF_AirToAir`) **(listed, not ported)**. Gun passes on aircraft; AAM reach over roofs and fog. Scope: Jets. Source: Harrier, A-10.
- **sorties and world flight** (`VSF_SortiesAndWorldFlight`). Sorties and raids on the world map, sortie fuel fix. Scope: Jets. Source: Fixed-Wing Framework, A-10.
- **return to base** (`VSF_ReturnToBase`). Home when munitions are spent or fuel runs low. Scope: Jets. Source: Harrier.
- **vertical landing** (`VSF_VerticalLanding`). Hover-capable jets slow to a hover and land on any spot. Scope: Jets. Source: Harrier.
- **bomb sprites** (`VSF_BombSprites`). Standby option for jets on the framework's flight code: with a BombSpritesExtension on the vehicle def, the body sprite follows a rack's loaded count (retexture prefix + One to Ten). The A-10, Su-25 and Harrier keep their own copies. Scope: Jets. Source: Harrier.
- **prop wash and short messages** (`VSF_PropWashAndShortMessages`). Downwash flecks; shorter framework messages. Scope: Jets. Source: Fixed-Wing Framework, Harrier.
- **float wake and ripples** (`VSF_FloatWake`). Aircraft on floats (FloatWakeExtension) disturb the water: ripple rings while afloat, a V wake and foam behind the floats while taxiing, white water thrown off the floats on the take-off run and the landing rollout, and a splash on touching down on water. Scope: Jets. Source: Twin Otter & Caravan.
- **map-edge flight** (`VSF_MapEdgeFlight`). Every fixed-wing aircraft on the framework bends its heading away from a map edge it can't turn short of, slides an off-map landing join point back onto the map, and flies a move order straight to its cell before starting the orbit. FixedWingEdgeExtension.flightMargin lets an aircraft fly closer to the edge (the C-130: 1 cell). Scope: Jets. Source: C-130 & C-295, Twin Otter & Caravan. Takes over: C-130 & C-295, Twin Otter & Caravan.
- **lighting over mountains** (`VSF_AirLighting`). With AirLightingExtension an airborne aircraft is lit evenly by the sky over roofs and fog instead of darkening patch by patch, its guns follow, and its shadow fades with the open sky under it instead of blinking. Scope: Jets. Source: C-130 & C-295, Twin Otter & Caravan. Takes over: C-130 & C-295, Twin Otter & Caravan.
- **wing clearance on narrow runways** (`VSF_WingClearance`). With WingClearanceExtension the runway only needs to be fuselage-wide; the wing zone beside it must be clear of tall things, outlined on the runway preview and shown red where blocked. Scope: Jets. Source: C-130 & C-295, Twin Otter & Caravan. Takes over: C-130 & C-295, Twin Otter & Caravan.
- **crash-landing fires** (`VSF_CrashFires`). With CrashFireExtension a crash landing starts 1-2 real fires on the airframe that burn the part under them until put out (the framework already takes 20-30% off every part). Scope: Jets. Source: C-130 & C-295, Twin Otter & Caravan. Takes over: C-130 & C-295, Twin Otter & Caravan.
- **spinning propellers** (`VSF_Propellers`). With PropellerExtension edge-on propellers are drawn from the framework's rotor spin: crisp at spin-up, blurred at speed, one steady band near full spin. Scope: Jets. Source: C-130 & C-295, Twin Otter & Caravan. Takes over: C-130 & C-295, Twin Otter & Caravan.
- **fixed-wing flare evasion** (`VSF_FixedWingFlareEvasion`). While a fixed-wing aircraft's flares are in the air, shots from turrets, vehicles and mechanoids miss it with the flares' evasionWithFlares in all (the in-flight evasion is rolled first). Scope: Jets. Source: C-130 & C-295. Takes over: C-130 & C-295.
- **landing roll profile** (`VSF_LandingRoll`). With LandingRollExtension the aircraft holds most of its speed after touchdown, then brakes firmly over the last part of the roll, stopping on the same spot with no slow creep. Scope: Jets. Source: C-130 & C-295. Takes over: C-130 & C-295.
- **fixed-wing role conversions** (`VSF_FixedWingRoles`). Airdrop of cargo, pawns and vehicles with parachutes or free fall (and prisoner drops), the gunship orbit and its guns, the crop sprayer (Agent Orange, retardant, gas, and the pollution it leaves), the vehicle bay, Search and Rescue searchlight, illumination and disruptor flares, Anomaly sensors, settlement visits, cargo loading, safe disembark, build-terrain checks, the either-or upgrade tab and the dev buttons. Any aircraft whose def carries their comps or extensions gets them; the C-130 and C-295 are taken over with their own numbers. Scope: Jets. Source: C-130 & C-295 18a. Takes over: C-130 & C-295.
- **jamming, EW pods and anti-radiation missiles** (`VSF_ElectronicWarfare`). Standby option for jets on the framework's flight code (ElectronicWarfareExtension and CompProperties_ElectronicWarfare on the vehicle def): "Jam area" circles a cell and silences turrets, shields and flickers power inside the field; under CE the field depends on the EW pods loaded; anti-radiation missiles (Projectile_AntiRadiationMissile) home on turrets, built from parts loaded aboard. The Prowler keeps its own copy. Scope: Jets. Source: EA-6B Prowler 18a.
- **strafe over walls** (`VSF_StrafeOverWalls`). With StrafeOverWallsExtension, cannon run shells from an airborne fixed-wing aircraft pass over walls and buildings in flight; a wall right in front of the target still gives coverChance (0.25) cover. Opt-in for framework fixed-wing aircraft; the A-10, Su-25 and Harrier fly their own flight code and keep their own copy. Scope: Jets. Source: A-10 & Su-25, Harrier.

### Shared defs

- **aircraft research** (`VSF_NoVVEResearch`). Aircraft research nodes: the framework sets their cost, prerequisites and text (Defs/Research). Light Helicopters and Transport Helicopters stand on Microelectronics, Light Transport and Transport Aircraft hang below it (without VVE the light node comes first when both are in use); Jet Aircraft and Combat Helicopters sit right of Archogenetics and Recon Armour. Only nodes a loaded mod uses appear. Runway parts need any one of Light Transport, Transport or Jet Aircraft, the cargo net Transport Helicopters (with VVE, Aerial Vehicles); with none loaded they are hidden. Scope: Both. Source: Mongoose, Prowler, C-130, Transport Aircraft.
- **keyed text and textures** (`VSF_KeyedTextAndTextures`). Strings, gizmo pictures, markings, propeller and flare art, and the jobs, work givers, hediffs and thoughts the mechanics use all ship inside VSF, so no feature depends on an aircraft mod's files. Scope: Both. Source: All.

### Mod compatibility

- **RimThunder: active protection ignores bombs and rounds** (`VSF_RimThunderAps`). With RimThunder, tank active protection no longer shoots down bombs, bomblets, shells or gun rounds fired by our aircraft. Rockets and missiles can still be intercepted. Scope: Both. Source: RimThunder.
- **RimThunder: cargo trucks refuse aircraft** (`VSF_RimThunderCargo`). With RimThunder, its cargo trucks won't load our helicopters or planes, whatever their size. Scope: Both. Source: RimThunder.
- **RimThunder: no towing tractors in the vehicle bay** (`VSF_RimThunderTowing`). With RimThunder, a tractor towing a trailer can't be loaded into the C-130 or C-295 vehicle bay; unhitch the trailer first. A tractor or a trailer on its own loads like any vehicle. Scope: Both. Source: RimThunder.
- **RimThunder / Engine Industries: engines in build costs** (`VSF_EngineParts`). When RimThunder or Engine Industries is loaded, the Harrier takes 1 turbine engine; the Prowler, Hind, Chinook, Caracal and Griffon 2 turbojets each; the C-130 4 turbojets and the C-295 2. Also takes over the A-10 (2 turbine engines), Su-25 and Mongoose (2 turbojets each), whose own patches lowered the rest of the cost: those reductions are put back. The engines replace VVE's engine blocks; the rest of each cost is unchanged. Engines are assembled at a machining table. Takes effect after a restart. Scope: Both. Source: RimThunder; A-10 & Su-25, Mongoose Compat patches.
- **RimThunder: fuel tanks, transmissions and tyres in build costs** (`VSF_RimThunderParts`). With RimThunder and without VVE, aircraft also take RimThunder's fuel tanks, transmissions and tyres, in the numbers they take of VVE's fuel tanks, transmissions and wheels when VVE is loaded. The rest of each cost is unchanged. Takes effect after a restart. Scope: Both. Source: RimThunder.

### Build costs

- **more steel for combat aircraft** (`VSF_SteelCosts`). The A-10, Su-25, Harrier, Hind and Mongoose take 20% more steel to build (rounded to the nearest 5), with or without VVE and after any RimThunder or Engine Industries engine swap. Takes effect after a restart. Scope: Both. Source: Framework.
- **build cost balance** (`VSF_CostBalance`). The Mongoose takes 4 advanced components and the Hind 6, with or without VVE. With VVE, the Harrier takes 700 steel and a light set of car parts (2 wiring, 2 alternators, 1 battery, 1 exhaust, 2 fuel tanks, 2 suspension, 3 wheels) like the other jets. Takes effect after a restart. Scope: Both. Source: Framework.

## 6. Hooks: def extensions and comps

Each hook's full class name goes in a `Class="..."` attribute. A field left out keeps the default shown. Fields with no default shown are empty or zero unless filled.

### Core

#### `VTOLSupplemental.AircraftResearchDef`

Kind: def type. File: `Source/VTOLSupplemental/Core/AircraftResearch.cs`.

| Field | Type | Default | Notes |
|---|---|---|---|
| research | `string` |  | Def name of the research project this entry dictates. |
| order | `int` |  | Place in its column: counted up from the stack's anchor, or down the side column. |
| layout | `string` | `"stack"` | "stack": same column as stackOn, above it. "side": a column right of rightOf, level with levelWith. "tab": on its own research tab (tab), in lane (0 = top) at column (left to right; empty spots close up). |
| tab | `string` | `"VSF_AircraftIndustries"` |  |
| lane | `int` |  |  |
| column | `int` |  |  |
| stackOn | `string` | `"MicroelectronicsBasics"` |  |
| below | `bool` |  | Stack downward under stackOn instead of upward over it. |
| chainAfter | `string` |  | Without VVE: when this project is in use too, it becomes the only prerequisite (a chain). |
| foldWithVVE | `string` |  | With VVE: everything that needs this project needs this one instead (the node folds into it). |
| rightOf | `List<string>` |  |  |
| levelWith | `string` |  |  |
| retarget | `List<string>` |  | Buildables whose prerequisite retargetFrom is swapped for this project (split of a shared project). |
| retargetFrom | `string` |  |  |
| baseCost | `float` | `-1f` |  |
| techLevel | `TechLevel` | `TechLevel.Undefined` |  |
| prerequisites | `List<string>` |  |  |
| prerequisitesWithVVE | `List<string>` |  | Used when Vanilla Vehicles Expanded's Aerial Vehicles exists; null keeps the mod's own. |
| requiredResearchBuilding | `string` |  |  |
| root | `bool` |  | 05f, layout "tab": the tab's first project. It becomes a prerequisite of every project in use on the tab that has no other project of the tab before it, sits left of them between the lanes, and is in use while any of them is. lane and column are ignored. |

#### `VTOLSupplemental.ResearchGateDef`

Kind: def type. File: `Source/VTOLSupplemental/Core/AircraftResearch.cs`.

Things unlocked by any one of several aircraft research projects (or VVE's Aerial Vehicles).

| Field | Type | Default | Notes |
|---|---|---|---|
| things | `List<string>` | `new List<string>()` |  |
| anyOf | `List<string>` | `new List<string>()` |  |
| withVVE | `string` |  |  |

#### `VTOLSupplemental.SupplementalAircraft`

Kind: def extension. File: `Source/VTOLSupplemental/Core/SupplementalAircraft.cs`.

| Field | Type | Default | Notes |
|---|---|---|---|
| kind | `AircraftKind` | `AircraftKind.Helicopter` |  |
| mechanics | `List<MechanicSettings>` | `new List<MechanicSettings>()` |  |
| takenOverFrom | `string` |  | packageId of the older mod this def came from, set by the takeover patches; empty for new mods. |

#### `VTOLSupplemental.SupplementalMechanicDef`

Kind: def type. File: `Source/VTOLSupplemental/Core/SupplementalMechanicDef.cs`.

| Field | Type | Default | Notes |
|---|---|---|---|
| group | `string` |  |  |
| scope | `MechanicScope` | `MechanicScope.Both` |  |
| source | `string` |  | Where the framework's copy comes from (newest source), for the settings page. |
| ported | `bool` |  |  |
| alwaysOn | `bool` |  | 03x (on request): always on, with no switch in the mod settings (the Hits and armour group). |
| takeover | `List<TakeoverTarget>` | `new List<TakeoverTarget>()` |  |

#### `VTOLSupplemental.CompProperties_VsfAntiAirCE`

Kind: comp. File: `Source/VTOLSupplemental/Core/VfeSecurityAntiAir.cs`.

| Field | Type | Default | Notes |
|---|---|---|---|
| interval | `int` | `5` |  |
| fallbackRange | `float` | `86f` |  |

### Shared aircraft mechanics (helicopters and jets)

#### `VTOLSupplemental.Mechanics.AircraftMechanics`

Kind: def extension. File: `Source/VTOLSupplemental/Mechanics/AircraftMechanics.cs`.

The airframe numbers every mechanic reads (the VTOL & Fixed-Wing Framework's AircraftMechanics, as Transport Helicopters ported it). Vehicle defs carry them through SupplementalAircraft, which extends this class.

| Field | Type | Default | Notes |
|---|---|---|---|
| flightEvasion | `float` | `-1f` | In-flight evasion: -1 = the default for the aircraft kind (20% helicopter, 40% jet). |
| evasionGroup | `EvasionGroup` | `EvasionGroup.Auto` | 06i: which in-flight evasion slider of the mod settings moves this aircraft; Auto = helicopters (jets for a Jet kind). See Core/EvasionTuning.cs. |
| noAutoTargeting | `bool` |  | The aircraft's turrets never auto-target (each is switched back off every 2 seconds). Off by default; Transport Helicopters' aircraft without KeepTurretAutoTargetingExtension had it on. |
| engineComponentKeys | `List<string>` | `new List<string> { "Engine" }` |  |
| frontNozzles | `List<Vector2>` | `new List<Vector2>()` |  |
| rearNozzles | `List<Vector2>` | `new List<Vector2>()` |  |
| nozzleFlameSize | `float` | `0.7f` |  |
| plumeBack | `float` | `0.35f` |  |
| plumeBackPerThrottle | `float` | `0.4f` |  |
| nozzleGlowSize | `float` |  |  |
| nozzleGlowAlpha | `float` | `0.4f` |  |
| groundGlowFactor | `float` | `0.8f` |  |
| takeoffRollGlowFactor | `float` | `1.15f` |  |
| flightGlowFactor | `float` | `1f` |  |
| shimmerLength | `float` |  |  |
| shimmerWidth | `float` | `0.6f` |  |
| shimmerAlpha | `float` | `0.25f` |  |
| washRadius | `float` | `3.5f` |  |
| washIntensity | `float` | `1f` |  |
| rotorWashIntensity | `float` |  | Rotor wash (from the Hind): a steady downwash under a helicopter whenever its rotor turns, strongest on take-off and landing, by terrain (dust, grit, snow, spray, mud). 0 intensity = off (the take-off and landing dust above is used instead). |
| rotorWashRadius | `float` | `3.3f` | Radius in cells, from the mast, that rotor wash puffs spawn within. |
| rotorWashOffset | `Vector2` | `Vector2.zero` | Cell offset of the rotor mast from the centre, nose up. |
| roughLandingDamageFactor | `float` | `2f` |  |
| roughLandingWrecksEngine | `bool` | `true` |  |
| hitSpreadChance | `float` | `0.4f` |  |
| hitSpreadBodyKey | `string` | `"Body"` |  |
| strayHitMask | `List<string>` |  |  |
| strayHitFactor | `float` | `1f` |  |
| defaultStrayCover | `float` | `0.5f` |  |
| lowTechImmuneUpTo | `TechLevel` | `TechLevel.Medieval` |  |
| explosionMaxHits | `int` | `3` | Explosion hit cap (Transport Helicopters 01v): at most this many hits from any one explosion (VF hits a vehicle once for every edge cell in the blast). 0 = no cap. |
| roughLandingBlastRadius | `float` | `1.9f` |  |
| roughLandingBlastDamage | `int` | `8` |  |
| roughLandingFireChance | `float` | `1f` |  |
| roughLandingFireSize | `float` | `0.5f` |  |
| oneEngineSpeedFactor | `float` | `0.8f` |  |
| engineSmokeBelow | `float` | `0.5f` |  |
| engineFireBelow | `float` | `0.2f` |  |
| airframeSmoke | `bool` | `true` | Smoke from the airframe (the cook-off component) as it weakens. Off for aircraft whose own mod still draws its fuselage damage (the Hind and Mongoose until their fuselage effects move in). |
| airframeSmokeBelow | `float` | `0.5f` |  |
| airframeHeavyBelow | `float` | `0.35f` |  |
| fuselageComponentKey | `string` | `"Body"` | Fuselage damage effects (from the Hind): the fuselage component, and where its smoke comes from (cells from the centre, nose up). With emitters, smoke turns heavy with sparks below airframeHeavyBelow, and below airframeCriticalBelow one emitter burns and trails embers; in flight it wobbles. Empty emitters = the plain airframe smoke above. |
| fuselageEmitters | `List<Vector2>` | `new List<Vector2>()` |  |
| airframeCriticalBelow | `float` | `0.1f` |  |
| fuselageWobble | `WobbleSettings` | `new WobbleSettings { drift = 1.5f, sway = 3f, interval = ...` | Flight wobble below airframeHeavyBelow (multipliers on VTOL Vehicle's flight jitter). |
| fuselageCriticalWobble | `WobbleSettings` | `new WobbleSettings { drift = 2f, sway = 5f, interval = 0....` | Flight wobble below airframeCriticalBelow, and while falling with no pilot. |
| crashRadius | `float` | `2.9f` |  |
| crashDamage | `int` | `30` |  |
| crashFireChance | `float` | `0.8f` |  |
| crashLandingHullDamage | `float` | `0.15f` |  |
| crashLandingPartDamageMin | `float` | `0.2f` |  |
| crashLandingPartDamageMax | `float` | `0.3f` |  |
| crashMinSlideSpeed | `float` | `0.05f` | Helicopter crash landing: slower than this (cells per tick) it counts as hovering and sinks straight down. |
| crashSlideDescentTicks | `int` | `60` | Ticks from flying height to the ground when moving. |
| crashHoverDescentTicks | `int` | `100` | Ticks from flying height to the ground when hovering. |
| crashAirDeceleration | `float` | `0.004f` | Speed lost per tick on the way down (moving), cells per tick per tick. |
| crashGroundDeceleration | `float` | `0.0025f` | Speed lost per tick sliding on the ground: about 6 cells from 0.18 cells per tick. |
| pilotLossFallTicks | `int` |  | Pilot loss: 0 = the aircraft goes down by its crash landing; more = it lurches on, trailing smoke, for this many ticks and then crashes and explodes (the A-10 rule, the Hind and Mongoose: 90). |
| cockpitComponentKey | `string` | `"Cockpit"` |  |
| saveKeyPrefix | `string` |  | Prefix of the transport comps' save keys (Transport Helicopters: "caracal", "chinook", "griffon"; empty = "heli"), so an older mod's saves load into the framework's comps unchanged. |
| criticalComponents | `List<string>` | `new List<string>()` | Critical damage (from the Hind): the aircraft is wrecked as soon as one of these shows 0% (empty = off). The wreck explodes with crashRadius/crashDamage/crashFireChance. |
| crashHitsPerCrew | `IntRange` | `new IntRange(3, 5)` | Crash injuries for each crew member thrown clear when it is wrecked in the air (and, since 04z, when it blows up in the air), blunt and burn in turn. 04z (2026-12-21, "Harsh"): 3-5 hits of 10-22, from 2-4 of 8-18. |
| crashHitDamage | `FloatRange` | `new FloatRange(10f, 22f)` |  |
| airLossKillChance | `float` | `0.3f` | 04z: the chance that each occupant still aboard dies outright when the aircraft is destroyed in the air (shot down, or blown up by a cook-off or after losing its pilot). Ejected crew are clear of it. |
| crashFires | `int` | `5` | Fires around the crash site (only when wreckFires is 0). |
| crashFireRadius | `float` | `2.5f` |  |
| crewWoundComponents | `List<string>` | `new List<string>()` | Components whose loss also wounds the crew in crewWoundRoles (empty roles = everyone aboard). |
| crewWoundRoles | `List<string>` | `new List<string>()` |  |
| crewWoundHits | `IntRange` | `new IntRange(3, 5)` |  |
| crewWoundDamage | `FloatRange` | `new FloatRange(10f, 18f)` |  |
| crewWoundArmorPenetration | `float` | `0.35f` |  |
| wreckFires | `int` |  | Wreck fire (from the Hind): fires started over the footprint plus wreckFireMargin whenever the aircraft is destroyed, by any cause (0 = off). |
| wreckFireMargin | `int` | `1` |  |
| wreckFireSize | `FloatRange` | `new FloatRange(0.4f, 0.9f)` |  |
| wreckSmokePuffs | `int` | `6` |  |
| pacifistsOffWeaponSeats | `bool` | `true` |  |
| standardLoadoutNode | `string` |  |  |
| armourFuelNodes | `List<string>` | `new List<string>()` |  |
| armourFuelFactor | `float` | `1.15f` |  |
| cookOffComponentKey | `string` | `"Body"` |  |
| cookOffBelow | `float` | `0.2f` |  |
| cookOffTicks | `int` | `360` |  |
| cookOffRadius | `float` | `4.9f` |  |
| cookOffDamage | `int` | `40` |  |
| cookOffFireChance | `float` | `0.5f` |  |
| cookOffBlastDamage | `int` | `8` |  |
| cookOffCrewHits | `IntRange` | `new IntRange(1, 3)` |  |
| cookOffCrewDamage | `FloatRange` | `new FloatRange(4f, 10f)` |  |

#### `VTOLSupplemental.Mechanics.ConvergeOnTargetExtension`

Kind: def extension. File: `Source/VTOLSupplemental/Mechanics/CombatExtendedTurrets.cs`.

On a VehicleTurretDef: under CE, every shot converges on the target from its own launch point.

No fields: it is a marker.

#### `VTOLSupplemental.Mechanics.FlatShotHeightCEExtension`

Kind: def extension. File: `Source/VTOLSupplemental/Mechanics/CombatExtendedTurrets.cs`.

On a VehicleTurretDef: under CE, fire points fire from their own shot height in flight.

| Field | Type | Default | Notes |
|---|---|---|---|
| aimAtGround | `bool` |  | In flight, aim each round at the ground at the target rather than at the target's middle, so rounds that miss land beside it instead of flying on. Direct hits still strike the target, low down. |

#### `VTOLSupplemental.Mechanics.CompProperties_AircraftMechanics`

Kind: comp. File: `Source/VTOLSupplemental/Mechanics/CompProperties_AircraftMechanics.cs`.

No fields: it is a marker.

#### `VTOLSupplemental.Mechanics.EitherOrLinesExtension`

Kind: def extension. File: `Source/VTOLSupplemental/Mechanics/EitherOrLinesExtension.cs`.

| Field | Type | Default | Notes |
|---|---|---|---|
| color | `Color` | `new Color(0.67f, 0.59f, 0.35f)` |  |
| width | `float` | `2f` |  |
| dash | `float` | `6f` |  |
| gap | `float` | `4f` |  |
| label | `string` | `"OR"` |  |
| groupLabel | `string` | `"CHOOSE ONE"` |  |
| framePadding | `float` | `12f` |  |
| fittedLabel | `string` | `"FITTED"` |  |
| fittedColor | `Color` | `new Color(1f, 0.82f, 0.35f)` |  |

#### `VTOLSupplemental.Mechanics.FwaCollisionExtension`

Kind: def extension. File: `Source/VTOLSupplemental/Mechanics/FwaCollisionExtension.cs`.

| Field | Type | Default | Notes |
|---|---|---|---|
| width | `float` | `7f` |  |

#### `VTOLSupplemental.Mechanics.FwaOneOuterPartExtension`

Kind: def extension. File: `Source/VTOLSupplemental/Mechanics/FwaOneOuterPartExtension.cs`.

No fields: it is a marker.

#### `VTOLSupplemental.Mechanics.CompProperties_StoredMunitionCookOff`

Kind: comp. File: `Source/VTOLSupplemental/Mechanics/StoredMunitionCookOff.cs`.

| Field | Type | Default | Notes |
|---|---|---|---|
| projectile | `ThingDef` |  |  |
| startWickHitPointsPercent | `float` | `0.7f` |  |
| wickTicks | `IntRange` | `new IntRange(90, 180)` |  |

### Rotorcraft (from the Hind and Mongoose)

#### `VTOLSupplemental.Rotorcraft.AirToAirTurretExtension`

Kind: def extension. File: `Source/VTOLSupplemental/Rotorcraft/AirToAirMissiles.cs`.

On a turret def: the turret takes only enemy aircraft in flight as targets.

No fields: it is a marker.

#### `VTOLSupplemental.Rotorcraft.AirToAirMissileExtension`

Kind: def extension. File: `Source/VTOLSupplemental/Rotorcraft/AirToAirMissiles.cs`.

On a guided missile's projectile def: the air-to-air warhead.

| Field | Type | Default | Notes |
|---|---|---|---|
| knockOutChance | `float` | `1f` | Chance that a hit knocks the engine out outright; otherwise it loses engineDamageShare of its full health, never below engineDamageFloor, so it keeps running. |
| engineDamageShare | `float` | `0.6f` |  |
| engineDamageFloor | `float` | `0.15f` |  |
| noEngineDamage | `int` | `60` | A hit on an aircraft with no engine parts: this much damage instead (Bomb). |

#### `VTOLSupplemental.Rotorcraft.BeamRidingExtension`

Kind: def extension. File: `Source/VTOLSupplemental/Rotorcraft/BeamRiding.cs`.

How a beam-riding missile's beam is held (on the projectile def).

| Field | Type | Default | Notes |
|---|---|---|---|
| gunnerRoles | `List<string>` | `new List<string>()` | Role keys whose crew hold the beam. Empty: the roles that operate the launching turret. |
| sightGraceTicks | `int` | `20` | Ticks the aircraft may lose sight of the target before the beam is lost. |
| lostDrift | `FloatRange` | `new FloatRange(0.4f, 1.2f)` | Once lost, the missile wanders this many degrees a tick (picked once, either way). |

#### `VTOLSupplemental.Rotorcraft.BurstPersistsExtension`

Kind: def extension. File: `Source/VTOLSupplemental/Rotorcraft/BurstPersists.cs`.

Marks a turret whose burst finishes even if its target dies mid-burst. Vehicle Framework clears the target the moment it is killed or downed, which ends the burst; instead the target becomes the cell it was standing on until the last round of the burst is fired.

No fields: it is a marker.

#### `VTOLSupplemental.Rotorcraft.CloseToRangeExtension`

Kind: def extension. File: `Source/VTOLSupplemental/Rotorcraft/CloseToRange.cs`.

On a turret def: how close the aircraft flies in when the player aims it at a hostile out of range (05a: every turret flies in without it; the default share is 0.8).

| Field | Type | Default | Notes |
|---|---|---|---|
| rangeShare | `float` | `0.8f` | How far from the target the aircraft stops, as a share of the turret's range (some slack for a target that moves). |

#### `VTOLSupplemental.Rotorcraft.DefaultAmmoExtension`

Kind: def extension. File: `Source/VTOLSupplemental/Rotorcraft/DefaultAmmo.cs`.

Put on a VehicleTurretDef: a newly created turret starts with this ammunition chosen, as if the player had picked it from the turret's ammunition menu. Without it the choice is "any acceptable type", and the ground crew load whatever type is nearest (with Combat Extended, whichever 30x29mm grenade happens to be closest, often EMP). The player can still choose another type, or "any", from the menu. Turrets loaded from a save keep their saved choice.

| Field | Type | Default | Notes |
|---|---|---|---|
| ammo | `ThingDef` |  |  |

#### `VTOLSupplemental.Rotorcraft.DualFeedExtension`

Kind: def extension. File: `Source/VTOLSupplemental/Rotorcraft/DualFeed.cs`.

On the turret def: the projectile for each fire mode, in the order of fireModes.

| Field | Type | Default | Notes |
|---|---|---|---|
| projectiles | `List<ThingDef>` | `new List<ThingDef>()` |  |

#### `VTOLSupplemental.Rotorcraft.EjectionSeatsExtension`

Kind: def extension. File: `Source/VTOLSupplemental/Rotorcraft/EjectionSeats.cs`.

On the vehicle def: which seats eject, where the crew land and what flies off.

| Field | Type | Default | Notes |
|---|---|---|---|
| roles | `List<string>` | `new List<string>()` | Role keys whose seats eject. Empty: every crew role (any role that drives or works a turret). |
| landDistance | `IntRange` | `new IntRange(3, 6)` | How far from the aircraft the crew come down, in cells. |
| bladeFleck | `FleckDef` |  | Thrown when the seats fire, one per blade (a FleckBase_Thrown with the blade's picture). |
| blades | `int` | `4` |  |
| rotorHub | `Vector2` |  | The rotor hub, in cells from the aircraft's centre (nose up). |
| shockHediff | `HediffDef` |  | Downs the crew for a while after landing. |
| injuryHits | `IntRange` | `new IntRange(1, 2)` | Light injuries from the ride: this many blunt hits of this much damage. |
| injuryDamage | `IntRange` | `new IntRange(3, 7)` |  |
| limbInjuryChance | `float` |  | 04n: chance (0-1) of one harder blunt hit to an arm or leg on top of the light injuries, which can crack the bone. 0: never. |
| limbInjuryDamage | `IntRange` | `new IntRange(8, 12)` |  |
| iconPath | `string` | `"VSF/Roles/UI/AirdropPawns"` |  |
| parachutes | `bool` | `true` | 04v: the crew come down under a parachute (chuteDef, else VSF_EjectionChute). |
| chuteDef | `ThingDef` |  |  |

#### `VTOLSupplemental.Rotorcraft.FireModeButtonExtension`

Kind: def extension. File: `Source/VTOLSupplemental/Rotorcraft/FireModeButton.cs`.

On a turret def: a fire mode button, with one icon per fire mode (in the def's fireModes order).

| Field | Type | Default | Notes |
|---|---|---|---|
| icons | `List<string>` | `new List<string>()` |  |
| labelKey | `string` | `"VSF_FireMode"` | 04r: the button's label, a translation key taking the mode's name as {0} (e.g. "Missile firing mode: {0}" in the aircraft mod's own Keyed file). |

#### `VTOLSupplemental.Rotorcraft.GroundRearmExtension`

Kind: def extension. File: `Source/VTOLSupplemental/Rotorcraft/GroundRearm.cs`.

Marks a vehicle as rearmed on the ground only. Ammunition is never drawn from cargo: colonists carry it from the colony's storage into the magazines of the landed vehicle.

No fields: it is a marker.

#### `VTOLSupplemental.Rotorcraft.GuidedMissileExtension`

Kind: def extension. File: `Source/VTOLSupplemental/Rotorcraft/GuidedMissile.cs`.

Flight and warhead settings for Projectile_GuidedMissile (Defs/TurretDefs/Hind_Shturm.xml). The direct hit is applied to whatever the missile strikes, before the warhead's blast (the projectile's own damage). Combat Extended swaps these for CE-scale values (CE/Patches/Hind_CombatExtended.xml).

| Field | Type | Default | Notes |
|---|---|---|---|
| directDamageDef | `DamageDef` |  |  |
| directDamage | `int` |  |  |
| directArmorPenetration | `float` |  |  |
| boostTicks | `int` | `8` | Ticks after launch before the missile starts to steer. |
| vehicleDirectDamage | `int` |  | 04v: the direct hit on a vehicle, when it should differ from directDamage (0: directDamage). |
| vehicleInternalShare | `float` |  | 04x, Vehicle Framework's own armour (not Combat Extended's): the share of the direct hit on a vehicle that the warhead carries past the armour it strikes into a part inside (engine, crew space, ammunition), when its penetration beats that armour. Vehicle Framework stops a hit in the first part it meets unless it destroys it, so a missile only wore down the outer plate it struck. 0: off. |
| vehicleSpreadShare | `float` |  | 05o: the share of the direct hit on a vehicle that spreads through it (blast and spall) to working parts anywhere in it, the least damaged first, rather than only the parts on the cell struck. Vehicle Framework destroys a vehicle only when nearly every part is gone, and a missile only reached the parts on the side it struck, so parts on the far side were never hit and the vehicle soaked up missile after missile. Used instead of vehicleInternalShare when set; works with Vehicle Framework's and Combat Extended's armour. 0: off. |
| vehicleOverpenetrationCap | `float` |  | 04x, Combat Extended's vehicle armour: the direct hit's penetration against a vehicle is held to this many times its thickest outer armour. CE gives a part less of a shot the further the shot's penetration exceeds its armour, so a warhead made for tanks went straight through a thin-skinned aircraft and left little damage. 0: off. |
| turnRate | `float` | `6f` | Greatest turn per tick, in degrees. |
| maxFlightTicks | `int` | `600` | Motor burn: the missile comes down where it is after this many ticks. |
| trail | `List<MissileTrailFleck>` |  | Exhaust trail. Empty: the rockets' light smoke. Combat Extended fills it with the flame and smoke of its 57 mm rockets, so the missile trails like the Hind's rockets do under CE. |

#### `VTOLSupplemental.Rotorcraft.CompProperties_MissileRails`

Kind: comp. File: `Source/VTOLSupplemental/Rotorcraft/GuidedMissile.cs`.

The underwing missile rails and gun pods (put on the VehicleDef's comps), and the body sprite to match. The missiles are fired in a fixed order (firePoints, listed in that order on the missile turret), so the number left always says which rails are loaded: the missile turret is pointed at the next loaded rail before each shot, and the body shows the matching stage (stages[0] = 1 missile left ... stages[3] = 4). With the gun pods fitted the body shows them instead. With neither, or empty rails, the def's own body (rockets only).

| Field | Type | Default | Notes |
|---|---|---|---|
| turretKey | `string` | `"missiles"` |  |
| firingOrder | `List<string>` |  | Fire point keys on the missile turret, in firing order. |
| stages | `List<RetextureDef>` |  | Body sprite with 1, 2, 3 ... missiles left. |
| gunPodsTurretKey | `string` | `"gunPods"` |  |
| gunPods | `RetextureDef` |  |  |
| fitted | `RetextureDef` |  | The Hind's 9M114 tubes are the launchers: the missile leaves through the tube's front cap and the empty tube stays on the rack until the ground crew swap it. With this set, the body shows `fitted` whenever the missile turret is fitted, loaded or not, instead of one stage per missile left. |
| paints | `List<RotorPaint>` | `new List<RotorPaint>()` | 29b: paint schemes (2026-11-29). With one of these nodes fitted, the body shows "<body>_<suffix>" (the plain body is "<plainBody>_<suffix>"), made by hind-upgrades/paint/make_hind_paints.py. A paint with no suffix (Grey) is the def's own textures. |
| plainBody | `string` |  |  |
| paintedRotors | `List<string>` | `new List<string>()` | 04u: rotor layer textures (stopped or spinning path) drawn from "<texture>_<suffix>" while a paint with a suffix is fitted, so they take the paint with the body: the Apache's Longbow radome. |
| defaultPaint | `string` |  | 29b: the paint node fitted on a Hind that has none (Grey comes installed on new Hinds). |
| variants | `List<BodyVariant>` | `new List<BodyVariant>()` | 05y: body variants fitted by an upgrade node (the Cobra's Viper Upgrade, 2026-12-28). With one fitted the plain body is "<plainBody>_<suffix>" and a painted one "<plainBody>_<suffix>_<paint>"; the rotor layers it names, the aircraft's shadow and the pylon store textures can follow it too (BodyVariant). |

#### `VTOLSupplemental.Rotorcraft.CompProperties_HeliRulesOfEngagement`

Kind: comp. File: `Source/VTOLSupplemental/Rotorcraft/HeliRulesOfEngagement.cs`.

| Field | Type | Default | Notes |
|---|---|---|---|
| turrets | `List<string>` | `new List<string>()` | Keys of the turrets the switch covers. |
| iconPath | `string` | `"VSF/Roles/UI/RulesOfEngagement"` |  |

#### `VTOLSupplemental.Rotorcraft.HoverTargetsFromSteeringTurretsExtension`

Kind: def extension. File: `Source/VTOLSupplemental/Rotorcraft/HoverTargets.cs`.

VTOL's combat hover turns the nose towards the best target that any auto-targeting turret can find, and Vehicle Framework only finds targets inside a turret's arc. A free-traversing turret with a wide arc, such as the chin turret (+/-100 degrees), therefore lets the hover pick enemies well off the nose and swing the airframe round to them. Vehicles with this extension only take hover targets from turrets that steer the airframe themselves (rotateVehicleToTargetWhileTargeting), so a gunner's turret never turns the helicopter.

No fields: it is a marker.

#### `VTOLSupplemental.Rotorcraft.HideLoadButtonsExtension`

Kind: def extension. File: `Source/VTOLSupplemental/Rotorcraft/LoadButtons.cs`.

Hides Vehicle Framework's "Load cargo" and "Load pawn" buttons. Cargo capacity is unchanged; cargo can still be added from the cargo tab. The cancel button still appears if cargo was already queued.

| Field | Type | Default | Notes |
|---|---|---|---|
| loadCargo | `bool` | `true` |  |
| loadPawn | `bool` | `true` |  |
| showLoadCargoWithNode | `string` |  | Upgrade node key: while that node is fitted, "Load cargo" is shown again. |

#### `VTOLSupplemental.Rotorcraft.LongbowRippleExtension`

Kind: def extension. File: `Source/VTOLSupplemental/Rotorcraft/LongbowRipple.cs`.

On the missile turret def: which fire mode ripples and how the radar adds targets.

| Field | Type | Default | Notes |
|---|---|---|---|
| rippleFireMode | `int` | `1` | Index in the turret def's fireModes of the ripple mode. |
| radius | `float` | `8f` | Cells around the picked target the radar looks for more hostiles. |
| extraTargets | `int` | `3` | Most targets the radar adds to the picked one. |

#### `VTOLSupplemental.Rotorcraft.PylonStoresExtension`

Kind: def extension. File: `Source/VTOLSupplemental/Rotorcraft/PylonStores.cs`.

On the turret def: the stores texture, its size in cells and its centre from the aircraft's centre.

| Field | Type | Default | Notes |
|---|---|---|---|
| texPath | `string` |  |  |
| drawSize | `Vector2` | `Vector2.one` |  |
| offset | `Vector2` |  |  |
| firingOrder | `List<string>` |  | 04t: fire point keys on the turret, one per drawn missile slot, in the order the slots empty. |
| missilesPerSlot | `int` | `1` | 04t: missiles each drawn slot stands for (the hidden ones under it launch after it). |
| stageTexPath | `string` |  | 04t: the stores texture with some slots empty, {0} = drawn missiles still on the racks (0 up to one less than the slots; a full load uses texPath). |
| Staged | `bool` | `> !firingOrder.NullOrEmpty() && !stageTexPath.NullOrEmpty()` |  |

#### `VTOLSupplemental.Rotorcraft.RocketTrailExtension`

Kind: def extension. File: `Source/VTOLSupplemental/Rotorcraft/SmokingRocket.cs`.

04m (Ka-52, 2026-12-21): on a rocket def, an exhaust trail like Combat Extended's rockets (flame flicker, a thin smoke line, thicker puffs near the launch), as the Hind's and Mongoose's rockets have in vanilla (their RocketTrail.cs, bulk update batch 2). Each part is read like CE's ProjectileFleckDataCE, so CE's settings copy across. It replaces the light smoke; the engine flare is still drawn.

| Field | Type | Default | Notes |
|---|---|---|---|
| trail | `List<MissileTrailFleck>` |  |  |

#### `VTOLSupplemental.Rotorcraft.SteeringPriorityExtension`

Kind: def extension. File: `Source/VTOLSupplemental/Rotorcraft/SteeringPriority.cs`.

VTOL lets the first turret in the list that has a manual target steer the airframe, so a wide-arc gun listed first keeps turning the nose away from narrow-arc weapons. Turrets with this extension outrank those without it (higher priority wins; ties keep list order), so a fixed forward weapon such as the rocket pods keeps the nose on its target while it has one. 04v: a priority below 0 ranks under every weapon, the default combat-hover turret (the cannon) included: under auto-targeting such a turret turns the nose to centre its target in its arc only while no other weapon is steering (the Apache's missiles, for targets beyond the gun's reach). 04w: that low-priority steering locks on to one target and keeps the nose on it until the target is gone or out of range, instead of following whichever target the turret or VTOL's scan happens to report from tick to tick (those change as the nose turns, so the nose snapped from target to target). 04x: under auto-targeting the combat-hover gun (the cannon) also turns the nose to hostiles outside its arc. Vehicle Framework only lets a turret pick up a target inside its own arc, so VTOL found nothing to turn to while every hostile in the gun's reach was off to the side (the Alligator's cannon, a few degrees either side of the nose, seldom got a target at all). It ranks above the low-priority missiles and below the priority turrets.

| Field | Type | Default | Notes |
|---|---|---|---|
| priority | `int` | `1` |  |

#### `VTOLSupplemental.Rotorcraft.SteadyCombatFacingExtension`

Kind: def extension. File: `Source/VTOLSupplemental/Rotorcraft/SteeringPriority.cs`.

Once a hovering VTOL has stopped and its nose is lined up on a combat target, VTOL stops applying the combat facing and hands the nose back to the facing from the last move order. The nose then turns away until it is far enough off target to re-engage, turns back, lines up, lets go again, and so on: the wobble. Vehicles with this extension keep the combat facing applied while they have a target, so the nose simply stays on it.

No fields: it is a marker.

#### `VTOLSupplemental.Rotorcraft.TargetingDisplayExtension`

Kind: def extension. File: `Source/VTOLSupplemental/Rotorcraft/TargetingDisplay.cs`.

On a turret def: draw the A-10 style target marks for it.

| Field | Type | Default | Notes |
|---|---|---|---|
| style | `TargetingDisplayStyle` | `TargetingDisplayStyle.Gun` |  |
| minSpread | `float` | `0.6f` | Gun: the spread ring is never drawn smaller than this (cells). |
| muzzleLength | `float` | `1f` | Gun: the line of fire starts this far out from the turret's pivot (the muzzle). |
| noseOffset | `float` | `3.5f` | Rockets and missiles without fire points: the line starts this far ahead of the aircraft's centre. |
| turnArcRadius | `float` | `7.5f` | Radius of the dashed arc showing the turn to face the target (cells from the aircraft's centre). |

#### `VTOLSupplemental.Rotorcraft.TargetingSightExtension`

Kind: def extension. File: `Source/VTOLSupplemental/Rotorcraft/TargetingDisplay.cs`.

On a vehicle def (04r): where every targeting line starts, in cells from the aircraft's centre (x to starboard, z forward), turned and scaled with it. Without one, lines start noseOffset ahead of the centre.

| Field | Type | Default | Notes |
|---|---|---|---|
| offset | `Vector2` | `new Vector2(0f, 3.5f)` |  |

#### `VTOLSupplemental.Rotorcraft.AlignNewTurretsToFacingExtension`

Kind: def extension. File: `Source/VTOLSupplemental/Rotorcraft/TurretFacing.cs`.

Vehicle Framework creates a turret pointing at its default angle as a world angle (0 = north), and VTOL only swings an idle turret back to the nose once it is crewed and has had no target for returnToDefaultAfterTicks. Fitting an upgrade unloads the crew first, so a newly fitted chin turret sat pointing north until a gunner boarded. On vehicles with this extension, every newly added top-level VTOL turret starts aligned with the airframe (heading + defaultAngleRotated). Turrets loaded from a save keep their saved rotation.

No fields: it is a marker.

#### `VTOLSupplemental.Rotorcraft.BurstCooldownIndicatorExtension`

Kind: def extension. File: `Source/VTOLSupplemental/Rotorcraft/TurretUi.cs`.

Marks a turret whose pause between bursts is shown on its gizmo.

No fields: it is a marker.

#### `VTOLSupplemental.Rotorcraft.UiIconExtension`

Kind: def extension. File: `Source/VTOLSupplemental/Rotorcraft/UiIcon.cs`.

Draws a dedicated, tightly framed icon for the vehicle wherever Vehicle Framework would draw its body texture in the UI (the build menu among others). The body texture is a large square canvas centred on the rotor mast, so drawn whole the aircraft comes out small and off-centre.

| Field | Type | Default | Notes |
|---|---|---|---|
| texPath | `string` |  |  |

### Transport components (from Transport Helicopters)

#### `VTOLSupplemental.Transport.BuildMenuIconExtension`

Kind: def extension. File: `Source/VTOLSupplemental/Transport/BuildMenuIcon.cs`.

The build menu button shows a dedicated icon (Chinook/BuildIcon: the aircraft at 45 degrees with its rotor) instead of Vehicle Framework's drawing of the body texture, which comes out small and without the rotor. After the Hind's UiIconExtension, but only for the build menu button: the upgrade tab, the painter and the vehicle lists keep Vehicle Framework's own drawing.

| Field | Type | Default | Notes |
|---|---|---|---|
| texPath | `string` |  |  |

#### `VTOLSupplemental.Transport.CompProperties_CargoSling`

Kind: comp. File: `Source/VTOLSupplemental/Transport/CargoSling.cs`.

| Field | Type | Default | Notes |
|---|---|---|---|
| upgradeNode | `string` |  |  |
| operatorRoles | `List<string>` |  | 03f (the hoist operator/cargo master hooks and sets down nets): seats whose capable occupant works the hook. Empty = no one needed (the pilot, as before 03f). |
| padDef | `ThingDef` |  |  |
| maxMass | `float` | `2000f` |  |
| hangLength | `float` | `6.5f` | How far below the aircraft (screen south, cells) the net hangs; also where it hooks and sets down. |
| reach | `float` | `2.5f` | How close (cells) the hanging point must be to the net's centre or the set-down cell. |
| maxHoverSpeed | `float` | `0.02f` |  |
| hookTicks | `int` | `180` |  |
| lowerTicks | `int` | `180` |  |
| speedFactor | `float` | `0.75f` |  |
| accelerationFactor | `float` | `0.8f` |  |
| turnFactor | `float` | `0.8f` |  |
| fuelFactor | `float` | `1.3f` |  |
| cutLooseDamage | `FloatRange` | `new FloatRange(0.1f, 0.3f)` |  |
| fallTicks | `int` | `32` | Ticks a cut-loose net takes to reach the ground. |
| crushDamageBase | `float` | `12f` | Blunt damage to each pawn under a falling net: base plus per tonne of load, capped. |
| crushDamagePerTonne | `float` | `10f` |  |
| crushDamageMax | `float` | `40f` |  |
| rideBruise | `float` | `3f` | 01m, downed pawns in the net: a blunt hit going up and another coming down; several heavier hits if the load is cut loose or the aircraft crashes. |
| fallDamage | `float` | `14f` |  |
| fallHits | `int` | `3` |  |
| bundleTexPath | `string` | `"VSF/Transport/CargoNetBundle"` |  |
| shadowTexPath | `string` | `"VSF/Transport/CargoNetShadow"` |  |
| bundleSize | `float` | `3.75f` | 01z (look bigger in flight): was 2.5 |
| topDownBundle | `bool` | `true` | 01y: draw the hanging load from straight above (CargoNetBundleTop), turned with the aircraft's heading, instead of the side-on sack. The cables then meet at the ring in its middle. |
| bundleTopTexPath | `string` | `"VSF/Transport/CargoNetBundleTop"` |  |
| shadowTopTexPath | `string` | `"VSF/Transport/CargoNetShadowTop"` |  |
| bundleHookOffset | `float` | `0.94f` | Where the cables meet the bundle, in cells above its centre at bundleSize (the hanging sack's lift ring, 01h). |
| maxSackTilt | `float` | `40f` | Most the hanging sack tilts to line up with its cables, degrees. |
| maxSwing | `float` | `1.5f` |  |
| hookIconPath | `string` | `"VSF/Transport/UI/HookNet"` |  |
| setDownIconPath | `string` | `"VSF/Transport/UI/SetDownNet"` |  |
| cutIconPath | `string` | `"VSF/Transport/UI/CutLoose"` |  |
| cancelIconPath | `string` | `"UI/Designators/Cancel"` |  |

#### `VTOLSupplemental.Transport.CargoNetExtension`

Kind: def extension. File: `Source/VTOLSupplemental/Transport/CargoSling.cs`.

| Field | Type | Default | Notes |
|---|---|---|---|
| maxMass | `float` | `2000f` |  |
| bundleTopTexPath | `string` |  | 03d: this colour's hanging bundle (null: the sling's default, black). |
| bundleTexPath | `string` |  |  |

#### `VTOLSupplemental.Transport.CompProperties_ArtilleryDesignator`

Kind: comp. File: `Source/VTOLSupplemental/Transport/Designator/CompArtilleryDesignator.cs`.

05p, from Transport Helicopters 03w (the Griffon's Target Designator; Combat Extended only): any aircraft whose def carries this comp gets a "Designate for artillery" button. The operator (operatorRole, the co-pilot by default) lases a cell or a pawn for a few seconds, then CE's artillery marker is put there, as a spotter with binoculars and a radio pack would: mortars on this map, or artillery on another map through CE's world-map targeting, can then fire on it with the operator's aiming accuracy. Airborne only, so line of sight is not checked (only fog and thick roofs, which CE's off-map fire refuses anyway). The optics see in the dark: no lighting penalty on the mark. upgradeNode (optional) = the upgrade tree node that fits it; with none it is always fitted. Without CE it does nothing and shows no button, so the comp is best added from a CE-only patch. Transport Helicopters' own copy (same class names) is swapped for this one by TypeSwap (mechanic VSF_TargetDesignator); the saved lock uses the same keys. An OpticsTurret on the same aircraft looks at the target while it lases.

| Field | Type | Default | Notes |
|---|---|---|---|
| upgradeNode | `string` |  |  |
| operatorRole | `string` | `"CoPilot"` |  |
| range | `float` | `100f` | Cells from the aircraft (the binoculars' 100). |
| lockTicks | `int` | `180` | Ticks of lasing before the mark goes down (the binoculars take 5.8 s; 3 s here). |
| sightsEfficiency | `float` | `1.6f` | The optics' sights efficiency, carried on the mark (the binoculars' 1.6). |
| iconPath | `string` | `"VSF/Transport/UI/DesignateArtillery"` |  |
| cancelIconPath | `string` | `"UI/Designators/Cancel"` |  |

#### `VTOLSupplemental.Transport.DevReloadWeaponsExtension`

Kind: def extension. File: `Source/VTOLSupplemental/Transport/DevReloadWeapons.cs`.

On a vehicle def: a "DEV: Reload weapons" button (dev mode, god mode gizmos on) that fills every turret with ammunition at once. The framework's shared mechanics hide Vehicle Framework's per-turret "Full Refill" buttons on any aircraft carrying them and offer their own "DEV: Rearm weapons" only to jets with ground rearming, which left the Caracal's door guns with no dev reload at all (01z).

No fields: it is a marker.

#### `VTOLSupplemental.Transport.CompProperties_FastRope`

Kind: comp. File: `Source/VTOLSupplemental/Transport/FastRope.cs`.

| Field | Type | Default | Notes |
|---|---|---|---|
| ropeOffsets | `List<Vector2>` | `new List<Vector2> { new Vector2(-0.4f, -5.2f), new Vector...` | Where the ropes hang from, cells from the vehicle centre, nose-up (x starboard, y forward), unscaled: the boom over the rear ramp. |
| passengerRoles | `List<string>` | `new List<string> { "Passenger" }` |  |
| ropeDrop | `float` | `4.5f` | 02c: how far below the ramp (screen-south) the ropes reach the ground: the cargo sling's way of showing something hanging from the airborne helicopter, so the ropes and the pawns on them show past the airframe (drawn straight down they were hidden under it, the 02b test). |
| ropeDropTicks | `int` | `40` | ropes thrown down |
| intervalTicks | `int` | `90` | one pawn per rope this often |
| slideTicks | `int` | `70` | time on the rope |
| riskCapacity | `float` | `0.75f` | under this Moving or Manipulation, a landing may go wrong |
| injuryChance | `float` | `0.25f` |  |
| injuryDamage | `FloatRange` | `new FloatRange(5f, 9f)` |  |
| footSearchRadius | `float` | `1.9f` |  |
| maxHoverSpeed | `float` | `0.03f` |  |
| approachTimeoutTicks | `int` | `2500` |  |
| draftOnLanding | `bool` | `true` |  |
| iconPath | `string` | `"VSF/Transport/UI/FastRope"` | TH 01n: one button for both (option A) |
| rampSide | `bool` | `true` | From the Caracal 03c: true for ropes over a rear ramp (the Chinook's), so the aircraft turns to put the ramp on the screen-south side; false for ropes from the side doors (the Caracal's), which use ropeHeading instead (TH 01m). |
| ropeHeading | `float` | `-1f` | TH 01m: a fixed heading (degrees, 0 = nose screen-north, 180 = nose screen-south) the aircraft turns to before roping, whichever way it came from; -1 for none. The Caracal's door ropes (just outside the fuselage, forward of the sponsons) hang clear of the airframe only nose-south: measured on its body texture, about 10% of a rope hidden there against 45-100% on every other heading. |
| ropeRetractTicks | `int` | `60` | TH 01m: ticks to pull the ropes back up at the end (they follow the aircraft if it moves off meanwhile). |
| ropeSlack | `float` | `0.55f` | TH 01m: roughly how much rope (cells) lies in a loose curl on the ground past each rope's foot. |
| ropeColor | `Color` | `new Color(0.42f, 0.34f, 0.21f)` | only without ropeTexPath |
| ropeWidth | `float` | `0.13f` | TH 01n: 0.09 before the braided rope |
| ropeTexPath | `string` | `"VSF/Transport/FastRopeBraid"` | TH 01n: braided rope texture, one twist period, tiling along the rope; drawn as segments of ropeSegment cells, each showing the whole tile. Empty for a plain ropeColor line. |
| ropeSegment | `float` | `0.14f` |  |
| swingDegrees | `float` | `6f` | TH 01n: pendulum swing about the rope's top, in degrees: empty, and with someone on the rope (their weight steadies it). The downwash blows each rope outward, away from the airframe, so it swings between nearly straight and about 1.1 x this outward, never in under the fuselage. Two waves mixed so it doesn't look mechanical; the two ropes out of step. |
| swingDegreesLoaded | `float` | `1.5f` |  |
| swingPeriodTicks | `int` | `140` |  |

#### `VTOLSupplemental.Transport.CompProperties_FlareDispenser`

Kind: comp. File: `Source/VTOLSupplemental/Transport/Flares/CompProperties_FlareDispenser.cs`.

| Field | Type | Default | Notes |
|---|---|---|---|
| upgradeNode | `string` | `"VSF_FlareDispensers"` | The upgrade node that fits the dispensers. Without it the comp does nothing and shows nothing. |
| capacity | `int` | `72` | Flares carried when full. |
| ammoDef | `ThingDef` |  | What colonists load, and how many items per flare (a whole number). |
| ammoPerFlare | `int` | `1` |  |
| loadTicks | `int` | `120` | Working time per delivery at the helicopter, ticks. |
| flaresPerSalvo | `int` | `12` | Flares per salvo (split between the dispensers, one at a time from each in turn). |
| staggerTicks | `int` | `13` | Ticks between flares from the same dispenser. |
| cooldownTicks | `int` | `150` | Ticks after a salvo starts before the next can be fired. |
| burnTicks | `int` | `300` | How long a flare takes to come down, ticks (02g: 180 -> 300, a slower fall; 02h: 240). |
| groundBurnTicks | `int` | `0` | Then how long it lies burning (and lighting) on the ground before it burns out, ticks, +-1/6 (02e: 240; 02g: 600; 02h: 480). |
| fadeOutTicks | `int` | `90` | 03h: over its last this many ticks of falling a flare fades out, light, glow and smoke, so it is gone as it reaches the ground. |
| groundFireChance | `float` | `0f` | 03d: chance, once when it lands, that a flare sets fire to something flammable where it falls (plants, trees, wooden buildings, items). Nothing burnable there, no fire. |
| dispensers | `List<Vector2>` | `new List<Vector2> { new Vector2(-0.605f, -0.88f), new Vec...` | Dispensers, in cells from the vehicle centre, nose-up (x starboard, y forward), unscaled. A flare goes out sideways, away from the centre line. |
| ejectSpeed | `float` | `0.14f` | Ejection speed sideways, cells per tick (each flare a little more or less, so they fan out). |
| ejectTicks | `int` | `25` | Ticks a flare flies out before it starts to fall (02b, "fly further away before beginning to fall"): no fall, no rearward push, and only ejectDrag slowing it. |
| ejectDrag | `float` | `0.985f` |  |
| inheritVelocity | `float` | `0.9f` | Share of the helicopter's own velocity a flare keeps when it leaves. |
| drag | `float` | `0.94f` | Velocity kept per tick once falling (air drag): a flare slows and falls behind a moving helicopter. |
| rearwardPush | `float` | `0.001f` | Steady push backwards (downwash and fall), cells per tick per tick, so flares from a hovering helicopter still curve back like wings. 02g: 0.0016 -> 0.001, as they now take longer to come down. |
| decoyChance | `float` | `0.8f` | Chance per salvo that a guided missile heading for the helicopter goes for a flare. |
| missileWarningRange | `float` | `40f` | Guided missiles closer than this (cells) set off automatic dispensing. |
| evasionChance | `float` | `0.5f` | Chance that an unguided explosive launched at the helicopter while flares burn goes for a flare. |
| evasionWithFlares | `float` | `0.5f` | 02g: the framework's in-flight evasion against every attack while this helicopter's flares are in the air (fired, not yet on the ground); the helicopter default is 0.2. |
| hitCheckInterval | `int` | `5` | Unused since TH 02r (the health check is gone; FlareIncoming.cs reacts to shots instead). Kept so defs that set it still load. |
| showMissileWarningToggle | `bool` | `false` | 02g: show the Missile warning toggle (off for now; missile warning itself stays on). |
| hitIconPath | `string` | `"VSF/Transport/UI/FlareAuto"` |  |
| guidedProjectileClasses | `List<string>` | `new List<string> { "VTOLSupplemental.Rotorcraft.Projectil...` | Projectile classes taken as guided (full type names; subclasses count too). Any projectile class whose name contains "Guided" or "Homing" also counts. |
| glowerDef | `ThingDef` |  | Invisible glower moved with each side's flares (one per side, so the glow grid isn't redone per flare). |
| glowMoveInterval | `int` | `15` | Ticks between moves of each side's light. |
| coreTexPath | `string` | `"VSF/Transport/FlareCore"` |  |
| haloTexPath | `string` | `"VSF/Transport/FlareHalo"` |  |
| flareColor | `Color` | `new Color(1f, 0.97f, 0.88f)` |  |
| coreSize | `float` | `0.42f` | Drawn sizes, cells across. |
| haloSize | `float` | `1.6f` |  |
| haloAlpha | `float` | `0.6f` |  |
| smokeInterval | `int` | `2` | Smoke puffs: one every this many ticks per flare (vanilla DustPuffThick fleck, tinted). |
| groundSmokeInterval | `int` | `7` | Once on the ground: one puff every this many ticks (a thin wisp). |
| smokeScale | `float` | `0.55f` |  |
| smokeColor | `Color` | `new Color(0.93f, 0.93f, 0.9f, 0.75f)` |  |
| dispenseSounds | `List<string>` | `new List<string> { "Mortar_LaunchA", "Shot_IncendiaryLaun...` | Salvo sound: the first of these SoundDefs that exists and is a one-shot (a sustainer can't be played once; 02a used HissJet, which is one). Looked up at run time, so a missing name is no load error. |
| dispenseIconPath | `string` | `"VSF/Transport/UI/FlareDispense"` |  |
| autoIconPath | `string` | `"VSF/Transport/UI/FlareAuto"` |  |

#### `VTOLSupplemental.Transport.CompProperties_FlightMedics`

Kind: comp. File: `Source/VTOLSupplemental/Transport/FlightMedics.cs`.

| Field | Type | Default | Notes |
|---|---|---|---|
| upgradeNode | `string` |  | The node that fits the medevac cabin; the comp is idle until it is fitted. |
| medicRole | `string` | `"FlightMedic"` |  |
| patientRoles | `List<string>` | `new List<string> { "Passenger" }` | Seats whose occupants are tended. |
| tendWork | `float` | `900f` | Work for one treatment, in ticks at Medical tend speed 1. Each capable medic aboard adds their tend speed, so two average medics take 450 ticks over one (a doctor on the ground: 600). |
| qualityFactor | `float` | `0.8f` | Tend quality against a doctor on the ground with the same skill and medicine. |
| checkInterval | `int` | `60` | Ticks between checks. |

#### `VTOLSupplemental.Transport.CompProperties_HeliUpgrades`

Kind: comp. File: `Source/VTOLSupplemental/Transport/HeliUpgrades.cs`.

| Field | Type | Default | Notes |
|---|---|---|---|
| hoistNode | `string` |  |  |
| hoistRole | `string` | `"HoistOperator"` | TH 02b: the cargo hook is built into both aircraft (no upgrade). The Chinook has a Cargo Master seat on its def; with the hoist fitted it merges into the hoist operator's seat ("Hoist operator & cargo master"). The Caracal's built-in hoist seat is always that. |
| cargoMasterRole | `string` | `"CargoMaster"` |  |
| weaponNodes | `List<string>` | `new List<string>()` |  |
| starboardTurretKeys | `List<string>` | `new List<string>()` |  |
| starboardRoleKey | `string` |  |  |
| fallbackRoles | `List<string>` | `new List<string> { "Passenger" }` | Seats a pawn moves to when an upgrade change removes theirs (RoleRemoval.cs), in order. |
| defaultName | `string` |  | Name given to a newly built aircraft (01j). |
| hoistBody | `RetextureDef` |  | Grey body with the hoist arm (no paint node fitted). |
| paints | `List<PaintScheme>` | `new List<PaintScheme>()` |  |
| greyNode | `string` |  | The standard grey scheme: the def's own body (hoistBody with the hoist). Fitted by the framework when no other paint is (AircraftMechanics.standardLoadoutNode). |
| standardNodes | `List<string>` | `new List<string>()` | 01y: nodes fitted (free, by FinishUnlock) whenever no node they exclude is fitted: the standard cabin (Troop Seats). The framework's own standardLoadoutNode holds the Grey paint, and it supports one. |
| defaultNodes | `List<string>` | `new List<string>()` | 01z: nodes fitted once on a newly built aircraft (and free to be taken off again): the GPMGs. |
| defaultsFittedInOldSaves | `bool` | `true` | Transport Helicopters 01a: how a save from before defaultNodes existed counts (no "DefaultsFitted" entry). The Chinook (01z) took them as fitted (its old aircraft keep the guns they have); the Caracal (03c, door guns were on the vehicle def before) takes them as not fitted and adopts the guns it already has (AdoptFitted). |
| builtInTurrets | `List<string>` | `new List<string>()` | 02c: turrets on the vehicle def that every Chinook should have; added to ones from older saves (whose saved turret list doesn't have them). The searchlight. |
| blockTwoNode | `string` |  |  |
| blockTwoMoveSpeed | `float` | `1.08f` |  |
| blockTwoAcceleration | `float` | `1.10f` |  |
| blockTwoTurn | `float` | `1.10f` |  |
| blockTwoFuel | `float` | `0.90f` |  |
| paintedRotors | `List<string>` | `new List<string>()` | TH 01o: rotor layer textures (stopped or spinning path) that take the paint's rotorSuffix: the Caracal's hub cap. |

#### `VTOLSupplemental.Transport.HelicopterIconsExtension`

Kind: def extension. File: `Source/VTOLSupplemental/Transport/HelicopterIcons.cs`.

On a vehicle def: the framework's own buttons (land, board nearby, disembark) show helicopter pictures instead of its fixed-wing ones. The framework keeps its icons internal, so they are matched by texture name.

| Field | Type | Default | Notes |
|---|---|---|---|
| swaps | `List<IconSwap>` | `new List<IconSwap>()` |  |

#### `VTOLSupplemental.Transport.CompProperties_Hoist`

Kind: comp. File: `Source/VTOLSupplemental/Transport/Hoist/CompProperties_Hoist.cs`.

| Field | Type | Default | Notes |
|---|---|---|---|
| hoistOffset | `Vector2` | `new Vector2(1.05f, 1.93f)` | The hoist's hook point in cells from the vehicle centre, nose-up (x starboard, y forward), unscaled. |
| groundLead | `float` | `0.75f` | TH 01t: cells the hook's ground point (the one tile the hoist works, TH 02h) sits ahead of the arm, towards the nose. |
| groundDrop | `float` | `0f` | TH 02i: cells the hook's tile sits straight down the screen from that point, whatever the heading, so the cable shows hanging down to it. |
| hookTicks | `int` | `60` | Ticks for the empty hook to reach the ground. |
| pawnLiftTicks | `int` | `240` | Ticks to winch a pawn up, and to lower one. |
| pawnLowerTicks | `int` | `180` |  |
| cargoTicks | `int` | `150` | Ticks per cargo load, either way, and the most mass (kg) one load carries. A single item heavier than this still goes, alone. |
| cargoMassPerLoad | `float` | `150f` |  |
| passengerRoles | `List<string>` | `new List<string> { "Passenger" }` | Roles lifted pawns are put in, in order of preference. Failing those, any role that neither moves the vehicle nor works a turret. |
| maxHoverSpeed | `float` | `0.02f` | The most the helicopter may be drifting (cells per tick) for the hoist to work. |
| repositionTimeoutTicks | `int` | `1800` | 03e: how long the helicopter may take to move over an out-of-reach target before the job is dropped. |
| liftIconPath | `string` | `"UI/Gizmos/Gizmo_VTOL_Extract"` |  |
| lowerIconPath | `string` | `"UI/Gizmos/Gizmo_VTOL_Deploy"` |  |
| cancelIconPath | `string` | `"UI/Designators/Cancel"` |  |
| upgradeNode | `string` |  | Upgrade node that fits the hoist (Chinook: Rescue Hoist). Empty: always fitted. |
| operatorRole | `string` |  | Role whose pawn works the winch (Chinook: HoistOperator, the seat the hoist node adds). Empty: anyone aboard not needed at the controls, as the Caracal's. |
| cableColor | `Color` | `new Color(0.10f, 0.10f, 0.11f)` |  |
| cableWidth | `float` | `0.07f` |  |

#### `VTOLSupplemental.Transport.RearRampExtension`

Kind: def extension. File: `Source/VTOLSupplemental/Transport/RearRamp.cs`.

| Field | Type | Default | Notes |
|---|---|---|---|
| texPath | `string` |  |  |
| drawSize | `Vector2` | `Vector2.one` | Width and length of the ramp texture in cells. |
| offset | `Vector2` | `Vector2.zero` | Centre of the texture when lowered, cells from the vehicle centre, nose-up (x starboard, y forward). |
| slideDistance | `float` | `1.25f` | How far forward (cells) it slides to be out of sight under the fuselage. |
| slideTicks | `int` | `30` | Ticks to slide all the way out or in. |

#### `VTOLSupplemental.Transport.SmoothRotorSweepExtension`

Kind: def extension. File: `Source/VTOLSupplemental/Transport/RotorSweep.cs`.

TH 02r (2026-11-30: the Mongoose's and Hind's smooth blade-sweep blur on the Chinook and Caracal). On a vehicle def: the spinning rotor textures listed here (ArtSource/RotorSweep/rotor_sweep.py gives them one blade sweep per blade) are turned smoothly by RotorSweep.cs instead of the framework's jumps.

| Field | Type | Default | Notes |
|---|---|---|---|
| spinningTextures | `List<string>` | `new List<string>()` | Spinning texture paths (AircraftRotorProperties.spinningTexturePath) turned smoothly. |
| degreesPerSecond | `float` | `180f` | Degrees a second at full rotor speed (the Mongoose 29m and Hind 30j: 180, the author's pick). |

#### `VTOLSupplemental.Transport.CompProperties_Searchlight`

Kind: comp. File: `Source/VTOLSupplemental/Transport/Searchlight/CompProperties_Searchlight.cs`.

| Field | Type | Default | Notes |
|---|---|---|---|
| turretKey | `string` | `"searchlight"` | The searchlight turret on the vehicle def (VTOLSupplemental.Transport.SearchlightTurret): it aims the light, with the arc (angleRestricted), range (turret def minRange/maxRange) and traverse speed (turret def rotationSpeed). |
| lightOffset | `Vector2` | `new Vector2(0f, 3.60f)` | The light, in cells from the vehicle centre, nose-up (x starboard, y forward), unscaled. Same point as the turret's renderProperties. |
| idleDistance | `float` | `9f` | How far out the spot rests with nothing to light, in cells. |
| spotRadius | `float` | `5f` | Radius of the lit spot, in cells: pawns inside it are dazzled. |
| slewSpeed | `float` | `1.2f` | How fast the spot runs in or out along the beam, cells per tick (the turret turns it sideways). |
| glowMoveInterval | `int` | `4` | Ticks between moves of the light on the ground (the glow grid recalculates around it each time). |
| dazzleInterval | `int` | `10` | Ticks between dazzle passes. |
| glowerDef | `ThingDef` |  |  |
| floodGlowerDef | `ThingDef` |  | 01h ("illuminate a wider area, like a floodlight"): a second, wide and dimmer glower on the spot, and a faint wash drawn round the pool. |
| floodRadius | `float` | `11f` |  |
| floodAlpha | `float` | `0f` |  |
| dazzleHediff | `HediffDef` |  |  |
| dazzleBodyHediff | `HediffDef` |  | 02g: whole-body hediff given and renewed with the eye hediffs (Moving x0.7). |
| dazzlePart | `BodyPartDef` |  |  |
| spotTexPath | `string` | `"VSF/Transport/SearchlightSpot"` |  |
| beamTexPath | `string` | `"VSF/Transport/SearchlightBeam"` |  |
| lightColor | `Color` | `new Color(1f, 0.97f, 0.88f)` |  |
| spotAlpha | `float` | `0.5f` |  |
| beamAlpha | `float` | `0.2f` |  |
| spotStretchAtRange | `float` | `0.35f` | The spot stretches along the beam the further out it lands (light striking the ground at a slant): this much longer than wide at full range. |
| drawFollowRate | `float` | `10f` | How quickly the drawn light catches up with the beam (per second): smooths the jumps from cell to cell as the beam slides along a wall (01h). |
| minWallPoolScale | `float` | `0.4f` | Against a wall the pool shrinks to fit (01l): no smaller than this fraction of its size, and up to this much brighter when fully tightened. |
| wallPoolBoost | `float` | `0.35f` |  |

#### `VTOLSupplemental.Transport.SeatOrderExtension`

Kind: def extension. File: `Source/VTOLSupplemental/Transport/SeatOrder.cs`.

| Field | Type | Default | Notes |
|---|---|---|---|
| pilotRole | `string` | `"Pilot"` |  |
| coPilotRole | `string` | `"CoPilot"` |  |
| afterGunnerRoles | `List<string>` | `new List<string>()` | Chinook: crew seats with no handling of their own that still fill after the gunners and before the co-pilot (the hoist operator). |
| disembarkPassengersOnly | `bool` | `true` | 02g: the framework's Disembark crew button lets only passengers out (DisembarkPassengers.cs). |
| keepAboardRoles | `List<string>` | `new List<string>()` | 01v: seats with no handling that the framework's disembark orders still leave alone (the hoist operator); door gunners (turret seats) always stay too. DisembarkPassengers.cs. |
| casualtyRoles | `List<string>` | `new List<string> { "Passenger" }` | TH 02b: seats a pawn who can't take a crew seat (downed, in a mental state) is put in first when carried aboard (Patch_CasualtiesToPassengerSeats). Vehicle Framework would use the first free seat without handling, which can be a door gunner's, the hoist operator's or a flight medic's. |

#### `VTOLSupplemental.Transport.StoppedRotorsInUiExtension`

Kind: def extension. File: `Source/VTOLSupplemental/Transport/StoppedRotorsInUi.cs`.

On a vehicle def: wherever the framework draws the aircraft in the interface (build menu, vehicle lists, upgrade tab, caravan screens) its rotors are shown stopped, not as the spinning blur. The map drawing is unchanged.

No fields: it is a marker.

### Fixed-wing module

#### `VTOLSupplemental.FixedWing.AircraftProperties`

Kind: def extension. File: `Source/VTOLSupplemental/FixedWing/AircraftProperties.cs`.

| Field | Type | Default | Notes |
|---|---|---|---|
| flightEvasion | `float` | `-1f` | 20b: share of shots that would hit the aircraft in flight that miss instead. Below 0 = the framework default: 0.4 for fixed-wing aircraft, 0.2 for the rest (helicopters). 0 = off. See FlightEvasion.cs. |
| evasionGroup | `EvasionGroup` | `EvasionGroup.Auto` | 06i: which in-flight evasion slider of the mod settings moves this aircraft; Auto = transport aircraft for the C-130 and C-295, helicopters for rotary-wing aircraft, jets for the rest. See Core/EvasionTuning.cs. |
| moveSpeed | `float` | `0.18f` |  |
| turnSpeed | `float` | `3f` |  |
| accelerationPerTick | `float` | `0.004f` |  |
| decelerationPerTick | `float` | `0.006f` |  |
| arrivalStopSpeed | `float` | `0.01f` |  |
| angularAccelerationPerTick | `float` | `0.08f` |  |
| angularDecelerationPerTick | `float` | `0.12f` |  |
| angularStopTolerance | `float` | `0.5f` |  |
| highSpeedTurnStartSpeed | `float` | `0.08f` |  |
| highSpeedTurnFullSpeed | `float` | `0.18f` |  |
| highSpeedTurnSpeedFactor | `float` | `1f` |  |
| turnSpeedLimitChangePerTick | `float` | `0.08f` |  |
| turnSlowdownAngle | `float` | `90f` |  |
| minTurnSpeedFactor | `float` | `0.35f` |  |
| facingSpeedLimitAngle | `float` | `90f` |  |
| offFacingMaxSpeed | `float` | `0.06f` |  |
| facingSpeedLimitChangePerTick | `float` | `0.003f` |  |
| fixedWingMinSpeed | `float` | `0.12f` |  |
| fixedWingFullSpeed | `float` | `0.24f` |  |
| fixedWingArrivalDisableRadius | `float` | `12f` |  |
| fixedWingArrivalFullRadius | `float` | `24f` |  |
| fixedWingForwardBias | `float` | `0.85f` |  |
| fixedWingVelocityTurnRateFactor | `float` | `1f` |  |
| directionalHoverMaxSpeed | `float` | `0.075f` |  |
| directionalHoverEnterRadius | `float` | `8f` |  |
| directionalHoverEnterSpeed | `float` | `0.08f` |  |
| microMoveDistance | `float` | `6f` |  |
| microMoveMaxSpeed | `float` | `0.08f` |  |
| microMoveAccelerationPerTick | `float` | `0.002f` |  |
| microMoveDecelerationPerTick | `float` | `0.003f` |  |
| combatDirectionalHoverEnabled | `bool` | `true` |  |
| combatDirectionalHoverMaxSpeed | `float` | `0.075f` |  |
| enterCombatDirectionalHoverSpeed | `float` | `0.05f` |  |
| enterCombatDirectionalHoverRequireStopped | `bool` |  |  |
| exitCombatDirectionalHoverSpeed | `float` | `0.12f` |  |
| combatDirectionalHoverEngageRange | `float` | `28f` |  |
| combatDirectionalHoverBreakMoveDistance | `float` | `18f` |  |
| combatDirectionalHoverRequireLineOfSight | `bool` | `true` |  |
| combatDirectionalHoverTurretKey | `string` |  |  |
| combatDirectionalHoverUseAnyTurretIfKeyMissing | `bool` | `true` |  |
| combatDirectionalHoverTurnEvenOutOfRange | `bool` | `true` |  |
| combatDirectionalHoverAlignStartAngle | `float` | `20f` |  |
| combatDirectionalHoverAlignStopAngle | `float` | `4f` |  |
| canBeAttackTargetWhenAirborne | `bool` | `true` |  |
| attackTargetPriorityFactor | `float` | `1f` |  |
| takeoffTicks | `int` | `120` |  |
| landingTicks | `int` | `120` |  |
| takeoffDrawCurve | `AircraftProgressCurve` |  |  |
| landingDrawCurve | `AircraftProgressCurve` |  |  |
| takeoffMoveStartProgress | `float` | `0.35f` |  |
| landingApproachMaxDistance | `float` | `8f` |  |
| landingApproachSafetyTicks | `int` | `15` |  |
| landingTouchdownRadius | `float` | `0.05f` |  |
| landingAlignmentHoldDrawProgress | `float` | `0.08f` |  |
| landingAlignmentHoldSmoothTicks | `float` | `12f` |  |
| rotorStartupTicks | `int` | `180` |  |
| rotorShutdownTicks | `int` | `240` |  |
| rotorReadyThreshold | `float` | `0.85f` |  |
| rotorSustainerStartDelayTicks | `int` |  |  |
| rotorSustainerFadeInTicks | `int` |  |  |
| rotorSustainerFadeOutTicks | `int` |  |  |
| rotorSustainerDef | `SoundDef` |  |  |
| flightRotorSustainerDef | `SoundDef` |  |  |
| rotorSustainerMinVolume | `float` | `0.05f` |  |
| rotorSustainerMaxVolume | `float` | `1f` |  |
| rotorSustainerPitchBySpeed | `bool` |  |  |
| rotorSustainerMinPitch | `float` | `1f` |  |
| rotorSustainerMaxPitch | `float` | `1.08f` |  |
| rotorSustainerPitchSpeedForMax | `float` | `0.4f` |  |
| rotorSustainerPitchSmoothTicks | `float` | `30f` |  |
| arrivalRadius | `float` | `0.15f` |  |
| fuelConsumptionPerTick | `float` | `0.01f` |  |
| landingCollisionDamageFactor | `float` | `1f` |  |
| takeoffGizmoOrder | `float` |  |  |
| landGizmoOrder | `float` |  |  |
| autoLandGizmoOrder | `float` |  |  |
| formationSpacing | `float` | `-1f` |  |
| formationExtraSpacing | `float` | `1f` |  |
| formationMaxColumns | `int` |  |  |
| flightDrawScale | `float` | `1.15f` |  |
| flightJitterAmplitude | `Vector2` | `new Vector2(0.04f, 0.04f)` |  |
| flightJitterTargetIntervalTicks | `int` | `90` |  |
| flightJitterSmoothTimeTicks | `float` | `45f` |  |
| flightJitterMaxSpeed | `float` | `0.004f` |  |
| flightAngleJitterAmplitude | `float` |  |  |
| flightAngleJitterTargetIntervalTicks | `int` | `90` |  |
| flightAngleJitterSmoothTimeTicks | `float` | `45f` |  |
| flightAngleJitterMaxSpeed | `float` | `0.08f` |  |
| textureMode | `AircraftTextureMode` |  |  |
| takeoffSoundDef | `SoundDef` |  |  |
| landingSoundDef | `SoundDef` |  |  |
| engineSoundDef | `SoundDef` |  |  |
| bodyAltitudeOffset | `float` |  |  |
| drawShadow | `bool` | `true` |  |
| shadowTexturePath | `string` |  |  |
| shadowScale | `float` | `1f` |  |
| shadowAlpha | `float` | `0.35f` |  |
| shadowOffsetX | `float` | `0.45f` |  |
| shadowOffsetZ | `float` | `-0.45f` |  |
| syncShadowWithSun | `bool` | `true` |  |
| shadowSunOffsetFactor | `float` | `0.08f` |  |
| shadowSunStretchFactor | `float` | `0.04f` |  |
| shadowMaxStretch | `float` | `1.8f` |  |
| rotors | `List<AircraftRotorProperties>` | `new List<AircraftRotorProperties>()` |  |
| effects | `List<AircraftEffectProperties>` | `new List<AircraftEffectProperties>()` |  |
| weapons | `List<AircraftWeaponProperties>` | `new List<AircraftWeaponProperties>()` |  |

#### `VTOLSupplemental.FixedWing.CompProperties_VtolAirborneMoveBlocker`

Kind: comp. File: `Source/VTOLSupplemental/FixedWing/CompProperties_VtolAirborneMoveBlocker.cs`.

No fields: it is a marker.

#### `VTOLSupplemental.FixedWing.FixedWingAttackRunExtension`

Kind: def extension. File: `Source/VTOLSupplemental/FixedWing/FixedWingAttackRun.cs`.

Put on a VehicleTurretDef to let a fixed-wing aircraft fly attack runs with it: a box the player places anywhere on the map, which the aircraft lines up on and fires through.

| Field | Type | Default | Notes |
|---|---|---|---|
| runType | `FixedWingAttackRunType` |  |  |
| boxLength | `float` | `20f` | Strafe: box size in cells, along and across the run. |
| boxWidth | `float` | `4f` |  |
| aimDistance | `float` | `10f` | Strafe: how far ahead of the aircraft the guns start their sweep. |
| sweepTicks | `int` | `30` | Strafe: ticks the sweep takes to walk from the near end of the box to the far end, one round per cell. |
| releaseDistance | `float` | `6f` | Bomb: cells before each aim point at which a bomb is released, so it falls forward onto it. |
| bombSpacing | `float` | `8f` | Bomb: cells between the aim points of neighbouring bombs, side by side across the run. |
| bombsPerSalvo | `int` |  | Bomb (18u): bombs released together in each salvo. 0 (the default) drops the whole rack at once, side by side. Above 0, the rack goes in salvos of this many, side by side and bombSpacing apart, one salvo after another salvoSpacing apart down the run, so the bombs walk along the target. |
| salvoSpacing | `float` | `8f` | Bomb (18u): cells between the aim lines of successive salvos, along the run. |
| blastRadius | `float` |  | Bomb: radius of the drawn blast rings; 0 uses the projectile's explosion radius. |
| previewScale | `float` | `1f` | Bomb: size of the run preview's lines, brackets, chevrons and reticles (1 = the A-10/Su-25's). A big bomber's run is two or three times as large, so the player zooms out to see it and the marks need to grow with it. |
| primaryMunition | `bool` | `true` | 19c: a primary munition. When every primary weapon is empty the aircraft returns to base (or, at home, lands). True by default for every attack-run weapon: bombs, and future rockets. Set false for weapons that shouldn't end a sortie, such as the Typhoon's cannons. Turrets without an attack-run extension never count. |
| leadIn | `float` | `15f` | Straight flight before the box, so the aircraft is lined up when it starts firing. |
| runOut | `float` | `4f` | 18u: straight flight past the far end of the run before turning to circle it. Bomb runs with a slowed fall need enough to stay clear of the last bombs until they burst. |
| releaseModes | `List<FixedWingReleaseMode>` | `new List<FixedWingReleaseMode>()` | 19h: bomb turrets only. The release mode of each of the turret def's fireModes, in order, so the widget's fire-mode selector switches between them. Empty: every fire mode is FullLoad. A turret whose only mode is Dive (the Typhoon, dive bombers) can only dive-bomb. |
| diveRunUp | `float` | `50f` | 19h dive: straight run-up before the target, climbing until the dive starts. Long, and predictable. |
| diveLength | `float` | `16f` | 19h dive: the dive itself, the last cells of the run-up; it releases diveReleaseDistance before the target. |
| diveReleaseDistance | `float` | `5f` | 19h dive: release this many cells before the target, low in the dive. |
| diveRunOut | `float` | `22f` | 19h dive: straight pull-out past the target, so the aircraft is clear before its bombs burst. |
| diveClimbScale | `float` | `1.6f` | 19h dive: sprite scale at the top of the climb, and at the bottom of the dive (1 = normal flight). |
| diveBottomScale | `float` | `0.85f` |  |
| diveSpeedFactor | `float` | `1.35f` | 19h dive: airspeed in the dive, as a multiple of orbitSpeed. |
| diveSpread | `float` | `1f` | 19h dive: bombs land within this many cells of the target. |
| diveFallTicks | `int` | `45` | 19h dive: ticks from release to burst, overriding the projectile's slowed fall for dive releases (straight, steep). Choose it so dive speed x diveFallTicks - diveReleaseDistance clears blast radius + half the aircraft's length. |
| diveBombsPerPass | `int` |  | 19h dive: bombs per dive. 0 (default) drops everything aboard on the one target. |
| diveSalvo | `bool` |  | 19m dive: released together with every other diveSalvo weapon aboard, whichever of them started the dive (the Dauntless's centreline and wing bombs). They fall on the starting weapon's diveFallTicks. |

#### `VTOLSupplemental.FixedWing.CompProperties_VsfFireBlowout`

Kind: comp. File: `Source/VTOLSupplemental/FixedWing/FixedWingFire.cs`.

No fields: it is a marker.

#### `VTOLSupplemental.FixedWing.GroundRearmExtension`

Kind: def extension. File: `Source/VTOLSupplemental/FixedWing/FixedWingGroundRearm.cs`.

Ported from the Hind Helicopter Gunship mod (same author). Marks a vehicle as rearmed on the ground only. Ammunition is never drawn from cargo: colonists carry it from the colony's storage into the magazines of the landed vehicle.

No fields: it is a marker.

#### `VTOLSupplemental.FixedWing.PropWashExtension`

Kind: def extension. File: `Source/VTOLSupplemental/FixedWing/FixedWingPropWash.cs`.

19i: prop wash for fixed-wing aircraft, after the Hind's and Mongoose's rotor wash, but blown aft from each propeller instead of outward from a mast. Put on the vehicle def's modExtensions. With no sources listed, the AircraftProperties rotors (drawn propellers) are used.

| Field | Type | Default | Notes |
|---|---|---|---|
| sources | `List<Vector2>` | `new List<Vector2>()` | Propeller positions in cells from the vehicle centre, nose up (x starboard, y forward). |
| length | `float` | `4f` | How far aft of a propeller puffs start, in cells (the slipstream). |
| spread | `float` | `22f` | Half-angle of the slipstream cone, degrees either side of dead aft. |
| intensity | `float` | `1f` | Overall density multiplier. |
| wheelDust | `bool` | `true` | Dust kicked up by the wheels on the take-off roll and the landing rollout, and the touchdown puff. |

#### `VTOLSupplemental.FixedWing.FixedWingProperties`

Kind: def extension. File: `Source/VTOLSupplemental/FixedWing/FixedWingProperties.cs`.

Marks an aircraft as fixed-wing and holds its runway and flight numbers. Speeds are cells per tick, turn rates degrees per tick. An aircraft without this extension flies like a VTOL helicopter.

| Field | Type | Default | Notes |
|---|---|---|---|
| runwayLength | `int` | `40` |  |
| runwayWidth | `int` | `7` |  |
| groundAcceleration | `float` | `0.003f` |  |
| rotateSpeed | `float` | `0.30f` |  |
| minAirspeed | `float` | `0.28f` |  |
| cruiseSpeed | `float` | `0.45f` |  |
| maxSpeed | `float` | `0.60f` |  |
| airAcceleration | `float` | `0.004f` |  |
| maxTurnRate | `float` | `2f` |  |
| orbitRadius | `float` | `16f` |  |
| orbitSpeed | `float` | `0.40f` |  |
| orbitClockwise | `bool` | `true` |  |
| climbTicks | `int` | `120` |  |
| approachLength | `float` | `30f` |  |
| approachSpeed | `float` | `-1f` | 03u: airspeed on final approach (cells a tick); 0 or less = the old rule, max(minAirspeed, rotateSpeed). A heavy jet lands slower than it rotates, and needs the slower approach to settle onto the glide in time. |
| ApproachSpeed | `float` | `> approachSpeed > 0f ? Mathf.Max(minAirspeed, approachSpe...` |  |
| landingRolloutCells | `float` |  | 03k (short rollout, from the Prowler): stop this many cells after touchdown instead of braking over the whole runway (0 = the whole runway). Mechanic VSF_ShortRolloutAndRoughFieldGear. |
| roughFieldGearNode | `string` |  | 03k (rough-field gear, from the Su-25): with this upgrade node fitted, runway cells may be dry natural ground colonists can walk on (soil, gravel, sand), not only floors or smoothed stone. Marsh, mud and water still don't count. Empty = no such gear. Mechanic VSF_ShortRolloutAndRoughFieldGear. |
| brakeDeceleration | `float` | `0.005f` |  |

#### `VTOLSupplemental.FixedWing.FloatWakeExtension`

Kind: def extension. File: `Source/VTOLSupplemental/FixedWing/FloatWake.cs`.

| Field | Type | Default | Notes |
|---|---|---|---|
| floats | `List<float>` | `new List<float>()` | Each float's centreline, in cells from the vehicle centre (x starboard). |
| bow | `float` | `2f` | Float bow and stern, in cells from the vehicle centre (nose +). |
| stern | `float` | `-2f` |  |
| width | `float` | `0.7f` | Float width in cells. |
| upgradeNode | `string` |  | Only while this upgrade node is fitted (the floats upgrade). Empty: always. |
| intensity | `float` | `1f` | Overall strength of the wake, foam and white water. |
| idleRingSeconds | `float` | `1.1f` | Seconds between ripple rings per float while afloat and still with the engines running; and shut down (0: none). |
| parkedRingSeconds | `float` | `3.5f` |  |
| ringSize | `float` | `1.3f` | Starting size of those rings (a pawn wading makes 0.6). |

#### `VTOLSupplemental.FixedWing.Mechanics.CompProperties_FwaBombCookOff`

Kind: comp. File: `Source/VTOLSupplemental/FixedWing/Mechanics/BombCookOff.cs`.

a stored bomb that is set on fire or badly damaged cooks off and goes off as it would on a bombing run. Fire damage, or any hit that leaves it at or below startWickHitPointsPercent, lights a short fuse (wickTicks, with a hiss, sparks and a warning); destroying it outright sets it off at once. It then bursts like : a cluster bomb scatters its bomblets over its oval (pointed any way), any other bomb makes that projectile's explosion, one for each bomb in the stack. A stack of cluster bombs bursts as a single bomb. On the cluster bomb item (Defs) and the 500 lb bomb item (Patches/VSFW_BombCookOff.xml).

| Field | Type | Default | Notes |
|---|---|---|---|
| projectile | `ThingDef` |  |  |
| startWickHitPointsPercent | `float` | `0.7f` |  |
| wickTicks | `IntRange` | `new IntRange(90, 180)` |  |

#### `VTOLSupplemental.FixedWing.Mechanics.FwaExtraAmmoExtension`

Kind: def extension. File: `Source/VTOLSupplemental/FixedWing/Mechanics/BombParts.cs`.

a turret whose rounds need more than one material. The turret's own ammunition is the main material (steel); each round also takes these. Ported from the Prowler's MissileParts.cs (from the Harrier's BombParts.cs). Under Combat Extended the bombs will be crafted items.

| Field | Type | Default | Notes |
|---|---|---|---|
| perRound | `List<ThingDefCountClass>` | `new List<ThingDefCountClass>()` |  |

#### `VTOLSupplemental.FixedWing.Mechanics.FwaCollisionExtension`

Kind: def extension. File: `Source/VTOLSupplemental/FixedWing/Mechanics/CombatExtended.cs`.

Combat Extended gives every Vehicle Framework vehicle a collision width of one cell, so a bullet only connects with a 1x1 box at the centre and passes through the rest of the airframe. The A-10 gets a wider box (as the Harrier and the Hind do). The box is square and centred where the vehicle is drawn.

| Field | Type | Default | Notes |
|---|---|---|---|
| width | `float` | `7f` |  |

#### `VTOLSupplemental.FixedWing.Mechanics.FwaOneOuterPartExtension`

Kind: def extension. File: `Source/VTOLSupplemental/FixedWing/Mechanics/CombatExtended.cs`.

The cockpit cell lies inside the airframe's outline. Vehicle Framework picks one outer part per hit, weighted by hitWeight; Combat Extended hits every outer part on the cell in turn, favouring the lighter one. With this, CE hits one outer part per cell too, chosen as Vehicle Framework does (from the Hind).

No fields: it is a marker.

#### `VTOLSupplemental.FixedWing.Mechanics.AircraftMechanics`

Kind: def extension. File: `Source/VTOLSupplemental/FixedWing/Mechanics/MechanicsCore.cs`.

VTOL & Fixed-Wing Framework 20d: the shared aircraft mechanics' settings (hits, damage, crashes, cook-off, effects), ported from the A-10 (zzzv) with its values as defaults. Put one on a vehicle def's modExtensions to retune it; a fixed-wing framework aircraft without one gets the defaults (MechanicsSetup). Cells from the body centre: x starboard, y (z) forward.

| Field | Type | Default | Notes |
|---|---|---|---|
| engineComponentKeys | `List<string>` | `new List<string> { "Engine" }` | The engines (component keys). Two on the Warthog: it can taxi and fly on either one. |
| frontNozzles | `List<Vector2>` | `new List<Vector2>()` |  |
| rearNozzles | `List<Vector2>` | `new List<Vector2>()` |  |
| nozzleFlameSize | `float` | `0.7f` |  |
| plumeBack | `float` | `0.35f` | How far behind each rear nozzle the glow sits: plumeBack at idle plus plumeBackPerThrottle at full power (cells). The Harrier's 0.35 + 0.4 put the A-10's glow under its tailplane, so the A-10 keeps it right at the exhaust, in the gap before the tail. |
| plumeBackPerThrottle | `float` | `0.4f` |  |
| nozzleGlowSize | `float` | `0f` | The size of the dull glow on each rear nozzle (0 = none). |
| nozzleGlowAlpha | `float` | `0.4f` | Strength of that glow at full power (0 to 1). |
| groundGlowFactor | `float` | `0.8f` | Nozzle glow brightness, as a share of the base glow: on the ground with the engines running (idling, taxiing, spooling), on the take-off roll, and in the air (climb-out, flight, landing). |
| takeoffRollGlowFactor | `float` | `1.15f` |  |
| flightGlowFactor | `float` | `1f` |  |
| shimmerLength | `float` | `0f` | How far the heat shimmer trails behind each rear nozzle, in cells (0 = none). |
| shimmerWidth | `float` | `0.6f` | The shimmer's width just behind the nozzle; it spreads to about twice this at its end. |
| shimmerAlpha | `float` | `0.25f` | Strength of the shimmer at full power (0 to 1). |
| washRadius | `float` | `3.5f` |  |
| washIntensity | `float` | `1f` |  |
| roughLandingDamageFactor | `float` | `2f` | Multiplies the framework's rough-landing hull damage (touchdown and trees in the rollout). |
| roughLandingWrecksEngine | `bool` | `true` | A rough landing leaves the engine at 0 health, to be repaired before the aircraft can taxi or fly. |
| hitSpreadChance | `float` | `0.4f` | From the Prowler (with and without CE): chance a hit goes to a component other than the airframe (HitSpread.cs); 0 = Vehicle Framework's own rule. |
| hitSpreadBodyKey | `string` | `"Body"` |  |
| strayHitMask | `List<string>` |  | Without CE, a shot at the jet that rolls a miss still hits it when it is aimed into a cell the drawn airframe covers, with that cell's cover as the chance (StrayHits.cs). One row per cell, nose row first, a digit 0 (none) to 9 (all) per cell; centred on the sprite (ArtSource/stray_mask.py). |
| strayHitFactor | `float` | `1f` |  |
| defaultStrayCover | `float` | `0.5f` | 20d: without a strayHitMask, the cover of every footprint cell (0 = no stray hits). |
| lowTechImmuneUpTo | `RimWorld.TechLevel` | `RimWorld.TechLevel.Medieval` | Without CE, hits from weapons of this tech level or below (and bare hands) do nothing; Undefined turns it off. |
| roughLandingBlastRadius | `float` | `1.9f` | The small explosion on a rough touchdown (radius in cells; blast damage to things nearby, not the jet). |
| roughLandingBlastDamage | `int` | `8` |  |
| roughLandingFireChance | `float` | `1f` | Chance of a small fuel fire at the touchdown point (1 = always) and its size. |
| roughLandingFireSize | `float` | `0.5f` |  |
| oneEngineSpeedFactor | `float` | `0.8f` |  |
| engineSmokeBelow | `float` | `0.5f` |  |
| engineFireBelow | `float` | `0.2f` |  |
| airframeSmokeBelow | `float` | `0.5f` |  |
| airframeHeavyBelow | `float` | `0.35f` |  |
| crashRadius | `float` | `2.9f` |  |
| crashDamage | `int` | `30` |  |
| crashFireChance | `float` | `0.8f` |  |
| crashLandingHullDamage | `float` | `0.15f` | Hull damage of a crash landing after the cockpit is lost, as a fraction of the jet's hit points. |
| crashLandingPartDamageMin | `float` | `0.2f` | Share of its full health every working part loses in a crash landing (a random amount between the two). |
| crashLandingPartDamageMax | `float` | `0.3f` |  |
| cockpitComponentKey | `string` | `"Cockpit"` |  |
| pacifistsOffWeaponSeats | `bool` | `true` | 20d (Prowler 06zg): pawns incapable of violence can't take a gunner's seat (CrewSeats.cs). |
| standardLoadoutNode | `string` |  | 20d (A-10 Cannon Only): the upgrade node that counts as fitted when no other loadout is (UpgradeTree.cs). |
| armourFuelNodes | `List<string>` | `new List<string>()` | 20d (A-10/Harrier Plasteel Armour): upgrade nodes that raise local-map fuel burn by armourFuelFactor (ArmourFuel.cs). |
| armourFuelFactor | `float` | `1.15f` |  |
| cookOffComponentKey | `string` | `"Body"` |  |
| cookOffBelow | `float` | `0.2f` |  |
| cookOffTicks | `int` | `360` |  |
| cookOffRadius | `float` | `4.9f` |  |
| cookOffDamage | `int` | `40` |  |
| cookOffFireChance | `float` | `0.5f` |  |
| cookOffBlastDamage | `int` | `8` |  |
| cookOffCrewHits | `IntRange` | `new IntRange(1, 3)` | Hits taken by crew thrown clear when it blows up in the air. |
| cookOffCrewDamage | `FloatRange` | `new FloatRange(4f, 10f)` |  |

#### `VTOLSupplemental.FixedWing.Mechanics.CompProperties_AircraftMechanics`

Kind: comp. File: `Source/VTOLSupplemental/FixedWing/Mechanics/MechanicsCore.cs`.

No fields: it is a marker.

#### `VTOLSupplemental.FixedWing.Mechanics.TargetedStrafeExtension`

Kind: def extension. File: `Source/VTOLSupplemental/FixedWing/Mechanics/TargetedStrafe.cs`.

Targeted strafe: the cannon run is placed on a target, not on ground cells. The box runs through the target, cellsBefore cells short of it and cellsAfter beyond (the run's boxLength is the sum plus the target's own cell), and follows the target while the aircraft lines up; it is locked once the guns start firing.

| Field | Type | Default | Notes |
|---|---|---|---|
| cellsBefore | `int` | `5` |  |
| cellsAfter | `int` | `5` |  |
| shellsPerRun | `int` | `0` | Shells a pass. The flight code fires one shell into each cell of the path; the rest are fired into the same cells, spread as evenly as they go (50 over 11 cells: 4 or 5 a cell). 0 = one a cell. |
| aimAtTargetRadiusCE | `float` | `1.6f` | under Combat Extended, shells fired into a cell within this distance of the target are aimed at the target itself (CE aims them at its body, as an aimed shot), the rest at the ground of their cell. 0 = off. |
| trackDuringSweepLateralCE | `float` | `0.75f` | Under CE the path keeps following the target while the guns fire: fully along the run line, and up to this far either side of the line it had when firing began (the flight code only fires while the aircraft is within a cell of its run line). Below 0 = locked when the guns open, as in vanilla. |
| minLead | `float` | `10f` | StrafeTiming: cells nearer than this to the aircraft's centre are never fired at (the nose is about 4.5 cells ahead of it); with the target nearer before the guns open, the aircraft goes round. |
| lineUpAngle | `float` | `5f` | StrafeTiming: the guns fire only while the nose is within this many degrees of both the run heading and the next cell to fire at (the flight code alone allows 15). |
| lineUpOffset | `float` | `1f` | .and the aircraft is within this many cells of the run line (the flight code's own test is 1). |
| reaimMoved | `float` | `1.5f` | StrafeReaim: once the target has moved this many cells since the run's heading was set, the heading is picked again if another works clearly better from where the aircraft is. 0 = keep the placed heading. |
| maxLead | `float` | `12f` | StrafeReaim: before the guns open, the run is aimed where a moving target will be when the shells reach it, at most this many cells ahead of it. 0 = aim at the target as it is. |

#### `VTOLSupplemental.FixedWing.Mechanics.EitherOrLinesExtension`

Kind: def extension. File: `Source/VTOLSupplemental/FixedWing/Mechanics/UpgradeTree.cs`.

Put on an UpgradeTreeDef: the upgrades tab shows which nodes rule each other out (each lists the other in disableIfUpgradeNodesEnabled). Ported from the Prowler. A pair gets a dashed link with an "OR" tag. A set of three or more that all rule each other out (the loadouts) gets a dashed frame round the whole set with a "choose one" tag, and "OR" links only between neighbours in the same row, so the tab doesn't fill with diagonals. Styled apart from Vehicle Framework's solid prerequisite lines.

| Field | Type | Default | Notes |
|---|---|---|---|
| color | `Color` | `new Color(0.67f, 0.59f, 0.35f)` |  |
| width | `float` | `2f` |  |
| dash | `float` | `6f` |  |
| gap | `float` | `4f` |  |
| label | `string` | `"OR"` |  |
| groupLabel | `string` | `"CHOOSE ONE"` |  |
| framePadding | `float` | `12f` |  |
| fittedLabel | `string` | `"FITTED"` | Tag and border colour on the fitted node; empty turns the mark off. |
| fittedColor | `Color` | `new Color(1f, 0.82f, 0.35f)` |  |

#### `VTOLSupplemental.FixedWing.FixedWingEdgeExtension`

Kind: def extension. File: `Source/VTOLSupplemental/FixedWing/Ported/PortedCore.cs`.

Map-edge flight settings. Every fixed-wing aircraft gets the edge handling; this only changes the margin.

| Field | Type | Default | Notes |
|---|---|---|---|
| flightMargin | `int` |  | Cells between the aircraft's centre and the map edge while it flies (0 = half its size, the framework's usual). A small margin lets up to half the aircraft hang past the edge to finish a pass (the C-130: 1). |

#### `VTOLSupplemental.FixedWing.AirLightingExtension`

Kind: def extension. File: `Source/VTOLSupplemental/FixedWing/Ported/PortedCore.cs`.

Even lighting and a smooth shadow over mountains and fog.

| Field | Type | Default | Notes |
|---|---|---|---|
| shadowSampleSpan | `float` | `0.7f` | Fraction of the shadow's drawn size sampled for roofs (the airframe is narrower than its texture). |
| shadowSamples | `int` | `7` |  |
| shadowFadePerSecond | `float` | `1.5f` | How fast the shadow fades in or out, in full fades a second. |
| evenLighting | `bool` | `true` |  |
| smoothShadow | `bool` | `true` |  |

#### `VTOLSupplemental.FixedWing.WingClearanceExtension`

Kind: def extension. File: `Source/VTOLSupplemental/FixedWing/Ported/PortedCore.cs`.

Narrow runway: only the fuselage needs runway cells, the wings need the strip beside it clear of tall things.

| Field | Type | Default | Notes |
|---|---|---|---|
| wingSpan | `int` | `23` | Width in cells of the strip the wings sweep, centred on the runway. |
| tallFillPercent | `float` | `0.75f` | Buildings at least this full block the wings (walls 1.0, sandbags 0.65, tables 0.4). |
| wingAftAlong | `int` | `0` | Where the wing zone starts, in cells ahead of the aircraft's centre: the wings' trailing edge. |

#### `VTOLSupplemental.FixedWing.CrashFireExtension`

Kind: def extension. File: `Source/VTOLSupplemental/FixedWing/Ported/PortedCore.cs`.

1-2 real fires on the airframe after a crash landing.

| Field | Type | Default | Notes |
|---|---|---|---|
| fires | `IntRange` | `new IntRange(1, 2)` |  |
| startSize | `FloatRange` | `new FloatRange(0.45f, 0.75f)` |  |
| maxSize | `float` | `1.4f` |  |
| fuel | `float` | `0.5f` | Fuel the aircraft gives a fire (as a thing's flammability): growth per 150 ticks = 0.0825 x this. |
| damageBase | `float` | `4f` | Flame damage to the part under the fire every 150 ticks: base + perSize x fire size. |
| damagePerSize | `float` | `6f` |  |
| armorPenetration | `float` | `2f` |  |
| spots | `List<Vector2>` | `new List<Vector2> { new Vector2(-5.7f, 2.4f), new Vector2...` | Spots a fire can start, in cells (x to starboard, y forward) at referenceDrawSize; scaled with the sprite. |
| referenceDrawSize | `float` | `24.13f` |  |

#### `VTOLSupplemental.FixedWing.PropellerExtension`

Kind: def extension. File: `Source/VTOLSupplemental/FixedWing/Ported/PortedCore.cs`.

Edge-on spinning propellers drawn from the framework's rotor spin.

| Field | Type | Default | Notes |
|---|---|---|---|
| offsets | `List<Vector2>` | `new List<Vector2>()` | Hub positions, cells from the body centre (x starboard, y forward), as drawn at full size. |
| drawSize | `float` | `2.262f` |  |
| sharpPath | `string` | `"VSF/FixedWing/Props/Sharp_"` |  |
| sharpFrames | `int` | `12` |  |
| blurPath | `string` | `"VSF/FixedWing/Props/Blur_"` |  |
| blurFrames | `int` | `6` |  |
| smoothPath | `string` | `"VSF/FixedWing/Props/Blur_Smooth"` |  |
| smoothBetween | `FloatRange` | `new FloatRange(0.8f, 0.97f)` | The steady band takes over from the cycling blur between these spin factors. |
| degreesPerTick | `float` | `40f` | Degrees of propeller turn per tick at full spin (the framework's spin factor, 0 to 1, each tick). |
| blurBetween | `FloatRange` | `new FloatRange(0.35f, 0.75f)` | The blur takes over between these spin factors. |
| altitudeOffset | `float` | `0.05f` |  |
| colourTint | `bool` | `true` | Tint the blades by the sky in colour (true) or by brightness only (the Twin Otter's original look). |

#### `VTOLSupplemental.FixedWing.LandingRollExtension`

Kind: def extension. File: `Source/VTOLSupplemental/FixedWing/Ported/PortedCore.cs`.

Landing roll: hold most of the speed after touchdown, then brake firmly over the last part.

| Field | Type | Default | Notes |
|---|---|---|---|
| holdSpeedFactor | `float` | `0.8f` | Share of the touchdown speed still there when the firm braking starts. |
| brakeShare | `float` | `0.33f` | Share of the roll (from touchdown to the stop) spent on the firm braking at the end. |

#### `VTOLSupplemental.FixedWing.StrafeOverWallsExtension`

Kind: def extension. File: `Source/VTOLSupplemental/FixedWing/Ported/StrafeOverWalls.cs`.

On an aircraft def: its run shots pass over walls, with a little cover.

| Field | Type | Default | Notes |
|---|---|---|---|
| coverChance | `float` | `0.25f` |  |

#### `VTOLSupplemental.FixedWing.BombFallExtension`

Kind: def extension. File: `Source/VTOLSupplemental/FixedWing/Projectile_HeavyBomb.cs`.

18u: put on a bomb projectile's ThingDef to slow its fall. The bomb takes fallTicks to reach its aim point, easing out with easePower (1 is a steady speed, 3 leaves fast and arrives slowly). It leaves at easePower x distance / fallTicks cells a tick, so match that to the aircraft's run speed and set the run's releaseDistance to speed x fallTicks / easePower; the aircraft is then speed x fallTicks - releaseDistance cells past when it bursts.

| Field | Type | Default | Notes |
|---|---|---|---|
| fallTicks | `int` | `84` |  |
| easePower | `float` | `3f` |  |

#### `VTOLSupplemental.FixedWing.VtolCrewTransferProperties`

Kind: def extension. File: `Source/VTOLSupplemental/FixedWing/VtolCrewTransferProperties.cs`.

| Field | Type | Default | Notes |
|---|---|---|---|
| showDisembarkCrewGizmo | `bool` | `true` |  |
| showBoardNearbyGizmo | `bool` | `true` |  |
| boardNearbyRangeType | `VtolBoardNearbyRangeType` |  |  |
| boardNearbyRadius | `float` | `8f` |  |
| boardNearbyExpandVehicleRectBy | `int` | `2` |  |
| boardNearbyAllowHumanlikes | `bool` | `true` |  |
| boardNearbyAllowAnimalsInPassengerRoles | `bool` |  |  |
| boardNearbyAllowMechanoidsInPassengerRoles | `bool` |  |  |

#### `VTOLSupplemental.FixedWing.VtolVehicleGizmoExtension`

Kind: def extension. File: `Source/VTOLSupplemental/FixedWing/VtolVehicleGizmoExtension.cs`.

| Field | Type | Default | Notes |
|---|---|---|---|
| order | `float` |  |  |

### Fixed-wing role conversions (from the C-130 & C-295)

#### `VTOLSupplemental.Roles.CompProperties_Airdrop`

Kind: comp. File: `Source/VTOLSupplemental/Roles/Airdrop.cs`.

| Field | Type | Default | Notes |
|---|---|---|---|
| passengerRoles | `List<string>` | `new List<string> { "Passenger" }` |  |
| loadmasterRole | `string` | `"Loadmaster"` | The seat whose crewman runs the drop; empty for none needed. |
| loadSpacing | `float` | `1f` | Gap between two loads along the drop line (cells): more loads than fit go on another pass. |
| minLength | `float` | `4f` | The drop line: at least this long; a plain click makes one this long per load, up to clickLength. |
| clickLength | `float` | `24f` |  |
| leadIn | `float` | `20f` | Straight flight before and after the drop line (cells), to line up and to pull away. |
| runOut | `float` | `15f` |  |
| lookahead | `float` | `8f` | How far ahead on the line the aircraft steers for (cells). |
| onLine | `float` | `3f` | Loads go out only while this close to the line (cells) and this well lined up (degrees). |
| onHeading | `float` | `25f` |  |
| maxMissedPasses | `int` | `3` | Passes in a row with nothing dropped before the drop is given up. |
| scatter | `float` | `1.6f` | Unused since 04w (loads now land on their spot of the drop line); kept so older defs still load. |
| freeFallScatter | `float` | `0.8f` |  |
| pawnExitAft | `float` | `3f` | Where loads leave the aircraft, cells behind its centre at referenceDrawSize (scaled with the sprite): pawns from the paratroop doors aft of the wing, cargo off the rear ramp (2026-12-05: cargo centred on the main cargo door). |
| cargoExitAft | `float` | `5f` |  |
| referenceDrawSize | `float` | `24.13f` |  |
| pawnWeave | `float` | `0.5f` | The weave of the drop line: loads land this far to alternate sides of it (one line, slight weave for pawns; a slightly staggered single line for cargo). |
| cargoWeave | `float` | `0.3f` |  |
| scatterRadius | `float` | `2f` | Each load lands anywhere within this many cells of its spot, evenly over a disc (2026-12-05: up to 2 tiles from the intended drop location). |
| riskCapacity | `float` | `0.75f` |  |
| injuryChance | `float` | `0.25f` |  |
| injuryDamage | `FloatRange` | `new FloatRange(5f, 9f)` |  |
| draftOnLanding | `bool` | `true` |  |
| crateChuteDef | `ThingDef` |  |  |
| pawnChuteDef | `ThingDef` |  |  |
| freeFallDef | `ThingDef` |  |  |
| prisonerFallDef | `ThingDef` |  | Pawns without parachutes (named for its first use, prisoners). |
| iconPath | `string` | `"VSF/Roles/UI/AirdropCargo"` |  |
| pawnIconPath | `string` | `"VSF/Roles/UI/AirdropPawns"` |  |
| cargoChutesIconPath | `string` | `"VSF/Roles/UI/ChutesCargo"` |  |
| pawnChutesIconPath | `string` | `"VSF/Roles/UI/ChutesPawns"` |  |

#### `VTOLSupplemental.Roles.HerculesBuildTerrainExtension`

Kind: def extension. File: `Source/VTOLSupplemental/Roles/BuildTerrain.cs`.

| Field | Type | Default | Notes |
|---|---|---|---|
| fuselageWidth | `int` | `7` | Cells across the wing axis, centred, that need the def's own terrain affordance. |
| wingAffordance | `TerrainAffordanceDef` |  | What the rest of the footprint (the wings) needs. |

#### `VTOLSupplemental.Roles.CompProperties_HerculesDev`

Kind: comp. File: `Source/VTOLSupplemental/Roles/DevButtons.cs`.

| Field | Type | Default | Notes |
|---|---|---|---|
| prisonerKind | `string` | `"Tribal_Warrior"` |  |

#### `VTOLSupplemental.Roles.CompProperties_DrumRelease`

Kind: comp. File: `Source/VTOLSupplemental/Roles/DrumRelease.cs`.

| Field | Type | Default | Notes |
|---|---|---|---|
| minRadius | `float` | `2f` |  |
| maxRadius | `float` | `6f` |  |

#### `VTOLSupplemental.Roles.HerculesSweepExtension`

Kind: def extension. File: `Source/VTOLSupplemental/Roles/Gunship.cs`.

On a gunship turret def: each burst sweeps across the target, sweepCells to either side (vanilla only).

| Field | Type | Default | Notes |
|---|---|---|---|
| sweepCells | `float` | `1f` |  |

#### `VTOLSupplemental.Roles.CompProperties_Gunship`

Kind: comp. File: `Source/VTOLSupplemental/Roles/Gunship.cs`.

| Field | Type | Default | Notes |
|---|---|---|---|
| upgradeKey | `string` | `"Hercules_GunshipConversion"` |  |
| gunshipRetexture | `RetextureDef` |  |  |
| sprayerKey | `string` | `"Hercules_SprayerConversion"` | The sprayer conversion's paint (the transport's own, with the spray booms on the wings). |
| sprayerRetexture | `RetextureDef` |  |  |
| paints | `List<string>` | `new List<string>()` | 05w paint schemes (2026-12-06): node Hercules_Paint<scheme>, retextures Hercules_Retexture_<Transport/Gunship/Sprayer>_<scheme>; Grey (no entry) is the def's own body. |
| paintNodePrefix | `string` | `"Hercules_Paint"` |  |
| paintRetexturePrefix | `string` | `"Hercules_Retexture_"` | Paint retextures: <prefix><Transport/Gunship/Sprayer>_<scheme> (Kingfisher: C295_Retexture_). A gunship with no retexture of its own in a scheme wears the transport's (the Kingfisher's guns sit in its own doors). |
| standardNodes | `List<string>` | `new List<string> { "Hercules_StandardCabin" }` | 05x (2026-12-06): nodes fitted whenever nothing that rules them out is (the Standard Cabin), as the Chinook's troop seats; the framework's one standard-loadout slot already holds the Grey paint. |
| minRadius | `float` | `30f` | Orbit radius (cells), dragged out when the orbit is placed (2026-12-05, option A): held between minRadius (about the tightest turn at orbit speed) and maxRadius; a plain click keeps the last one. |
| maxRadius | `float` | `70f` |  |
| defaultRadius | `float` | `40f` |  |
| orbitRadii | `List<float>` | `new List<float> { 18f, 26f, 34f }` | Old fixed sizes (tight, standard, wide): only to carry a saved size over to a radius. |
| iconPath | `string` | `"VSF/Roles/UI/GunshipOrbit"` |  |
| roeIconPath | `string` | `"VSF/Roles/UI/RulesOfEngagement"` |  |
| searchKey | `string` |  | Kingfisher Search and Rescue configuration (2026-12-15): with this node fitted the aircraft gets the same orbit as the gunship, named Search Orbit, its radius dragged out between searchMinRadius and searchMaxRadius (20 to 50 cells, 40 to start). No guns, so no rules of engagement. |
| searchMinRadius | `float` | `20f` |  |
| searchMaxRadius | `float` | `50f` |  |
| searchDefaultRadius | `float` | `40f` |  |
| searchIconPath | `string` | `"VSF/Roles/UI/SearchOrbit"` |  |

#### `VTOLSupplemental.Roles.HerculesTracerExtension`

Kind: def extension. File: `Source/VTOLSupplemental/Roles/Projectile_HerculesShell.cs`.

| Field | Type | Default | Notes |
|---|---|---|---|
| streakPath | `string` | `"VSF/Roles/Projectiles/TracerStreak"` |  |
| length | `float` | `2.4f` | Streak length and width in cells, how far behind the round's centre it starts, and its colour. |
| width | `float` | `0.22f` |  |
| behind | `float` | `0f` |  |
| color | `Color` | `new Color(1f, 0.62f, 0.28f, 0.9f)` |  |

#### `VTOLSupplemental.Roles.HerculesShellExtension`

Kind: def extension. File: `Source/VTOLSupplemental/Roles/Projectile_HerculesShell.cs`.

| Field | Type | Default | Notes |
|---|---|---|---|
| smokeEveryTicks | `int` | `1` | A puff of smoke every this many ticks, this big, drifting this fast, from this far behind the centre. |
| smokeSize | `FloatRange` | `new FloatRange(0.35f, 0.5f)` |  |
| smokeDrift | `float` | `0.12f` |  |
| smokeBehind | `float` | `0.4f` |  |
| smokeFleck | `FleckDef` |  |  |

#### `VTOLSupplemental.Roles.CompProperties_AnomalySensors`

Kind: comp. File: `Source/VTOLSupplemental/Roles/SearchAndRescue/AnomalySensors.cs`.

Two Anomaly add-ons for the Kingfisher's Search and Rescue configuration (2026-12-16a), both behind the Proximity detector research (taken from the vanilla proximity detector's own research at startup): - Proximity Detection Targeting System: invisible creatures within 25 cells of the aircraft are revealed (as a disruptor flare does), and with the searchlight's automatic targeting ticked the light swings onto the nearest one and the aircraft circles it at the Search Orbit's tightest radius (CompGunship.FollowOrbit). - Bioferrite Magnetic Emanation Warning System: with someone in the Detection System Operator seat (one of the passenger seats), a yellow message when an invisible creature appears anywhere on the map, and, while the aircraft is selected, arrows from it toward the general direction of each invisible creature.

| Field | Type | Default | Notes |
|---|---|---|---|
| targetingKey | `string` | `"C295_ProximityTargeting"` |  |
| warningKey | `string` | `"C295_EmanationWarning"` |  |
| operatorRole | `string` | `"DetectionOperator"` |  |
| targetingOperatorRole | `string` | `"TargetingOperator"` |  |
| revealRadius | `float` | `40f` | 16e: 40 (was 25) |
| revealInterval | `int` | `30` |  |
| scanInterval | `int` | `60` |  |
| ringRadius | `float` | `11f` | Arrows: where they start (cells from the centre), their length, and the bearing step they snap to. |
| arrowStart | `float` | `9f` |  |
| arrowLength | `float` | `4f` |  |
| arrowStep | `float` | `22.5f` |  |

#### `VTOLSupplemental.Roles.CompProperties_Searchlight`

Kind: comp. File: `Source/VTOLSupplemental/Roles/SearchAndRescue/CompProperties_Searchlight.cs`.

| Field | Type | Default | Notes |
|---|---|---|---|
| turretKey | `string` | `"searchlight"` | The searchlight turret on the vehicle def (C130Hercules.SearchlightTurret): it aims the light, with the arc (angleRestricted), range (turret def minRange/maxRange) and traverse speed (turret def rotationSpeed). |
| lightOffset | `Vector2` | `new Vector2(0f, 3.60f)` | The light, in cells from the vehicle centre, nose-up (x starboard, y forward), unscaled. Same point as the turret's renderProperties. |
| idleDistance | `float` | `15f` | How far out the spot rests with nothing to light, in cells. |
| spotRadius | `float` | `5f` | Radius of the lit spot, in cells: pawns inside it are dazzled. |
| slewSpeed | `float` | `1.2f` | How fast the spot runs in or out along the beam, cells per tick (the turret turns it sideways). |
| glowMoveInterval | `int` | `4` | Ticks between moves of the light on the ground (the glow grid recalculates around it each time). |
| dazzleInterval | `int` | `10` | Ticks between dazzle passes. |
| glowerDef | `ThingDef` |  |  |
| floodGlowerDef | `ThingDef` |  | 01h ("illuminate a wider area, like a floodlight"): a second, wide and dimmer glower on the spot, and a faint wash drawn round the pool. |
| floodRadius | `float` | `11f` |  |
| floodAlpha | `float` | `0f` |  |
| dazzleHediff | `HediffDef` |  |  |
| dazzleBodyHediff | `HediffDef` |  | 02g: whole-body hediff given and renewed with the eye hediffs (Moving x0.7). |
| dazzlePart | `BodyPartDef` |  |  |
| spotTexPath | `string` | `"VSF/Roles/Searchlight/SearchlightSpot"` |  |
| beamTexPath | `string` | `"VSF/Roles/Searchlight/SearchlightBeam"` |  |
| lightColor | `Color` | `new Color(1f, 0.97f, 0.88f)` |  |
| spotAlpha | `float` | `0.5f` |  |
| beamAlpha | `float` | `0.2f` |  |
| spotStretchAtRange | `float` | `0.35f` | The spot stretches along the beam the further out it lands (light striking the ground at a slant): this much longer than wide at full range. |
| drawFollowRate | `float` | `10f` | How quickly the drawn light catches up with the beam (per second): smooths the jumps from cell to cell as the beam slides along a wall (01h). |
| minWallPoolScale | `float` | `0.4f` | Against a wall the pool shrinks to fit (01l): no smaller than this fraction of its size, and up to this much brighter when fully tightened. |
| wallPoolBoost | `float` | `0.35f` |  |

#### `VTOLSupplemental.Roles.CompProperties_FlareRacks`

Kind: comp. File: `Source/VTOLSupplemental/Roles/SearchAndRescue/IlluminationFlares.cs`.

| Field | Type | Default | Notes |
|---|---|---|---|
| upgradeKey | `string` |  | The upgrade node that fits the racks (the Search and Rescue configuration). |
| plainCapacity | `int` | `24` |  |
| plainAmmoDef | `ThingDef` |  |  |
| ammoPerFlare | `int` | `4` |  |
| disruptorCapacity | `int` | `12` |  |
| packDefName | `string` | `"Apparel_DisruptorFlarePack"` | Anomaly's disruptor flare pack (looked up by name, so the mod loads without Anomaly). |
| plainFlareDef | `ThingDef` |  |  |
| disruptorFlareDef | `ThingDef` |  |  |
| spacing | `float` | `12f` | One flare every this many cells along the line (12). |
| lightRadius | `float` | `8f` | Light radius of a flare, for the drop preview (the flare's glower sets the real light). |
| clickFlares | `int` | `5` | A plain click lays a line for up to this many flares. |
| loadTicks | `int` | `120` |  |
| plainIconPath | `string` | `"VSF/Roles/UI/DropIlluminationFlares"` |  |
| disruptorIconPath | `string` | `"VSF/Roles/UI/DropDisruptorFlares"` |  |

#### `VTOLSupplemental.Roles.IlluminationFlareExtension`

Kind: def extension. File: `Source/VTOLSupplemental/Roles/SearchAndRescue/IlluminationFlares.cs`.

| Field | Type | Default | Notes |
|---|---|---|---|
| revealInvisible | `bool` |  | Anything invisible within revealRadius of the burning flare is shown (Anomaly; disruptor flares). |
| revealRadius | `float` | `8f` |  |
| fallTicks | `int` | `150` |  |
| fallHeight | `float` | `5f` |  |
| burnTicks | `int` | `7500` |  |
| fadeTicks | `int` | `600` |  |
| fireChance | `float` | `0.1f` |  |
| coreTexPath | `string` | `"VSF/Roles/Flares/IlluminationCore"` |  |
| haloTexPath | `string` | `"VSF/Roles/Flares/IlluminationHalo"` |  |
| coreColor | `Color` | `new Color(1f, 0.55f, 0.45f)` |  |
| haloColor | `Color` | `new Color(1f, 0.25f, 0.15f)` |  |
| coreSize | `float` | `0.7f` |  |
| haloSize | `float` | `3.2f` |  |
| haloAlpha | `float` | `0.55f` |  |
| outerColor | `Color` | `new Color(0.75f, 0.6f, 1f)` | A second, outer halo (the disruptor flare's violet one); alpha 0 for none. |
| outerSize | `float` | `5.5f` |  |
| outerAlpha | `float` | `0f` |  |
| lookLikeDef | `string` |  | Look like this vanilla thing (Anomaly's DisruptorFlare, 2026-12-15): its sprite is drawn, its glow colour is copied onto this flare's glower at startup, and its sparks effecter runs once the flare is down. |
| look | `ThingDef` |  |  |
| lookEffecter | `EffecterDef` |  |  |

#### `VTOLSupplemental.Roles.FreeFallExtension`

Kind: def extension. File: `Source/VTOLSupplemental/Roles/Skyfaller_FreeFall.cs`.

| Field | Type | Default | Notes |
|---|---|---|---|
| highScale | `float` | `0.4f` |  |
| shadowOffset | `float` | `0.6f` |  |
| shadowAlpha | `float` | `0.4f` |  |
| tumbleDegreesPerTick | `float` | `9f` |  |
| damageRange | `FloatRange` | `new FloatRange(0.2f, 0.6f)` |  |
| fragileFactor | `float` | `2f` |  |
| toughFactor | `float` | `0.33f` |  |
| noHitPointsLoss | `FloatRange` | `new FloatRange(0.1f, 0.3f)` |  |
| crushBase | `float` | `6f` |  |
| crushPerKg | `float` | `0.4f` |  |
| crushMax | `float` | `60f` |  |
| crushArmorPenetration | `float` | `0.4f` |  |
| crushBuildings | `bool` | `false` |  |
| impactSound | `string` | `"Pawn_Melee_Punch_HitBuilding_Generic"` |  |
| pawnDrawSize | `float` | `1.6f` |  |
| pawnTumbleDegreesPerTick | `float` | `6f` |  |
| fatalChance | `float` | `0.75f` |  |
| fatalLimbHits | `IntRange` | `new IntRange(3, 5)` |  |
| fatalLimbDamage | `FloatRange` | `new FloatRange(12f, 22f)` |  |
| survivorLimbHits | `IntRange` | `new IntRange(2, 4)` |  |
| survivorLimbDamage | `FloatRange` | `new FloatRange(8f, 14f)` |  |

#### `VTOLSupplemental.Roles.ParachuteExtension`

Kind: def extension. File: `Source/VTOLSupplemental/Roles/Skyfaller_Parachute.cs`.

| Field | Type | Default | Notes |
|---|---|---|---|
| canopyPath | `string` | `"VSF/Roles/Chutes/Round"` | Canopy texture seen from above, and its crumple frames (path + 0..crumpleFrames-1), flat to crumpled. |
| crumplePath | `string` | `"VSF/Roles/Chutes/Round_Crumple_"` |  |
| crumpleFrames | `int` | `6` |  |
| canopySize | `float` | `2.2f` | Canopy size on the ground (cells, for the whole 512 px texture). |
| highScale | `float` | `1.8f` | Its size high up, as a share of canopySize; it shrinks to full size at touchdown (2026-12-05). |
| shadowOffset | `float` | `0.5f` | Shadow offset high up (cells), closing to nothing at touchdown, and its strength. |
| shadowAlpha | `float` | `0.35f` |  |
| swayCells | `float` | `0.22f` | Pendulum swing: amplitude (cells, fading out by touchdown), period, and how much the canopy looks narrower along the swing at the ends of it (tilted). |
| swayPeriodTicks | `int` | `133` |  |
| tiltShrink | `float` | `0.06f` |  |
| openTicks | `int` | `24` | Opening: ticks from streamer to round, starting width (share across the flight line), length of the streamer (share along it) and the overshoot (easeOutBack strength; 1.7 = about 10%). |
| openStartAcross | `float` | `0.15f` |  |
| openStartAlong | `float` | `0.65f` |  |
| openOvershoot | `float` | `1.7f` |  |
| breathe | `float` | `0.035f` | Breathing: size pulse and its period. |
| breathePeriodTicks | `int` | `43` |  |
| turnPerTick | `float` | `0.35f` | Slow turn (degrees a tick, random direction per canopy). |
| lightPath | `string` | `"VSF/Roles/Chutes/Round_Light"` | Fixed light drawn over the turning canopy, unrotated (empty = none). |
| spentDef | `ThingDef` |  |  |

#### `VTOLSupplemental.Roles.SpentParachuteExtension`

Kind: def extension. File: `Source/VTOLSupplemental/Roles/Skyfaller_Parachute.cs`.

The canopy after landing (option 2d): slides off downwind over slideTicks, crumpling and flattening as it goes, lies there for lingerTicks, then fades over fadeTicks and is gone. Only a picture: not selectable, nothing to haul.

| Field | Type | Default | Notes |
|---|---|---|---|
| slideTicks | `int` | `60` |  |
| lingerTicks | `int` | `900` |  |
| fadeTicks | `int` | `240` |  |
| slideShare | `float` | `0.31f` | How far it slides, as a share of the canopy size (the mock-up's 160 of 512 px). |
| settledAlong | `float` | `0.7f` | Its size once settled: along the wind and across it (mock-up 2d: 0.7 and 0.45). |
| settledAcross | `float` | `0.45f` |  |
| twist | `float` | `-8f` | Degrees it twists while sliding. |
| lyingAlpha | `float` | `0.9f` | Strength it keeps while lying there (the mock-up dims it a little). |

#### `VTOLSupplemental.Roles.SprayAgentExtension`

Kind: def extension. File: `Source/VTOLSupplemental/Roles/SprayLoading.cs`.

On a drum's ThingDef: what the sprayed substance does and how its cloud looks.

| Field | Type | Default | Notes |
|---|---|---|---|
| effect | `SprayEffect` | `SprayEffect.Defoliant` |  |
| mistColor | `Color` | `new Color(0.93f, 0.55f, 0.22f, 0.8f)` | The cloud left over sprayed cells: two shades blended, fading out over mistTicks. |
| mistColor2 | `Color` | `new Color(0.98f, 0.78f, 0.52f, 0.8f)` |  |
| mistTicks | `int` | `2400` |  |
| spreadCells | `int` |  | Cells the cloud drifts past each sprayed (or released) cell, cloud only. 0: stays on the cell. |
| hediff | `HediffDef` |  | A second's dose to anyone in the cloud at full strength, x (1 - toxic environment resistance). |
| dosePerSecond | `float` |  |  |
| burnChance | `float` |  | Chance a second (x the dose's strength) of a small acid burn to an eye, the tongue or a lung. |
| burnDamage | `IntRange` | `new IntRange(1, 3)` |  |
| skinBurnChance | `float` |  | Phosgene oxime (2026-12-10): chance a second (x the dose's strength) of a chemical burn to the skin of any outside body part, picked by how much of the body it covers; most of the agent's pain comes from these. 0: off. |
| skinBurnDamage | `IntRange` | `new IntRange(2, 4)` |  |
| lungChancePerSeverity | `float` |  | Lung burns that grow with exposure (Sprayer.cs LungDamage): chance a second at full severity, extra damage at full severity, and the severity past which a lung is always burned once. 0 chance: off. |
| lungDamagePerSeverity | `float` |  |  |
| lungCertainSeverity | `float` | `0.5f` |  |
| pollutes | `bool` |  | Defoliant: the ground is left polluted (Biotech; see MapComponent_AgentOrange.Pollute). |
| protectTicks | `int` | `60000` | Retardant: how long the sprayed cells cannot burn, and the stain it leaves. |
| residue | `ThingDef` |  |  |
| groundHediff | `HediffDef` |  | Pesticide: anyone on the ground while it is active builds up this much groundHediff a day (fresh ground; less as protectTicks run out), x (1 - toxic environment resistance), steadily, as on polluted ground. |
| groundDosePerDay | `float` |  |  |
| iconPath | `string` |  | Icon for the substance button (the drum's own texture when not set). |
| effectKey | `string` |  | Keyed text saying what the substance does. |
| EffectText | `string` | `> effectKey.NullOrEmpty() ? "" : effectKey.Translate().To...` |  |

#### `VTOLSupplemental.Roles.CompProperties_Sprayer`

Kind: comp. File: `Source/VTOLSupplemental/Roles/Sprayer.cs`.

| Field | Type | Default | Notes |
|---|---|---|---|
| upgradeKey | `string` | `"Hercules_SprayerConversion"` |  |
| agents | `List<ThingDef>` |  | The substances the tank takes (drum ThingDefs with a SprayAgentExtension). The first is the default. |
| agentDef | `ThingDef` |  | Old single-substance field (before 05n): used as the only substance when agents is not set. |
| loadTicks | `int` | `120` | Ticks a colonist takes to load a carried stack, or to drain the tank. |
| drainTicks | `int` | `240` |  |
| tankCapacity | `int` | `40` | Drums the tank holds. |
| cellsPerDrum | `float` | `60f` | Cells sprayed with one drum. |
| spanShare | `float` | `0.957f` | Swath = the aircraft's wingspan (2026-12-05): the body's drawSize x spanShare (wingtip to wingtip over the texture width, 1960 of 2048 px). swathWidth is used when spanShare is 0. |
| swathWidth | `float` | `8f` |  |
| passOverlap | `float` | `1f` | Neighbouring swaths overlap by this much (cells). |
| leadIn | `float` | `20f` | Straight run before and after each pass (cells), to line up and to turn. |
| runOut | `float` | `15f` |  |
| lookahead | `float` | `8f` | How far ahead on the pass line the aircraft steers for (cells). |
| onLine | `float` | `3f` | Spraying only while this close to the pass line (cells) and this well lined up (degrees). |
| onHeading | `float` | `25f` |  |
| mistFleck | `FleckDef` |  | Puff for the mist (vanilla smoke, tinted, when not set: the Harrier chlorine cloud's look). |
| iconPath | `string` | `"VSF/Roles/UI/SprayArea"` |  |
| lineIconPath | `string` | `"VSF/Roles/UI/SprayLine"` | 05y line mode (2026-12-06): button icon, shortest line, and the line a plain click lays out. |
| minLineLength | `float` | `8f` |  |
| clickLineLength | `float` | `30f` |  |

#### `VTOLSupplemental.Roles.HerculesEitherOrExtension`

Kind: def extension. File: `Source/VTOLSupplemental/Roles/UpgradeTab.cs`.

Put on an UpgradeTreeDef: the upgrades tab shows which nodes rule each other out (each lists the other in disableIfUpgradeNodesEnabled). Ported from the Prowler. A pair gets a dashed link with an "OR" tag. A set of three or more that all rule each other out (the loadouts) gets a dashed frame round the whole set with a "choose one" tag, and "OR" links only between neighbours in the same row, so the tab doesn't fill with diagonals. Styled apart from Vehicle Framework's solid prerequisite lines.

| Field | Type | Default | Notes |
|---|---|---|---|
| color | `Color` | `new Color(0.67f, 0.59f, 0.35f)` |  |
| width | `float` | `2f` |  |
| dash | `float` | `6f` |  |
| gap | `float` | `4f` |  |
| label | `string` | `"OR"` |  |
| groupLabel | `string` | `"CHOOSE ONE"` |  |
| framePadding | `float` | `12f` |  |
| fittedLabel | `string` | `"FITTED"` | Tag and border colour on the fitted node; empty turns the mark off. |
| linksInFrames | `bool` | `false` | 06e: no "OR" links inside a framed CHOOSE ONE group (the frame says it); pairs keep theirs. |
| fittedColor | `Color` | `new Color(1f, 0.82f, 0.35f)` |  |

#### `VTOLSupplemental.Roles.CompProperties_VehicleBay`

Kind: comp. File: `Source/VTOLSupplemental/Roles/VehicleBay.cs`.

| Field | Type | Default | Notes |
|---|---|---|---|
| upgradeKey | `string` | `"Hercules_CargoConfiguration"` | The upgrade that makes room for a vehicle (the Cargo Configuration only). |
| maxWidth | `int` | `2` | Largest vehicle footprint (narrow side x long side). |
| maxLength | `int` | `6` |  |
| rampAft | `float` | `9f` | The foot of the lowered ramp: cells behind the aircraft's centre at referenceDrawSize. |
| referenceDrawSize | `float` | `24.13f` |  |
| atRamp | `float` | `2.5f` | A driving vehicle is aboard once its nearest cell is this close to the foot of the ramp (cells). |
| cargoShareWithVehicle | `float` | `0.5f` | Unused since 2026-12-14 (a vehicle takes its own weight, load included, not half the hold). Kept so old XML still loads. |
| holdFront | `float` | `2f` | 06f (stop where the fuselage meets the wings): a vehicle in the hold stops with its front this many cells ahead of the aircraft's centre (the wing's leading edge at the fuselage), at referenceDrawSize. |
| turnTicks | `int` | `45` | 06f: ticks a vehicle at the foot of the ramp takes to turn and face the aircraft before it drives up. |
| driveCellsPerSecond | `float` | `1.2f` | Speed up the ramp and into the hold (and back out), cells a second; the winch's speed, and the ticks the loadmaster takes to rig the winch before it pulls. |
| winchCellsPerSecond | `float` | `0.6f` |  |
| winchSetupTicks | `int` | `120` |  |
| loadIconPath | `string` | `"VSF/Roles/UI/VehicleLoad"` |  |
| unloadIconPath | `string` | `"VSF/Roles/UI/VehicleUnload"` |  |
| dropIconPath | `string` | `"VSF/Roles/UI/AirdropVehicle"` |  |
| rideIconPath | `string` |  |  |
| chuteDef | `ThingDef` |  |  |

#### `VTOLSupplemental.Roles.VehicleDropExtension`

Kind: def extension. File: `Source/VTOLSupplemental/Roles/VehicleDrop.cs`.

| Field | Type | Default | Notes |
|---|---|---|---|
| canopies | `List<Vector2>` | `new List<Vector2> { new Vector2(-0.55f, -0.3f), new Vecto...` | Canopy centres in the cluster, as shares of one canopy's size (x across the flight line, y along it). |
| platformMargin | `float` | `0.35f` | The platform under the vehicle: this much bigger than its footprint (cells), and its colour. |
| platformColor | `Color` | `new Color(0.5f, 0.38f, 0.22f)` |  |

#### `VTOLSupplemental.Roles.SettlementVisitsExtension`

Kind: def extension. File: `Source/VTOLSupplemental/Roles/WorldVisits.cs`.

On a fixed-wing aircraft def: it can visit settlements on the world map without landing a map there, and its crew is reported as aboard. The C-130 and C-295 get it imported.

No fields: it is a marker.

### Electronic warfare (from the Prowler, standby)

#### `VTOLSupplemental.FixedWing.ElectronicWarfare.ElectronicWarfareExtension`

Kind: def extension. File: `Source/VTOLSupplemental/ElectronicWarfare/EwCore.cs`.

On a fixed-wing vehicle def: jamming, electronic warfare pods and anti-radiation missile settings.

| Field | Type | Default | Notes |
|---|---|---|---|
| jamRadius | `float` | `40f` | Radius of the jammed circle, in cells, around the orbit centre. |
| cookOffComponentKey | `string` | `"Body"` |  |
| jamPodsComponentKey | `string` | `"JammerPods"` | The jammer pods (component key): at 0 health the jammer stops. Empty: no pod check. |
| operatorSeats | `List<EwOperatorSeat>` | `new List<EwOperatorSeat>()` | Crew role that runs the jammer, and how many of them must be aboard (0: none needed). 06t: the jammer operator seats (crew roles) and the share of the radius each operator in them gives: the front seat 50%, each of the two rear seats 25%. Any operator aboard lets the jammer work. |
| jamOperatorsNeeded | `int` | `1` |  |
| operatorSkillFrom | `int` | `10` | 06s/06t: each operator's share grows with their Intellectual from skillFrom (no bonus) to skillTo (share x (1 + bonus)), so three operators at skill 20 add 20% in all. |
| operatorSkillTo | `int` | `20` |  |
| operatorSkillBonus | `float` | `0.2f` |  |
| missileNodeKey | `string` |  | 06t: while this node is fitted (the missiles), the seat with this role key is shown with this label. |
| missileOperatorRole | `string` |  |  |
| missileOperatorLabel | `string` |  |  |
| flickerOffTicks | `IntRange` | `new IntRange(120, 240)` | Each powered building in the circle cuts out for this many ticks (60 = 1 second; 05b: 2 to 4 s)... |
| flickerGapTicks | `IntRange` | `new IntRange(300, 900)` | ...this many ticks after it last came back on. |
| jamShields | `bool` | `true` | 06zf: shields in the field (projectile interceptors) are down while the field covers them. |
| jamOwnFactionSpared | `bool` | `true` | Jam other factions only (true), or everything but the jet itself (false). |
| jamMinRadiusFactor | `float` | `0.4f` | 05d: the field shrinks with damage (worse of airframe and pods) down to this fraction of jamRadius. |
| mechStunChance | `float` | `0.05f` | 05g: each mechanoid in the field, every half second, has this chance of an EMP pulse of this strength (EMP stun = 30 ticks a point, so 2 = 1 second; mechs then adapt to EMP as usual). |
| mechStunEmp | `float` | `2f` |  |
| turretDisableChance | `float` | `0.25f` | 06r: each automated turret in the field rolls on entry and then every turretRollTicks (600 = 10 s, plus a little scatter so turrets don't all flip together): turretDisableChance of being shut down, otherwise degraded (much worse aim, and it won't fire at anything in the air). |
| turretRollTicks | `int` | `600` |  |
| degradedAccuracyFactor | `float` | `0.9f` | Degraded aim without Combat Extended: the turret's per-cell accuracy (ShootingAccuracyTurret, hit chance = accuracy ^ distance) times this; 0.96 becomes 0.864, so 54% at 15 cells becomes 11%. |
| degradedAccuracyFactorCE | `float` | `0.4f` | Under CE: ShootingAccuracyTurret (sway and recoil) and AimingAccuracy (aim error) times these. |
| degradedAimingFactorCE | `float` | `0.3f` |  |
| podItem | `ThingDef` |  | 06x (Combat Extended only; set by CE/Patches): the jammer pods are items loaded onto the pylons, one each (EWPods.cs). Null without CE: the pods are part of the jet, as before. |
| halfPodNodes | `List<string>` | `new List<string>()` |  |
| halfPodRadiusFactor | `float` | `0.5f` |  |
| sensorNodeKey | `string` |  | Sensor Suite: while jamming, lifts the fog off enemy buildings in the field. |

#### `VTOLSupplemental.FixedWing.ElectronicWarfare.CompProperties_ElectronicWarfare`

Kind: comp. File: `Source/VTOLSupplemental/ElectronicWarfare/EwCore.cs`.

No fields: it is a marker.

#### `VTOLSupplemental.FixedWing.ElectronicWarfare.ProwlerExtraAmmoExtension`

Kind: def extension. File: `Source/VTOLSupplemental/ElectronicWarfare/MissileParts.cs`.

06n (in vanilla a missile reload takes 50 steel and 2 components): ported from the Harrier's BombParts.cs. 25e: a turret whose rounds need more than one material (the Mk. 84 special bombs without Combat Extended). The turret's own ammunition is the main material (steel); each round also takes these. Removed under CE, where the bombs are crafted items instead; here CE/Patches/Prowler_CombatExtended.xml swaps in the CE missile item.

| Field | Type | Default | Notes |
|---|---|---|---|
| perRound | `List<ThingDefCountClass>` | `new List<ThingDefCountClass>()` |  |

#### `VTOLSupplemental.FixedWing.ElectronicWarfare.AntiRadiationMissileExtension`

Kind: def extension. File: `Source/VTOLSupplemental/ElectronicWarfare/Missiles.cs`.

Flight, seeker and warhead settings for Projectile_AntiRadiationMissile (Defs/TurretDefs/Prowler_Missiles.xml). The direct hit goes to whatever the missile strikes, before the warhead's blast (the projectile's own damage). Combat Extended swaps the numbers for CE-scale ones (CE/Patches/Prowler_CombatExtended.xml).

| Field | Type | Default | Notes |
|---|---|---|---|
| directDamageDef | `DamageDef` |  |  |
| directDamage | `int` |  |  |
| directArmorPenetration | `float` |  |  |
| directHitSlackCells | `int` | `1` | 06zg: the direct hit goes to the homed-on turret if the missile comes down within this many cells of it. |
| directIgnoresArmor | `bool` | `true` | 06zg: the direct hit ignores armour. |
| boostTicks | `int` | `8` | Ticks after launch before the missile starts to steer. |
| turnRate | `float` | `6f` | Greatest turn per tick, in degrees. |
| maxFlightTicks | `int` | `600` | Motor burn: the missile comes down where it is after this many ticks. |
| seekRadius | `float` | `12f` | The seeker looks for an enemy turret this many cells round the aim point. |
| tailBehind | `float` | `1.05f` | 06e: cells from the sprite's centre back to the motor nozzle (engine flare and smoke start there). |
| fireChance | `float` | `0.5f` | 06m: chance that the blast starts fires, how many cells, and how big each fire starts. |
| fireCount | `IntRange` | `new IntRange(1, 2)` |  |
| fireSize | `FloatRange` | `new FloatRange(0.3f, 0.6f)` |  |

### Weapons

#### `VTOLSupplemental.Weapons.BombSpritesExtension`

Kind: def extension. File: `Source/VTOLSupplemental/Weapons/BombSprites.cs`.

On a fixed-wing vehicle def: the body sprite follows the listed racks' loads (the first fitted rack counts).

| Field | Type | Default | Notes |
|---|---|---|---|
| sets | `List<BombSpriteSet>` | `new List<BombSpriteSet>()` |  |

#### `VTOLSupplemental.Weapons.ClusterBombExtension`

Kind: def extension. File: `Source/VTOLSupplemental/Weapons/ClusterBomb.cs`.

Cluster bomb settings, on the falling bomb's projectile def: bomblets scattered over an oval down the line of flight; no duds.

| Field | Type | Default | Notes |
|---|---|---|---|
| bomblets | `int` | `30` |  |
| patternLength | `float` | `10f` | The oval the bomblets land in: length along the bomb's line of flight, width across it (cells). |
| patternWidth | `float` | `6f` |  |
| damageDef | `DamageDef` |  | Each bomblet's blast. |
| damage | `int` | `12` |  |
| armorPenetration | `float` | `0.3f` |  |
| blastRadius | `float` | `1.5f` |  |
| chanceToStartFire | `float` | `0f` |  |
| delayTicks | `IntRange` | `new IntRange(6, 66)` | Ticks over which the bomblets go off after the casing opens (spread at random). |
| soundEvery | `int` | `4` | One bomblet in this many plays the full blast sound; the rest are silent flashes, so 30 don't deafen. |

#### `VTOLSupplemental.Weapons.ShellBlastExtension`

Kind: def extension. File: `Source/VTOLSupplemental/Weapons/ShellBlast.cs`.

| Field | Type | Default | Notes |
|---|---|---|---|
| radius | `float` | `0.5f` | Blast radius in cells (0.5 = only the cell where the shell lands). |
| damage | `int` | `8` |  |
| armorPenetration | `float` | `-1f` | Below 0: the damage def's own armour penetration. |
| damageDef | `DamageDef` |  | Null: Bomb. |
| spareHitThing | `bool` | `true` | The thing the shell hit directly takes only the shell's own damage, not the blast too. |
| sound | `SoundDef` |  | Null: the damage def's own explosion sound. |

#### `VTOLSupplemental.Weapons.CorpseDamageExtension`

Kind: def extension. File: `Source/VTOLSupplemental/Weapons/WeaponsCore.cs`.

On an aircraft def: everything it is the instigator of deals this share of damage to corpses.

| Field | Type | Default | Notes |
|---|---|---|---|
| factor | `float` | `0.5f` |  |

#### `VTOLSupplemental.Weapons.BurstSweepExtension`

Kind: def extension. File: `Source/VTOLSupplemental/Weapons/WeaponsCore.cs`.

On a projectile def: each burst of these shells walks across or along the target and back on the next burst (vanilla only, not at aircraft in flight).

| Field | Type | Default | Notes |
|---|---|---|---|
| sweepCells | `float` | `1f` | Cells to either side of the aim point. |
| shotsPerBurst | `int` | `10` |  |
| ticksBetweenShots | `int` | `4` |  |
| alongLine | `bool` |  | True: along the line of fire (short to long). False: square to it (side to side). |

#### `VTOLSupplemental.Weapons.OverpenetrationFloorExtension`

Kind: def extension. File: `Source/VTOLSupplemental/Weapons/WeaponsCore.cs`.

On an aircraft def (CE only): over-penetrating hits on the listed parts keep at least floor armour efficiency.

| Field | Type | Default | Notes |
|---|---|---|---|
| components | `List<string>` | `new List<string> { "Body", "Cockpit" }` |  |
| sharpRatio | `float` | `3f` |  |
| bluntRatio | `float` | `2.5f` |  |
| floor | `float` | `0.6f` |  |

#### `VTOLSupplemental.Weapons.FragmentReachExtension`

Kind: def extension. File: `Source/VTOLSupplemental/Weapons/WeaponsCore.cs`.

On a fragment-throwing CE projectile def: no fragment lands further than maxRange cells from the burst.

| Field | Type | Default | Notes |
|---|---|---|---|
| maxRange | `float` |  |  |

#### `VTOLSupplemental.Weapons.BombFragmentsExtension`

Kind: def extension. File: `Source/VTOLSupplemental/Weapons/WeaponsCore.cs`.

On a heavy bomb def (CE only): CE fragments thrown from its burst, as CE's own shells throw them.

| Field | Type | Default | Notes |
|---|---|---|---|
| large | `int` |  |  |
| small | `int` |  |  |
| maxRange | `float` |  | No fragment lands further than this many cells from the burst (0 = CE's full speed). |

### Upgrade tree

#### `VTOLSupplemental.Upgrades.ResearchNeededLineExtension`

Kind: def extension. File: `Source/VTOLSupplemental/Upgrades/ResearchNeededLine.cs`.

On an UpgradeTreeDef: its nodes' descriptions end with the research they need.

No fields: it is a marker.

## 7. Other classes usable in XML

These go in `thingClass`, `driverClass`, `giverClass`, `placeWorkers` or a turret or upgrade `Class` attribute.

- **Aircraft:** `VTOLSupplemental.FixedWing.VtolVehiclePawn` (fixed-wing thing class).
- **Turrets:**
  - `VtolVehicleTurret` (fixed-wing base)
  - `DoorGunTurret`, `SearchlightTurret` and `OpticsTurret` (Transport)
  - `GunshipTurret` and the C-130-style `SearchlightTurret` (Roles)
  - `PylonStoresTurret` and `DualFeedTurret` (Rotorcraft)
- **Turret upgrades:** `SwapUpgradeTurretUpgrade` (Rotorcraft) and `GunshipLoadoutUpgrade` (Roles).
- **Projectiles:**
  - `Projectile_SmokingRocket`, `Projectile_GuidedMissile` and `Projectile_BeamRidingMissile` (Rotorcraft)
  - `Projectile_HeavyBomb` and `Projectile_StrafeRound` (FixedWing)
  - `Projectile_HerculesTracer` and `Projectile_HerculesShell` (Roles)
  - `Projectile_ClusterBomb` (Weapons)
  - `Projectile_AntiRadiationMissile` (ElectronicWarfare)
- **Skyfallers and things:**
  - `Skyfaller_EjectionChute` (Rotorcraft)
  - `Skyfaller_Parachute`, `Skyfaller_FreeFall`, `Skyfaller_VehicleDrop`, `SpentParachute` and `IlluminationFlare` (Roles)
  - `VsfAircraftFire` (FixedWing)
  - `Building_CargoNet` (Transport)
- **Job drivers:**
  - FixedWing: `JobDriver_VtolLaunch`, `JobDriver_VtolFlyToCell`, `JobDriver_VtolLandAtCell`, `JobDriver_VtolLandHere`, `JobDriver_VtolAutoLand`, `JobDriver_FwaBombParts`
  - Rotorcraft: `JobDriver_RearmVehicle`
  - Transport: `JobDriver_LoadFlares`, `JobDriver_GoToHoist`, `JobDriver_CarryToCargoNet`
  - Roles: `JobDriver_LoadSprayTank`, `JobDriver_DrainSprayTank`, `JobDriver_LoadFlareRack`
  - ElectronicWarfare: `JobDriver_ProwlerMissileParts`, `JobDriver_ProwlerLoadEWPods`
- **Work givers:**
  - FixedWing: `WorkGiver_FwaAirfieldPadClearing`, `WorkGiver_FwaBombParts`
  - Rotorcraft: `WorkGiver_RearmVehicle`
  - Transport: `WorkGiver_LoadFlares`
  - Roles: `WorkGiver_ServiceSprayTank`, `WorkGiver_LoadFlareRack`
  - ElectronicWarfare: `WorkGiver_ProwlerMissileParts`, `WorkGiver_ProwlerLoadEWPods`
- **Framework defs** (use these names; an aircraft mod needs no copies): jobs and work givers `VSF_LoadSprayTank`, `VSF_DrainSprayTank`, `VSF_ServiceSprayTank`, `VSF_LoadFlareRack`, `VSF_LoadMissileParts`, `VSF_LoadEWPods`; hediffs `VSF_Jammed` and `VSF_EjectionShock`; thought `VSF_PrisonersVanished`; ejection parachutes `VSF_EjectionChute` and `VSF_SpentParachute`; research tab `VSF_AircraftIndustries`. Under Combat Extended, the shared bomb items `VSFW_Bomb500lb` (Mk. 82) and `VSFW_FAB250Bomb` (FAB-250).
- **Place workers:** `PlaceWorker_FwaAirfieldBeacon`, `PlaceWorker_FwaPadSpacing` and `PlaceWorker_FwaTakeoffSpacing` (FixedWing), and `PlaceWorker_CargoNet` (Transport).
- **Shared airfield buildings:** `AircraftParkingSpot`, take-off points (5x3, 7x3, 9x3) and runway beacons. Their def names are identical across the jet mods, so all the copies load as one.

Namespaces: Core is `VTOLSupplemental`, then `VTOLSupplemental.Mechanics`, `.Rotorcraft`, `.Transport`, `.FixedWing` (and `.FixedWing.Mechanics`, `.FixedWing.ElectronicWarfare`), `.Roles`, `.Weapons` and `.Upgrades`.


## 8. Fuel consumption reference

Reference rates from the released aircraft (builds of 2026-12-18), plus the Ka-52, AH-64 and AH-1W from the Attack Helicopters mod (build 2026-12-29g), so a new aircraft can be pitched against them. Range tiers: helicopters below jets, jets below transport planes on the world map.

**Where the numbers live:**
- **World map** (Vehicle Framework): `fuelCapacity` and `fuelConsumptionRate` in `Vehicles.CompProperties_FueledTravel` (with `fuelConsumptionCondition` Flying), and `fuelConsumptionWorldMultiplier`. Set the multiplier to the same value in both `CompProperties_FueledTravel` and `CompProperties_VehicleLauncher`. `FlightSpeed` is the vehicle stat.
- **Local map:** `fuelConsumptionPerTick` in the `AircraftProperties` extension (VTOL Vehicle's for helicopters, `VTOLSupplemental.FixedWing.AircraftProperties` for fixed-wing, default 0.01). The world range rings read it too.

**Formulas:**
- World: Vehicle Framework flies about 1000 / FlightSpeed ticks a tile, so fuel per tile = rate x multiplier / (60 x FlightSpeed), and full-tank tiles = capacity x 60 x FlightSpeed / (rate x multiplier).
- Local: fuel per in-game hour = fuelConsumptionPerTick x 2500, and full-tank hours = capacity / (fuelConsumptionPerTick x 2500).
- Range rings: return range is 47.5% of the full-tank range. Combat radius is the return range minus fuel for 3 hours of local flight, split over the trip out and back.

| Aircraft | Class | Fuel capacity | Consumption rate | World multiplier | FlightSpeed | Fuel per tile | Full-tank tiles | Local fuel per tick | Local fuel per hour | Full-tank hours (local) |
|---|---|---|---|---|---|---|---|---|---|---|
| Mongoose | Combat helicopter | 250 | 60 | 27.73 | 10 | 2.77 | 90 | 0.00936 | 23.4 | 10.7 |
| Hind | Combat helicopter | 350 | 75 | 28.27 | 10 | 3.53 | 99 | 0.00936 | 23.4 | 15.0 |
| Ka-52 | Combat helicopter | 300 | 70 | 28.27 | 10 | 3.30 | 91 | 0.008736 | 21.8 | 13.7 |
| AH-64 | Combat helicopter | 380 | 65 | 28.27 | 10 | 3.06 | 124 | 0.008112 | 20.3 | 18.7 |
| AH-1W | Combat helicopter | 320 | 60 | 28.27 | 10 | 2.83 | 113 | 0.007488 | 18.7 | 17.1 |
| Griffon | Transport helicopter | 320 | 60 | 27.33 | 10 | 2.73 | 117 | 0.0078 | 19.5 | 16.4 |
| Caracal | Transport helicopter | 450 | 70 | 31.47 | 11 | 3.34 | 135 | 0.00936 | 23.4 | 19.2 |
| Chinook | Transport helicopter | 800 | 126 | 26.4 | 10 | 5.54 | 144 | 0.0168 | 42.0 | 19.0 |
| Harrier | Jet | 250 | 150 | 8.93 | 16 | 1.40 | 179 | 0.0167 | 41.8 | 6.0 |
| Su-25 | Jet | 350 | 150 | 11.33 | 16 | 1.77 | 198 | 0.0167 | 41.8 | 8.4 |
| A-10 | Jet | 400 | 150 | 11.33 | 16 | 1.77 | 226 | 0.012 | 30.0 | 13.3 |
| Prowler | Jet | 500 | 150 | 11.87 | 16 | 1.85 | 270 | 0.0167 | 41.8 | 12.0 |
| C-295 | Transport plane | 800 | 150 | 10.93 | 13 | 2.10 | 381 | 0.0133 | 33.2 | 24.1 |
| C-130 | Transport plane | 1200 | 200 | 10.4 | 13 | 2.67 | 450 | 0.02 | 50.0 | 24.0 |

**Rules of thumb:**
- Helicopters: world multiplier about 26 to 32 for 90 to 145 tiles, and local burn about 0.0075 to 0.017 a tick for 10 to 19 hours.
- Jets: multiplier about 9 to 12 for 180 to 270 tiles, and local burn about 0.012 to 0.017 for 6 to 13 hours.
- Transport planes: multiplier about 10 to 11 for 380 to 450 tiles, and about a day aloft over a map.
