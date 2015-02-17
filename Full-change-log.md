
v2.04.4 - 2014-08-31
- Added german translation by Verodor r and Bodyslide version of slave rags by Saeros

- Update requirements to Devious Devices 2.8.2 and Zaz Animation Pack 5.62

- Added secret entrance to shrine

- Add seeds for a dialogue with Haelga and Svana about teleport to their basement
- Simplified progression of Spriggan quest (added dialogue topics for select NPCs)

- Added Hormones compatibility for blue skin / breast growth effect during Falmer enslavement


- Fixed: Updated slots for gags (44 only)
- Fixed: Disabled DD animations during Dance and Static Punishment events
- Fixed: Added support for new gag control factions

v2.04.3 - 2014-07-31

- Updated german translation file
- Recompiled all scripts
- Spriggan Quest improvements
:: Better handling of devious devices with spriggan armor
:: Increased frequency of spriggan 'punishments' and likelihood to trigger a helpful comment for the quest
:: Added chance of rape from friendly animals if wearing spriggan armor

- Fixed: Bindings not released when player picks up Master Key after Master's death
- Fixed: Sanguine spectral devices would unequip automatically after going to Dreamworld on sleep

Version 2.04.2 - fix for the timed removal of Sanguine spectral devices.

The clean up of devices happens now in stages.

v2.04.1 - 2014-08-03

- When enslaved. human followers now have a chance of being sent to the Lost Knife Hideout arena in addition to Mistwatch
:: Animal and Creature followers will be sent there by default (when they are sent away)
- Allowed removal of spectral devices from court wizards, priests and vigilants (if enough magic)

- Strip player (victim) if Resist after stumble from Naked comment
- Updated victims in Dreamword with new spectral devices.
- Enabled Frostfall Mortality by default (if you use Frostfall and the SD addon for Frostfall)

- Fixed: Used libs. builtin keywords and variables for devices instead of hard coded form IDs in fct_outfit
- Fixed: Reduced duration of Sanguine devices to 10 mins
- Fixed: Inventory models of SD Devious Devices
- Fixed: Simplified root armor dropped from Spriggan Hosts (fix CTD)
- Fixed: very large demerit when paying gold to master (indentured servant)

- Fixed: auto-expiration of Sanguine spectral items


v2.04 - 2014-07-27

- New: Converted bondage items to Devious Devices
:: Added support for bondage outfits (one for commoner masters, one for wealthy masters, one for magic practitioners and a primitive one for Falmers)
:: Converted Spriggan Host armor into Devious Device as well
:: Turned Sanguine's bondage items into spectral Devious Devices (spectral bondage items that will expire over time)

- Rewrote handling of punishment items to use Devious Devices instead

- Added chance of random encounter in Dreamworld to spice things up a little.
- Revamped dialogues with Sanguine (Thanks skoalbite for the hilarious lines!)
:: Extensive dialogues will be available after 1, 5, 7 and 10 visits to Dreamworld.
- Sleeping in Haelga's bunk house gives you a better chance to visit Dreamworld (only after 1st visit)
- Sleeping in Sanguine's Shrine gives you 100% chance of visiting Dreamworld
- First visit to Dreamworld by sleep will trigger 'Sanguine is watching' if not started yet (even before 'A Night to remember')

- Added test for slave gear on NPC before allowing 'I need a strong hand'
:: You shouldn't be allowed to be the slave of a slave

- Disabled forced enslavement after 'can you help me get away from my master' if NPC wearing a collar
- Disabled begging from NPC with a collar

- Added chance of assault from various creatures outside combat under the Coveted effect
:: That will add a chance of SexLab content to situation like the new Falmer enslavement in DA
- Added support for storageUtil flag to prevent certain followers from being stripped during enslavement
:: Use ' StorageUtil.SetIntValue( <Actor>, "_SD_iCanBeStripped", 0) '
- Added support for DD_Restrained exclusion lists (to enable dialogues with Sanguine and Masters)
- Rewrote all Death Alternative triggers to use less resources and only one script each
- Rewrote 'functions' script into dedicated scripts for future developments
- Add popup menu + stumble if raped after begging

- Added: Male Spriggan armor conversion
:: http://www.loverslab.com/topic/32890-spriggan-armor-for-males-wip/ 
- Improved folder structure for Spriggan Host armor
:: Should make it easier to customize the armor for other body types.
- Reduced difficulty of infected Flowering Spriggans
- Spriggan armor appears in stages (first hands and feet, then body, then mask)

- Fixed: Make sure Demerits are set to 0 when sent to Dreamworld for high demerits
- Fixed: Updated punishment items slots to match changes in the latest version of Zaz animation pack.
- Fixed: Reduced changes in destinations from Sanguine before destination menu is enabled
- Fixed: Added Goodbye flag to discussion topics with animations

- Bug fixes (Thanks @jonjonzz!)

:: Fixed moaning on whipping
:: Devious devices blocking the slaving devices are now removed (unless they are the slaving items themselves), more aggressive measures in place for harder to remove devices -- this might need to be on a toggle
:: Whore queue improvements
:: Cage scene is restored
:: Master has a prototype for dialogue replacing the blocking from devious gags, this can be duplicated for multiple dialogue options when gagged.
:: Cuffs no longer display armbinder messages -- they now display their own

- Many smaller bug fixes

v2.03 - 2014-05-27

- For modders
:: Started adding 'API' calls using StorageUtil flags.
:: You can now detect enslavement using these two flags (they return 1 if enslaved and 0 if not)

StorageUtil.GetIntValue(Game.GetPlayer(), "_SD_iSprigganInfected")
StorageUtil.GetIntValue(Game.GetPlayer(), "_SD_iEnslaved")

- Added SD event on bleedout to improve compatibility with Defeat + DA
:: The new event adds a change of rape, just bleedout or a small chance of enslavement (1/10 of SD's Health Enslavement Trigger)

- Fixed: Added safeguard to terminate enslavement if Master is essential and bleeding out.
:: Set DA to dismiss followers in order to let go of an essential master bleeding out
- Fixed: Removed a few sources of error log spam

v2.02 - 2014-05-26

- Added German translation (thanks to Verodor)
- Added Devious Devices Assets as a requirement
:: Since I started a complete rewrite of the mechanics between master and slave, this is a good time to make that jump
:: The SD/DDi patch is now integrated into this version of SD and is no longer necessary
:: Wearing a Devious Device Collar will grant you the 'I need a strong hand' dialogue to ask NPCs to enslave you.

- Added DA scenario to teleport to Sanguine's Dreamworld on Blackout and on Death
:: This requires version 4.5 of Death Alternative

- Added immersive status dialogue ('How am I doing?')

- Followers have a random chance to be sent away to Mistwatch after capture
:: You have to go there and rescue them

- Disabled detection of attacks from slave on master
:: Issues with some mods triggering false attacks (cloak spells?)
:: I will have to properly detect real attacks (maybe checking if slave is holding a weapon)
- Disabled sex animations filtering based on bondage items
:: Kept only gender restrictions and forced 'Cowgirl' to Female dom/Male sub situations

- Fixed: Ragdoll issues from DA (using a patch graciously provided by DA's author, thanks BralorMarr!!)
- Fixed: Reworked 'surrender' key to fix some issues
- Fixed: Improved tracking of amount of gold due for buyout

v2.01 - 2014-05-11

- Added hidden Sanguine Shrine with a spectacular custom statue from @azmodan22 (Thanks!!)

- Improved compatibility with latest version of Devious Devices Assets (v2.7.5)
:: Updated slots values
:: Fixed issue with DD collar during enslavement
- Added chance of rape/ whipping/ punishment scene immediately after enslavement
:: To make up from removing rape during enslavement
- Added missing punishments after failed escape attempts and failed pickpocket
- Added missing confirmation from the menu when clicking on SafeWord.

- Fixed: Bad % label on 'chance of enslavement' menu
- Fixed: Changed default value for Chance of Enslavement in SD menu to 100% to avoid confusions at the beginning
- Fixed: DA enslavement scenario stealing items twice - once by DA and once by Sanguine
:: Left only the Sanguine option
- Fixed: Removed some useless message spam about objective updates
:: Made useless by removal of demerits as a direct measure of progress
- Fixed: Whore and client positions are reversed. Client appears bound for a while before sex.
- Fixed: Hitting the K key in the console will not display the Surrender menu anymore
- Fixed: Updated ambiguous text on Surrender menu
:: The K menu is more about getting you unstuck in the middle of combat than automatically submitting to your aggressor (DA handles submission).
- Fixed: Situation where Devious Devices would not be detected by SD housekeeping because they were still processed by DDi housekeeping after being taken out of inventory by Sanguine.

v2.0 - 2014-05-09

- Brand new Manual / FAQ (thanks GrayElephant!!)

- Added Death Alternative as a requirement
:; Rewrote enslavement procedure as Death Alternative scenarios for visit to Dreamworld, Enslavement and Spriggan enslavement
:: The Heath Threshold option has been repurposed as a Chance of enslavement (set it to 100 to maximize chances of enslavement on defeat). Same slider works for basic enslavement and Spriggan host.
:: The surrender key (K) now opens a menu to teleport to Sanguine on demand or reset your state if DA scenarios are not triggering. The key will not work unless you are in bleeding or killed mode. Enslavement is not automatic - it will depend on Death Alternative's options.
:: Make sure you set DA's Bleedout option to Bleedout only (no ragdoll)
:: If using the SD Frostfall add-on, enable Frostfall mortality and let DA manage the PC being essential or not.

- Changed inventory recovery 
:: Some items can be stolen from you through DA's default scenario
:: The rest will be sent out to a storage locked in Sanguine's Dreamworld (for regular enslavement) or to a fertile husk in the spriggan breeding ground (for the Spriggan quest)
:: Quest items are safely preserved and remain in your inventory

- Turned Haelga's basement into a true place of Debauchery
:: Bunhouse becomes friendly to PC after first visit to Dreamworld (food and beds are useable)
:: To me, the mention of Daedric Boots about Haelga's prowess is a hint that she is in fact an agent of Sanguine, posing as a depraved worshipper of Dibella. It is Sanguine's way to start trouble between worshippers of Mara and Dibella :)

- Tweaked the last scene of "A night to remember" to give it a better sense of debauchery

- Begging
:: Gold given to PC depends on Morality, Confidence and Assistance of NPC

- Fixed: Added wait loop and mount detection to Coveted/Hate rape comments
- Fixed: Removed enslavement text spam
- Fixed: In some situations, hate rape or enslavement would apply between NPCs instead of NPC and Player (if NPC turned to talk to someone else before scripts would kick in)
- Fixed: Random 'Call of the Wild' effect when not infected by Spriggan (seems to be working... hard to test)
- Fixed: Missing faction condition for enslavement by Spriggans from Dawnguard

- Disabled Cage scene for now. It wasn't working right anyway.
- Removed sex scene upon enslavement
- Removed some script spam
- Removed calls to Start or End DeferredKill()
- Removed requirement for gold in client inventory when whoring and dancing with 'Gold for the wicked'
:: Gold is just added out of thin air
:: Amount is related to speechcraft level

- Added check for enslavement + Sanguine blessing to prevent premature teleport to dreamworld (or limit it at least)
- Added check for spriggan host in housekeeping of enslavement
- Added internal switch to turn housekeeping on and off as needed
- Added popup menu to submit or skip coveted or hate rapes
:: To prevent conflicts with too many SexLab scenes firing up at once from other mods
:: Eventually, using 'resist' to skip a scene will have consequences on arousal and Master behavior
- Added support for change of skin color if Hormones is enabled
:: Spriggan Host only for now. Skin will turn pale green. Breasts will change size.

- Scripts clean up for SexLab 1.55+ compatibility

v1.16- 2014-03-16

- Fixed: Begging issues
:: Removed requirement for enslavement when begging
:: Removed begging dialog after 100 gold
:: Added minimum of 1 gold if positive response 'Of course... ' when begging
- Fixed: Minor tweaks with tags for sex animations
- Fixed: Issue with bindings being added and removed repeatedly if you refuse to join your master's faction
- Fixed: Reduced demerits during Cage scene. The scene is still broken but it will not make you spiral out of control anymore.

v1.15- 2014-03-09

- Added: Begging dialog, with chance of rape depending on morality of NPC
- Updated: Replaced 'Dirty' tag by 'Aggressive' on most Hate Rape scenes
- Updated: Moved 'safe' teleport location to Haelga's Bunkhouse / made one of the beds player friendly
- Updated: Moved entrance point to a more central location in Dreamworld (closer to Sanguine). This can take up to two weeks in-game for the area to re-spawn.
- Fixed: Another cause of loop back to the entrance of Dreamworld instead of going back to Tamriel
- Fixed: Added gender restrictions to sex scenes after escape

v1.14- 2014-03-02

- Added random chance for slave gear to be removed after visit to dreamworld

- Added gender preferences to 'I need a strong hand'
- Tweaked conditions for voluntary submission to friendly NPC
:: chains on + enslaved quest stopped + morality high + more than 10 visits to Dreamworld
- Reduced carry weight and slow down effect when enslaved by half
- Reduced aggressiveness of Master
- Restored blindfold effect in 1st person (except for 90% and 100% values to keep it playable)
- Removed check for scene for spriggan flares (trying to fix 'stuck' actors)
- Removed 'Estrus' from masturbation animations caused by Spriggan host

- Force unequip everything other than clothing when enslaved (improved inventory management)
- In Train/Dance, added random chance for masturbation / masturbation moved to end of scene

- Fixed: high cost of Falmer fungus extract

- Fixed: Master walks to slave during whipping (should be running)

- Fixed: Added Tsun - guardian in Sovengarde - to banned slaver faction
- Fixed: Surrounding NPCs turn hostile when enslaved by friendly NPC (I need a strong hand - test with Jonassa in Whiterun)

v1.13- 2014-02-13

- Added: detection of keyword for mind control devices
:: Prevents removal of devices during enslavement

- Fixed: Excluded followers from enslavement comments
- Fixed: Reduced slow move from shackles
- Fixed: PC doesn't equip default prisoner rags from Master

- Fixed: Make sure punishment items (gags) are removed from inventory and not just unequipped
- Fixed: Master too aggressive (chasing anything in sight).


v1.12 - 2014-02-08

- New MCM logo (Thanks jbezorg!)

- Fixed: Excluded Falmers and Chaurus from new Slavery comments
- Fixed: Error in logs from 'limited removal' during enslavement

Coveted
- Fixed: Check filters for hate rape and exclude creatures ("you might be in the wrong place friend...").
- Make sure coveted effect doesn't start until first dreamworld visit


- Enslavement
:: More punishments added at high demerits
:: Gave more weight to 'Please' comments to revert a bad trend
:: Fixed: enslaved follower going up and down in infinite loop
:: Fixed: Followers do not receive slave items anymore (gag, bindings)

:: Fixed: New punishment items (gags) not auto-equipped

v1.11 - 2014-02-02

This is still a test version and requires a fresh install of SD+ (on a game that doesn't have it already running).

Known issues:

- Train run after dance still flaky
- Prisoner clothes are not equipped when asking for clothing (but other kinds of clothing are).
- Uninstall is still broken
- Friendly fire enslavement can happen (but enslavement should be easier with other foes)

Changes:

- Removed display of demerits value
:: First step toward a more immersive, mood based enslavement
- Disabled killmove detection for now
:: Teleport to dreamworld will happen only on direct hits
- Improved enslavement sequence / potential master ignoring you as a target
:: Disabled Friendly fire detection

- Fixed: Possible cause of no Naked comment
- Fixed: Source for Master saying things like 'Lets not speak about this again'
- Fixed: Impossible to give gold and finish 'Indentured servant' quest
- Fixed: One possible cause of ignored enslavement
- Fixed: Mute female form of Sanguine in Dreamworld
- Added node shape inflation for Sanguine in Make and Female forms
- SoS compatibility: Underwear is not removed anymore during enslavement
- Fixed: MCM error with array size

- Updated automatic removal of items in _sd_slave
:: allow potions to be ingested
:: prevent automatic removal of Devious Devices and Schlongs
- Updated food, drink and clothing system using Gift menus for more options
:: The gift menu will give you access to similar items in your Master's inventory
:: This is a temporary fix to give you more clothing options as a slave.

- Tweaks to dreamworld
:: Fixes to dialogues and appearance of female sanguine
:: Fixed access to inventory menu

:: Added condition on sanguine blessing value for dreams
:: Fixed extra crossfade in dreamworld
:: Fixed bug with destination back from dreamworld.


- Added awareness of gender balance during sex
:: If slave is male and master female, force cowgirl type of rape
:: If slave is female and master male, force doggystyle
:: if both female, force FF
:: if both male, force MM

v1.10 - 2014-01-22

- Added safety to force combat shutdown on hostile NPCs while enslavement is happening
- Update condition of rape by creatures
:: Helpless (bound) and no armor (clothing doesn't count)

- Added dialogue options with Master
:: Clarify status when close to join or be released
:: Added hello dialogues based on demerits
- Forced bound hands idle for captured followers

- Stopped enslavement when sent to Dreamworld for high demerits
- Added portal effect when Sanguine sends you back
- Improved detection of Devious Devices during punishments
- Fixed: Added gender requirement and device detection to whore / dance scenes
- Fixed: Added Frostfall as master file to the Frostfall add-on for SD.
- Fixed: Submit key registration was missing when game saved during enslavement
- Fixed: Detection of hands released if Devious Devices equipped
- Fixed: Positive demerits goal. Should be negative at all times.
:: This also fixes the 'lets not talk about this anymore' lines of dialogues at early stages

- New requirements
:: SexLab Arousal
:: PapyrusUtil

- SexLab Aroused integration
:: Set one Coveted reaction to trigger by any humanoid NPC when arousal is high enough

- Dangerous night compatibility
:: Added code to turn DN off while in Dreamworld
v1.09 - 2014-01-15

- Small atmospheric changes to dreamworld
- Changed visual effect of dreamworld collar
- Added gender restrictions and devious devices checks to sex scenes with Sanguine
- Added 'sorry' effect to 'Please' dialogue
:: Using this option will grat you temporary 'passive' option if you are deep in the red and want to change your way back

- Fixed: Random selection of destinations from sanguine world
:: Sanguine will send you back where you come from for awhile, then will send you back to a safe place, then a random place
:: After 10 trips, Sanguine will be bored with that game and ask you where you want to go
- Fixed: potential cause of log spam and crash in dreamworld
- Fixed: added dialogues to Sanguine if PC gets to Dreamworld before being enslaved and released a first time

v1.08 - 2014-01-13

- Remove dragons from lust attacks
- Added distance requirement for enslavement for spell and direct hits
:: Master needs to be close enough for enslavement (twice further for arrows)

- Changed visual effect for dreamworld collar
- Removed bindings after teleporting back from Dreamworld (and kept collar and gag for visual effect - both are just cosmetic and removable).
- Added chance of either sex or punishment to the new 'Please?' dialogue
- More tweaks to punishment scenes

- Made sex and punishment scenes independant of slavery quest
- Added devices detection to sex scenes (Coveted and punishments/sex)

- 1.08a
:: Fixed source of log spam from Devious Devices detection
:: Fixed source of stuck whipping scenes
:: Set whipping as punishment for first two days of enslavement. Zaz punishments come after that.

v1.07 - 2014-01-13

- Added 'Can I go with you?' option to switch Master
- Added more dialogues to Master (Please?)
:: Not doing much for now... place holder for later
- Fixed: Release hands at start of 'Indentured servant'
:: Hands released only under -20 demerits. Master doesn't trust you enough before that.
- Fixed issues with Coveted comments
- Added naked option to Coveted
:: If PC fully naked and NPC has low morality
- PC sent back from dreamworld with full slave gear

- Add dialogue option 'I have something for you'
:: Open gift menu and give Master inventory
- Set enslavement sex scenes to Aggressive
- Set variable shackles slowdown effect
:: Effect cut in half during enslavement (after 10 enslavements - slave getting used to chains)
:: Effect cut down further escape (reduced influence from missing Master)
- Restored chance of showracemenu on (anger) comments
- Changed visual effect on bloody collar
:: Not working for some people
- Removed shackles and binds from punishment items
- Test compatibility with Devious Devices
:: Add smarter detection of Devices keywords and fill in with regular irons when possible.
:: Assumption is that Master will not have keys to unlock already installed devices (and may be pissed about that)
:: Fix detection of armbinders when adding bindgings to slave
:: Unequip Devious Devices gag if in Dreamworld
- Adjustments to Passive / Anger answers
:: Corruption - chance of answer based on direction of demerits

v1.06 - 2014-01-10

- Checked if SD is making use of custom animations or if is it using default files from FNIS.
- Improved broken Dance and Torture scenes
- Removed hate rape from Sanguine’s world and from Falmers
- Balanced slowdown effect (reduce it a little)
- Added gender checks on Coveted comments
:: Both genders covered for all attacks types except for civil war factions (only men attack for now)

v1.05 - 2014-01-07

Highlights

- Improved Sanguine's Dreamworld
- Full 'no death' behavior, with visits back to Sanguine when you die (you can still die until you sleep after your first enslavement is done)
- Many updates to enslavement scenes (Dance and punishments are back)
- Added compatibility between Estrus Chaurus and Falmer enslavement
- Many tweaks and bug fixes (see below)
- Update 1.05a: Added missing translation files and MCM resources
- Update 1.05b: Fixed broken release from slavery ('Help me' dialogue)
- Update 1.05c: Tweaked 'Help me' dialogue
[spoiler]
Core updates

- DLC add-ons are now enabled by default if they are found in your load order.

- Added rape on failed enslavement attempts
:: May happen while PC is in weakened state
:: Enabled creatures only if PC is naked or wearing chains

- Updated Sanguine Artifact behavior
:: Only visible in Dreamworld (revealed by influence of Daedric world)

Sanguine's Dreamworld

- Updated the look of Sanguine himself (closer to Lore) and made him drunk
- Atmospheric updates to Sanguine's dream world
:: SD has its own dream world based on Misty Grove with Human and Dremora victims

- Restored original intent of the mod
:: Until your first enslavement, you can die
:: After your first enslavement, Sanguine brings you to his domain and starts toying with you
:: After that, you will be brought back to Sanguine when you are near death (without a chance of enslavement) and on very high demerits during enslavement. Sanguine will eventually send you back to a selection of safe and less safe locations (surprise). Right now, he sends you back to where you were killed (with a safety teleport system hidden next to him)
- Health is restored after teleporting to Dreamworld
- 'Invisible dog fence' spell for slave collar to make escape harder


Enslavement

- Added experimental willful submission to a new Master
:: Only for runaway slaves in hardcore mode for now
- Demerit goal and payout gold are now variable and based on master confidence and morality
- Chains, shackles and collar were missing some keywords from Zaz
- Added popup menu to make race menu changes optional
- Added minimum of 3 days enslavement before asking to join or leave
- Rebalanced demerits
:: Made sure change is small when Masters change their mind
- Added guards, cart drivers, couriers and ghosts to prohibited faction
- Wrist bindings will negatively affect pickpocketing only if Hardcore option is on
- Use Demerits value to decide randomness of sex vs punishment
:: High demerit = high chance of punishment
- Tracked down where bindings are added/removed after scenes
:: In general, the whole system to make hands free / tied needed to be checked again

- Indentured servant
:: Removed wrist irons during quest / keep ankle irons or add them if missing
:: When quest complete, added wrist irons again (do not remove ankle irons)

- Falmer enslavement
:: Increased brightness of falmer glow
:: Reduced duration of falmer glow / added side effects
:: Estrus Chaurus compatibility (now you are really a bug breeder)

- Rewrote scenes with autopilot off
:: Master whipping until action is complete
:: Made intent more visible (Message box with current task expected by master - to your cage, now!)
:: Sex scene - anger / passive dialogue still playing straight SexLab and not calls to scene
:: Dance scene updated
:: Added safety timers to most scenes to prevent infinite loops

- Fixed: Prevent friendly fire enslavement
- Fixed: Added ankle shackles by default (to prevent easy escapes)
- Fixed: Added job / faction requirements to 'help me'. NPC needs to have tools to release you (to prevent asking other bandits to release you too easily)
:: Special exception for followers and spouse with good morality.
- Release / Help me dialogue
:: Justification of two Help me dialogues
:: While enslaved, 'help me get away from my Master' - easy release. Remove only punishment items / free from enslavement
:: After enslavement, 'help with my chains and collar?' - tools required

- Added shock and weakness effect to collar in case of escape.
:: similar to invisible fence for dogs
:: Weakness effect stacks as you stay away from your master (to allow them to catch up with you)
:: Shock shield protects your master's investment during escape attempts (you)
:: Both effect vanish when master is near you or after about 10 minutes of being released.

- Dance and whoring options are reserved to enslavement only
:: They cause issues out of enslavement. This filter is temporary until we find a solution.

Coveted

- NPCs will hate rape you in these situations:
:: randomly if their relationship rank is <0 (not friendly)
:: if you are in windhelm, and you are not nord or breton, and you are not friendly with the Stormcloaks
:: if you are in Solitude, and you are not imperial or high elf, and you are not friendly with the Legion
:: if you belong to one faction in civil war and meet someone from the opposite faction
:: Other surprise situations...

- Response to nudity will be gradual once you visit Sanguine's realm
:: At first, only drunk people will attack you
:: More people will attack you after Nude comments after a few visits to Sanguine's realm
:: Nude comments and attacks happen regardless of what you wear (that's the Sanguine effect :) )
- Attacks are customized to match the personality of the attacker
- PC is considered a Victim in SexLab animations
[/spoiler]

v1.04 - 2013-12-27

- Falmers enslavement
:: Fixed broken sex options from Master
:: Disabled 'join' option
:: Fixed broken force feeding of falmer items
:: Made PC glow in the dark temporarily as a by-product of sex

v1.03 - 2013-12-26

- Renamed zip file to avoid issues with NMM identifying the wrong file
- Updated the mesh of Sanguine Artifact to match the new equip slot for clothing compatibility
- Simplified initialization
:: Add on for DLC and Frostfall activated by default if enabled
:: Default options tweaked
- Removed sex light
- Removed some debug messages
- Master follows PC more easily in case of escape / not long enough yet
- Clean up of Thugs slave quest
:: Added shortcut to Mistwatch ('Are we there yet?'... nag the Master to get it to work).
- Added Falmer enslavement
:: Basic support for now (no quest yet and no ending except by escaping)
- Changed conditions for release after escape (Help me)
:: New options are based on Assistance and Morality of NPC (need more tests)
:: 'Help me' now works with any NPC while you are on the run
- 'Hungry' and 'Thirsty' options now work with any NPC

- Spriggan quest
:: Infected NPCs can trigger Flowering Spriggan quest. Either exclude them or handle them correctly (host armor missing)

Fixes provided by jonjonzz

- If the thug quest is currently running, any new masters (including the one in mistwatch) will not evaluate any of their packages.
- The current patch is not compatible with Devious mods and many other mods due to the way the items are removed from the player upon enslavement.

- Make Vigilants of Stendaar hostile when wearing armor
- Allow quest to progress if the book is found before hearing the magic comment.
- If host armor is unequiped or removed, add it back immediately
:: Check regularly and add it back again if missing (roots grow again)

v1.02 - 2013-12-16

- Alleviated some issues with 'PC frozen in place' after enslavement scenes

- Extended range of leash outdoors
:: Removed 'pull back' effect from the leash
:: After PC walks up to one leash length, Master follows PC for a while
:: After PC walks up to two leash length, PC considered a runaway slave and countdown to release starts

- Changed dynamic of hands bound / released
:: Hands bound after whipping / released after sex (passive)

- Disabled dance sequence / kept only train
:: Dances broken for some reason / could be another mod or one of my tweaks

- Fixed bad default value for spriggan enslaved variable
- Fixed missing properties in some dialogue scripts (causing errors in logs)
- Rewrite properties to avoid errors in log
:: New array for use in _sd_snp script
- Allow both passive and anger reactions in parallel

- Master will follow if outside of range (instead of automatic leash)
:: Lead / nudge master somewhere else
:: Make sure last Master still follows after escape

- Renamed 'Master' to gender neutral 'Owner'
- Added messagebox to force pause on enslavement

- Blacksmith can help remove chains

v1.01 - 2013-12-11

- First release