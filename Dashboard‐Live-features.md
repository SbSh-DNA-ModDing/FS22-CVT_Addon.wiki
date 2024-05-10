
## DBL spec's overview
Die DBL command sollten immer ohne `spec.forDBL_` sein

- forDBL_`drivinglevel` = Fahrbereiche
- forDBL_`accramp` = Beschleunigungsrampen
- forDBL_`brakeramp` = Bremsrampen
- ~forDBL_`neutral` = Leerlauf~
- forDBL_`tmspedal` = TMS Pedal Modus
- forDBL_`tmspedalvmax` = Vmax des TMS Einstellung (Tempomat aus Anzeige)
- forDBL_`pedalpercent` = Pedalstellung in %
- forDBL_`tmspedalvmaxactual` =  Vmax der aktuellen Pedalstellung in rel. zu `tmspedalVmax`
- forDBL_`digitalhandgasstep` = Handgasstufe
- ~forDBL_`rpmrange` = RPM Range, max. Drehzahl~
- forDBL_`autodiffs` = Automatische Diffsperre und Allradautomatic
- forDBL_`preautodiffs` = Vorwahl, Automatische Diffsperre und Allradautomatic
- forDBL_`ipmactive` = Intelligent Power Management Aktiv
- forDBL_`warnheat` = Hitzewarnung / hoher Druck im Triebsatz
- forDBL_`warndamage` = Schadens-/Verschleiß-Warnung
- forDBL_`critheat` = Kritische Hitzewarnung
- forDBL_`critdamage` = Kritische Schadenmeldung, Verschleiß hat stark zugesetzt oder ein Schaden könnte entstanden sein.
- ~forDBL_`cvtdamage` = Verschleiß 0-100, (evtl. im Service-Menü)~ v1.0.0.0
- forDBL_`cvtwear`    = Verschleiß 0-100, (evtl. im Service-Menü, v1.0.0.1 Getriebe-Zustand) Schaut euch gerne mal RDS an: [Link zum RDS Mod](https://github.com/Frvetz/FS22_RealisticDamageSystem)
- forDBL_`motorcoldlamp` = Zeigt an (0|1), solange der Motor noch zu kalt ist. v1.0.0.1
- forDBL_`motorcanstart` = Zeigt an (0|1), ob der Motor gestartet werden kann. 0 wenn - Kupplung, Handbremse nicht gedrückt/gezogen oder Handgas drin. ab v1.0.0.1
- forDBL_`cvtclutch` = {float[0.10]} (0-100) - liefert den Kupplungswert in 0.1er Schritten, um z.B. das Pedal bei stufenlosen zu animieren. ab v1.0.0.1

#### Brake Ramp 1 - 5
  - spec.forDBL_brakeramp = 0  -- off / 1-2 km/h vanilla lowBrakeForceSpeedLimit: 0.00027777777777778
  - spec.forDBL_brakeramp = 4  -- km/h
  - spec.forDBL_brakeramp = 8  -- km/h
  - spec.forDBL_brakeramp = 15 -- km/h
  - spec.forDBL_brakeramp = 17 -- km/h
	
#### Acceleration Ramp
  - spec.forDBL_accramp = 1		-- very slow and safe for vario planetgearbox 			(very heavy fieldwork or need slow sense)
  - spec.forDBL_accramp = 2		-- slow and safe for vario pgb 							(heavy field or very heavy transport)
  - spec.forDBL_accramp = 3		-- mid and strong and safer for vario pgb 				(heavy transport mid-light fieldwork)
  - spec.forDBL_accramp = 4		-- normal fast and powerfull,							(empty, light transport, very light fieldwork)
-- under heavy weight pull - vario pgb could get damage
								
#### Driving Level
  - spec.forDBL_drivinglevel = 1 -- any fieldwork or (very)heavy transport 				(more Nm, more fuelconsume, limited maxSpeed)
  - spec.forDBL_drivinglevel = 2 -- street, transport, ph. very very light fieldwork	(try to drive eco, lowest rpm as possible, until maxSpeed)
	
#### TMS pedal mode
  - spec.forDBL_tmspedal = 0 -- off	- standard
  - spec.forDBL_tmspedal = 1 -- on	- tractor managed system.. 50% pedalway at disabled cruisecontrol 20km/h means 10 km/h
-- the vca one works a bit better with the acceleration, but there is no brake after pedal released or decreased
							
#### tms Pedalposition in %
  - spec.forDBL_pedalpercent = {0 - 1.0} -- 0% - 100%
-- tms Pedal Resolution	means, the Vmax kmh when pedal in 100% position
  - spec.forDBL_tmspedalvmax = XX.X -- km/h
	
#### Handgas
  - spec.forDBL_digitalhandgasstep = 0 -- off
  - spec.forDBL_digitalhandgasstep = 1-10 -- Handgas steps

#### Auto Diffs
  - spec.forDBL_autodiffs = 0 -- inactive
  - spec.forDBL_preautodiffs = 1/0 -- preselcted, inactive
  - spec.forDBL_autodiffs = 0 -- active

#### IPM Boost
  - spec.forDBL_ipmactive = 0 -- off
  - spec.forDBL_ipmactive = 1 -- active
