---
layout: home
title: Changelog
---

Release notes history

0.9.6.2

* Performance: enabled graphics jobs in linux (steam deck)
* Performance: some other internal engine changes.
* Performance: limited fmod instances when multiple sounds like explosions play together

0.9.6.1

* Fixed: run was losing some values (like selected difficulty) when jumping to next asteroid.
* Fixed: debris now can't go outside of the world.
* Fixed: projectiles collide with world limits now.

0.9.6 - Difficulty 

* Changed: now difficulty is selected when starting a new game.
* Changed: difficulty can be changed during run, selection window is inside options.
* Changed: removed credits window from options when inside the game.
* Changed: added again base ship auto repair while idle.

0.9.5.8

* Added: artifact explode in pieces sequence after beating the anomaly.
* Added: current run stats window in pause menu.
* Removed: asteroid data window in pause menu.
* Changed: now override savegame is delayed to hangar to allow the player to test a new ship without losing the savegame.
* Changed: now hangar is unlocked after played the game for the first time.
* Changed: more small performance improvements.
* Added: hidden cheat in ship selection to start a new run with the shuttle (destroy top left terrain block with shuttle). 

0.9.5.7

* Fixed: game difficulty was affecting how anomaly do damage to asteroid and unstable terrain blocks damage too.
* Changed: hud timer uses now bigger font to make it more visible too.
* Changed: now bomber ship is unlocked first to show different gameplay faster.
* Changed: exposed bomber recoil configuration.

0.9.5.6

* Fixed: removed mouse auto hide feature, if using kb+mouse mouse should be visible all the time.
* Changed: increased a bit numbers in game hud to make it more visible, increased also size of ship health bars.
* Changed: anomalies shouldn't spawn super fast another unit when others destroyed.
* Changed: ship bomber blast radius upgrade is now a range multiplier per level, like 1 + 0.2 in level 1 and 1 + 0.4 in level 2
* Changed: ship bomber blast radius starts in 1 terrain block and grow up to 3 terrain blocks in level 5.

0.9.5.5 

* Fixed: anomalies keep attacking dead units.
* Fixed: try to not show mouse cursor while using gamepad.
* Fixed: buy multiple stations before ui closes if pressing gamepad submit button fast.

0.9.5.4

* Fixed: some performance improvements, still need more work but it should run a bit faster now on steam deck in huge asteroid.

0.9.5.3

* Fixed: asteroid code window text overlap in some languages.
* Fixed: anomaly collider big while spanwing if anomaly is leveled up.
* Fixed: multiship controls in ship selection and some delay after switching ships to not auto select previous by mistake.
* Fixed: tech ui wasn't updating cost after a recent fix to keep up previous ui selections.
* Fixed: open ship menu shouldn't turn off all notifications, only the open tech menu one.
* Changed: slowed down the anomalies auto level up speed and limited to max 2 anomalies spawned in parallel.

0.9.5.2

* Fixed: stargate wasn't opening in chillout mode after traveling
* Fixed: ship menu now keeps the last selection and doesn't regenerate all the time.
* Fixed: language selection on launch wasn't reacting to mouse.
* Fixed: better reaction on stats when doing the uppercase/lowercase but still there is an issue first time selected.
* Changed: new thrusters sfx for enemy attackers.
* Changed: debris generate a bit more away from the asteroid.
* Changed: stargate in chillout mode opens when 20% of the asteroid mined if the timer didn't work for any reason (mainly previous savegame)

0.9.5.1 - EARLY ACCESS RELEASE

* Added: asteroids get a bit more resistant when traveling after beating the anomaly.
* Fixed: anomaly notification when loading a savegame with anomalies active.
* Fixed: bug when loading chill out savegame. 
* Fixed: fixed miners getting inside the asteroid sometimes (I hope xD), they were disabling all collisions when dropping minerals to another unit, now they just disable collisions against minerals.
* Changed: enemy anomaly attack unit now has more range and prioritizes closest target. 
* Changed: enemy attack units can't get minerals now.
* Changed: enemy miners can get dark matter now.

0.9.4.1

* Added: translations for new texts in the game.
* Fixed: miners now go to asteroid without stopping in the middle to wander.
* Fixed: miners now bring minerals to bases and the ship again.
* Fixed: anomaly mode don't start next asteroid spawning anomalies on the first seconds.
* Changed: ships have no base regeneration now by default, only the driller has, testing if it is useful to invest in regen earlier or not, right not it felt more optional.
* Changed: miners now should drop minerals in a passive way if there is a structure or ship close to them, even while doing something else.
* Changed: anomalies level up a bit slower now (3 mins instead of 2 mins)

0.9.4 - Anomaly progress

Anomaly grows slower and randomized between different things like spawn rate, anomaly level (damage+hp), etc, and kept when traveling to next asteroid. Activating the artifact makes the game spawn more anomalies but doesn't change their level to max anomaly damage+hp now, it keeps current anomaly level.  

* Added: drones and stations count in hud.
* Fixed: show stargate open indicator again.
* Fixed: local coop can beat anomaly in stop anomaly, only first player can build artifact.
* Fixed: bug with enemy miners when going to bring minerals to a killed anomaly when loading savegame.
* Fixed: bomber turret continued attacking after exploding in pieces.
* Fixed: repair drone is more visible when moving over the asteroid.
* Fixed: stations had some invisible collider while they were building that was blocking the path.
* Fixed: tabs navigation sound effect with mouse click.
* Fixed: enemy and friendly miners should turn off the mining ray faster when not mining anything.
* Changed: dark matter can't move over the terrain.
* Changed: terrain explosives do a bit of damage to player again.
* Changed: new sound effects for bomber ship attack.
* Changed: chillout and custom modes are locked until stop anomaly is played at least once.

0.9.3

* Added: artifact tutorial first time it was assembled.
* Added: travel enabled notification once the game ended or playing in chill out mode.
* Added: gamepad move with dpad optional
* Fixed: savegame can't be continued if ship destroyed/defeated.
* Fixed: anomaly indicator don't overlap with hud.
* Fixed: sometimes stations were visually in wrong positions after spawn.
* Changed: technology cost is now incremental based on how many tech is installed.
* Changed: stargate opens when can be interacted in ship selection and local coop.
* Changed: stargate spanws close to the asteroid and has more vision range now.
* Changed: asteroids have more terrain in default generation now.
* Changed: changed to skip some frames instead of switching to slowmo, just to see how it feels.
* Changed: rebalanced dark matter extraction from enemies and tech cost.
* Changed: anomalies gets more hp per level but less hp regen.

0.9.2.2

* Fixed: camera centered on ship after artifact explosion
* Fixed: ship upgrades after travel to next asteroid.
* Fixed: show current minerals in continue savegame, not accumulated value.
* Fixed: game can be saved and continued after beating the anomaly. 
* Fixed: correct terrain percentage after load savegame.
* Changed: now stargate is activated chill out after some play time in order to be able to jump to other asteroids. 
* Changed: updated to Unity 6.6

0.9.2.1 - Jump to asteroid

* Added: added back a way to continue playing by jumping to next asteroid and keeping current ship progress (minerals and upgrades).
* Added: new Scrap Station that generates scrap over time. 
* Fixed: camera centers between ship and artifact and ship has more weight when centering.
* Fixed: looking direction (small arrows) hidden while objects not active (bomber turret mainly)
* Changed: restored keep progress (minerals) from ship selection when starting a new game.
* Changed: custom mode menu only shows unlocked asteroid sizes now.

0.9.2 - Space stations anywhere

* Added: game is paused after continuing a game and need player action to resume.
* Fixed: show main menu instead of quit and save in ship selection and coop.
* Changed: now stations can be built directly by the ship anywhere.
* Changed: now iron can be attracted from longer distances.
* Removed: holders and build stations close to others.

0.9.1.3

* Added: more sound effects.
* Fixed: drones stuck in edge of the world.
* Fixed: anomaly in wrong visual state after loading savegame.
* Changed: special notification sfx for anomaly spawn.
* Changed: custom run now shows different modes to select from list.
* Changed: changed a bit artifact to auto load from damage to anomalies.

0.9.1.2

* Fixed: asteroid savegame file name was appending file extension twice.
* Fixed: drones invalid states after loading game.
* Fixed: save anomalies internal progress
* Changed: reduced a bit dark matter spots in the terrain and reduced how much they have.

0.9.1.1

* Added: show the game mode and asteroid size in continue game window.
* Fixed: continue game was showing wrong unlocked tech count.

0.9.1 - New Savegame System

* Added: ui to show current artifact pieces (only in stop anomaly mode).
* Changed: activated savegame again but now it should save the current asteroid progress (work in progress)
* Changed: enabled driller ship, unlocked after a couple of runs.
* Changed: bomber ship does a bit less damage now terrain node have less hp in general.

0.9.0 - One Asteroid

* Added: custom mode with sliders to customize the generation.
* Added: chill mode without anomalies nor artifact (work in progress, need to define the objective there)
* Added: dark matter spots in the asteroid.
* Changed: artifact now attacks anomalies directly and charges with dark matter (wip)
* Changed: asteroid data now shows asteroid code, size and seed (might show asteroid generation data in a future version)
* Changed: artifact pieces are auto picked and once enough pieces they come out from ship and merge to create the artifact.
* Changed: removed artifact assembly now it is not needed (might reuse the visuals for another space station).
* Changed: blueprints now use old artifact pieces visuals since they looked better, more like a chip.
* Changed: game starts by selecting the asteroid size not the game mode
* Changed: asteroid sizes are locked until previous asteroid was completed (wip)
* Changed: reduced building stations cost
* Changed: removed add to wishlist from several places since this is the build for EA.
* Changed: improved scout drone efficiency.
* Fixed: anomaly notification with no anomaly.
* Fixed: metagame unlocks notifications were blocking mouse interaction.

0.8.7.5 - Fixes (THIS WAS THE LATEST DEMO VERSION)

* Fixed: mouse interaction was being blocked in main menu

0.8.7.4 - Fixes

* Changed: asteroid selection confirm popup autoselects yes by default now.
* Fixed: removed neutrinium core (battery) icon from game hud.
* Fixed: show current song and play time in the pause menu.
* Fixed: bug when opening ship menu from pause menu before ship spawned.

0.8.7.3 - Fixes

* Added: indicator pointing to the stargate once the asteroid is completed. 
* Fixed: miners love artifact's aura and follow it forever and ever.

0.8.7.2 - Fixes

* Fixed: open ship menu when ship was destroyed.

0.8.7.1 - Fixes

* Fixed: projectile from enemy attackers when attacker was destroyed was failing when colliding.
* Fixed: duplicated statistics if continue playing after destroying the anomaly.

0.8.7 - Demo for Next Fest

* Changed: removed neutrinium cores, now asteroid must be completed to activate travel.
* Fixed: create new turret station after another was destroyed 

0.8.6.5 - Fixes

* Changed: anomalies block each other again but get almost no damage from other anomalies.
* Changed: anomalies hp regen was reduced a bit and delayed if damaged.
* Changed: both player and enemy miners have more mining power now.
* Fixed: adjusted a bit better the anomaly attack offset for targets in close range.
* Fixed: enemy attack unit can attack stations too.
* Fixed: ship autoregen vfx was visible after destroyed.
* Fixed: tremble device stops and do no damage if ship destroyed (reactivates on respawned)

0.8.6.4 - Fixes

* Changed: bomber ship now has some kind of recoil (pushback) when firing.
* Changed: drones can't get damaged by friendly units now.
* Changed: player ships get no damage from friendly units now (might change back in the future)
* Changed: buildings don't get damaged by friendly units now. 
* Fixed: bomber ship hits now close targets and bomb ignore friendlies for collisions.  
* Fixed: artifacts doesn't load super fast with dark matter.
* Fixed: enemy attack unit projectile offset to hit close targets.
* Fixed: enemy attack unit behaviour loop edge case.
* Fixed: bomber turret wrong projectile travel distance.

0.8.6.3 - Fixes

* Added: Russian (Русский) language support.
* Added: Portuguese (Português) language support.
* Added: difficulty settings to gameplay options
* Changed: instructions now have animated sticks to try to communicate better the game plays with two sticks.
* Fixed: sfx muted after deleting savegame

0.8.6.2 - Fixes

* Added: Japanese(日本語) language support.
* Changed: trying to make terrain more diverse with small terrain and attachments variants.
* Fixed: some internal bugs with path finding calculations edge cases.

0.8.6.1 - Fixes

* Fixed: amount texts for mineral density.
* Fixed: asteroid generation was considering some unused internal modifiers.

0.8.6 - Preparing for Demo Update

* Added: Simplified Chinese (中文) language support.
* Added: game auto pauses if gamepad was disconnected.
* Added: game auto pauses if steam overlay is opened.
* Added: open menu button redundancy with "west" button at least while no keymapping available.
* Changed: local coop player join now can open menu to go back and can select next asteroid normally.
* Changed: local coop runs can't be continued for now, but can be restarted if all ships destroyed during run.
* Fixed: leave asteroid text wasn't localized.

0.8.5 - First Run Experience & Metagame unlocks

* Added: metagame unlocks for double rays and bomber ships.
* Changed: first play goes directly to game without showing mode nor ship hangar.
* Changed: don't show the game mode selection the first time.
* Changed: moved some in-game notifications over ship to be in hud.
* Changed: removed ship selection in-game texts and changed to select asteroid.
* Changed: anomaly cores are now dark matter and all enemies spawn dark matter.
* Changed: dark matter is now required to build stations too.
* Fixed: show current run statistics in game stats in main menu.
* Fixed: outcome window wrong text.
* Fixed: demo complete text container to fit more text.
* Fixed: anomalies can't attack holders now.

0.8.4 - Unlock game content during runs

* Added: new window to select technologies to unlock from different options.
* Added: adding popup tutorials first time a new station or tech is unlocked.
* Changed: Now technologies are installed in the main base/stargate/mothership (still defining the name).
* Changed: now picking up a blueprint shows the unlocks window
* Changed: separated options for graphics from the gameplay options.
* Changed: increased bomber turret to have range 15 instead of 10
* Changed: removed anomaly explosion damage on death.

0.8.3 - Localization Support + Spanish

* Added: select language UI in game options.
* Added: started adding spanish version of the Game.
* Added: credits screen inside options menu.
* Added: autodetect language from steam and or system.
* Fixed: show only found technologies in outcome window.

0.8.2 - Space Stations

* Added: station holders to build other stations.
* Added: mining station that automatically spawns mining drones.
* Added: repair station that automatically spawns repair drones.
* Added: bomber station that automatically attacks enemies. 
* Added: scan station that automatically spawns explorer drones. 
* Changed: can't steal minerals from enemy miners unless they are destroyed.
* Changed: removed scrap repair factor (temporary test now that there is a repair station, etc), but added base auto repair factor.
* Removed: (temporary) removed the drones factories.
* Fixed: tremble device was spawning infinite sfx.

0.8.1 - Different Ships

* Added: New Driller Ship (wip)
* Changed: New visuals for Bomber Ship.
* Fixed: First level didn't have enough neutrinium cores to travel.
* Fixed: Gamepad rumble didn't stop when opening in-game menu.
* Fixed: Anomaly continued attacking the last target position.
* Fixed: Bug with some windows not properly opened/visible if the animation didn't complete (low fps or alt tab, etc)
* Fixed: Upgrades buttons focus lost when reopening tech menu a second time.

0.8.0 - Different Ships

* Added: Added Ship Selection Screen (wip)
* Added: New Double Ray Ship (wip)
* Added: New Projectiles Ship (wip)
* Added: gamepad disclaimer is only shown once.
* Added: anomaly spawns attack ships.
* Added: accessibility option to disable screen flashes
* Changed: internal changes to support different ship types.
* Changed: added vision range to stargate to find it on fog regen levels.
* Fixed: issue with some ui windows sometimes not showing.
* Fixed: strange edge case when animating the fog of war where animation frame was outside bounds.
* Fixed: radio ui song name doesn't fit.

0.7.18 - First experience improvements.

* Added: ship can be moved with right mouse button now, and interact with middle button (no instructions for now)
* Changed: reduced a bit the drones cost.
* Changed: asteroid generation now tries to grow in resistance faster.
* Changed: reduced a bit how anomalies progress over levels and reduced the number of spawns (wip)
* Fixed: gamehud wasn't opening again after disabling autohide.
* Fixed: asteroid selection popup wasn't working with mouse. 
* Fixed: try to fix strange mouse cursor behaviour in linux, I suppose it wasn't in pixel perfect positions so it looked weird.

0.7.17 - Mouse & Better 4k monitor support

* Added: initial version for mouse support to aim the mining ray. 
* Changed: separated audio and gameplay options, mainly to start separating in smaller windows for the future.
* Changed: master volume is not 50% by default on first open.
* Fixed: improved ui slider experience for mouse users.
* Fixed: working in fixing game scale factors for high resolution screens, mainly 4k monitors.

0.7.16 - UI Rework & Bug fixes

* Added: options toggle to show/hide playtime timer (hidden by default)
* Added: options toggle to autohide gamehud for a more immersive experience (disabled by default).
* Changed: adjusted drones cost after adding more gold to asteroids. 
* Changed: UI rework to use support new font to prepare for localization for the future.
* Fixed: weird font artifacts after changing ui scale. 
* Fixed: internals extra checks to try to catch some errors.
* Fixed: player stats tech and upgrades count on complete game were not being saved properly.

0.7.15 - Demo Update

* Added: now ui scale can be configured separately from the game scale.
* Changed: react to mouse over to autoselect upgrade or tech and improved scroll sensitivity in for those menus.
* Changed: adjusted stargate position for starting asteroid to try to make the ship don't hit the asteroid on spawn.
* Fixed: mouse autoselect object while scrolling with keyboard.

0.7.14 - Content & Fixes

* Changed: rebalance asteroid minerals per asteroid.
* Changed: ship stat upgrades cost re balance from previous change.
* Changed: can't jump to big asteroids from initial (tiny) one.
* Fixed: wrong stat selected on open stat window and try to recover vertical scroll location after open animation.
* Fixed: game mode selection when using mouse wasn't reacting properly and scrollbar was disabled.
* Fixed: ui elements sfx feedback when mouse over or clicked
* Fixed: cave asteroids generation was a bit broken and generating a lot of terrain more than normal asteroids.
* Fixed: small bug difference on spawning iron from terrain.
* Fixed: extra ray tech was sometimes in the wrong position.
* Fixed: adjusted some ui mouse vs gamepad/keyboard navigation issues, still have some others to work on.

0.7.13 - Content & Fixes

* Added: new tech right and left rays.
* Added: more placeholder (not in demo) drones, and changed some names and description there.
* Changed: initial asteroid is always tiny and has more minerals.
* Changed: duplicated gold generation but duplicated stats costs.
* Fixed: repair drone was repairing itself.
* Fixed: repair drone was repairing the explosive cracks.
* Fixed: pushback close to world bounds was leaving the ship outside the world.
* Fixed: miner drone can't be pushed inside the asteroid now, also it has new visuals.
* Fixed: destinations were always tiny or small.
* Fixed: flickering was too fast when super low on health.
* Fixed: bug when traveling to the last asteroids.

0.7.12 - Content & Fixes

* Added: Some new sound effects and reworked others (WIP).
* Added: New song "Late Bloomer" in the OST
* Added: Low on hp visual and audio alert.
* Added: New auto repair stat upgrade.
* Changed: Artifact assembly, artifact and artifact pieces visuals. 
* Fixed: Can buy next stat indicator was showing + when it couldn't be purchased.
* Fixed: Some internal when buying drones that might lead to other things working wrong.

0.7.11 - Local Co-op Fixes

* Added: support for continue game when playing multiplayer.
* Added: different ships and ui icons for each play.
* Fixed: keep each ship progress after travel when playing local multiplayer (can't continue co-op savegame yet)
* Fixed: removed camera audio listener when playing local multiplayer. 
* Fixed: in co-op friendly ships were not respawning in the location of the ship debris if pushed (note: can push debris to other locations and then respawn friends).
* Fixed: repair drone wasn't repairing anything.
* Fixed: minerals were multiplied when playing local co-op and jumping to next asteroid.
* Fixed: anomalies attacking ship debris in co-op.
* Fixed: "single" multiplayer game was overriding singleplayer savegame. 
* Fixed: blueprints now apply correctly to all players when picking them in local co-op 

0.7.10 - Local Co-op

* Added: Local co-op support to play with friends and family, but for now is a WIP, not done, and might not even be part of the game in the future but I wanted to play the game with my kids xD
* Changed: increased scout drone vision range and renamed to Mineral Scout to make his main task more clear.
* Changed: increased hp for all drones.
* Changed: increased repair drone search distance and fixed to consider all damaged allies. 
* Changed: UI for ship health moved to the center of the screen at the bottom.
* Changed: trying a new input configuration for gamepad dpad ui navigation to see if it improves some gamepads ui nav issues (xbox wireless controller, I am looking at you right now).
* Changed: important items now reveal vision once discovered, also emit particles and in some cases have some additional sfx in order to help finding them. 
* Changed: enemies can't attack the drones factory now.
* Known issue: when playing coop only first player progress is kept after travel to next asteroid

0.7.9 - Experience

* Changed: changed to use FMOD instead of unity default audio system, this will help in the future to have a better audio experience. 

0.7.8 - Quality Of Life

* Added: show saved asteroid information in continue button.
* Added: ship teleport in/out sfx when coming to asteroid and leaving.
* Changed: added again the try again button when ship destroyed, it restarts the level with all savegame data.
* Changed: continue game will start in the same asteroid when quit was selected.
* Changed: increased mining speed stat max levels to 8 and increment per level to 20% from 15%.

0.7.7 - Destination Selection - First Pass

* Added: now player can select next destinations in stargate.
* Added: current asteroid info in pause menu.
* Changed: more performance improvements.
* Changed: increased anomaly damage and accuracy, and separated a bit difficulty per anomaly level.
* Changed: reduced hull improvement costs but now it also uses scrap.
* Changed: increased miner drones mining speed and now they don't have friendly fire.
* Fixed: gamepad rumble on ship damaged.
* Fixed: don't show gamehud error feedback when stat at max level.
* Fixed: properly select first stat when tech menu is open for the first time. 

0.7.6

* Added: now some asteroids can be inverted which are more like caves in some way giving a different exploration.
* Changed: improved performance for some ui.
* Changed: changed visuals for boundaries to see if it feels better and/or make it more clear with not being part of the asteroid.
* Changed: improved general performance of the game.
* Changed: now artifact pieces should be autodestroyed once the artifact starts building.

0.7.5 - Small Adjustments

* Changed: anomalies are auto revealed when close to the ship.
* Changed: improved tech menu selected tab and element communication.
* Changed: tech menu can be opened from pause menu now.
* Changed: tech menu shows some ui to understand which element is selected for unknown technology.
* Changed: unstable terrain nodes (explosive ones) reveal vision now when they explode.
* Fixed: options menu navigation from close button.
* Fixed: anomalies can't attack the stargate (which is invulnerable right now so it makes no sense)

0.7.4 - Progression

* Added: the game can be completed again in the fourth asteroid.
* Added: now enemies should be able to move better in order to return to closer anomaly portal to deliver minerals.
* Added: new building, the artifact assembly (it reuses and old structure assets, will try to make something different in the future).
* Changed: had to force clear the run data to be sure the proper progression, so your current run progress will be lost (if you had any).
* Changed: updated to latest unity version.
* Hotfix: continue button was active even when savegame couldn't be continued. 
* Hotfix: new savegame with no run data was failing too.

0.7.3 - Travel

* Added: show how many artifact parts were collected, only applied after escaping the asteroid with it.
* Added: basic size, minerals and density progression when traveling to next asteroid. 
* Added: enemies have some basic threat progression when traveling to next asteroid.
* Changed: now drone factory is spawned close to the stargate and only after first asteroid.
* Changed: some internal optimizations for vision/fog.
* Changed: changed back to do small damage with unstable mining now there is an easy way to recover hp from debris. 
* Fixed: highlight and show error on mineral costs, again xD. 
* Fixed: Anomaly portal can absorb minerals (is absorbing blueprints as well... should it?).

0.7.2 - Travel

* Changed: Find artifact pieces in order to travel to next asteroid (work in progress). 
* Changed: Unstable mining reduced damage to 0, and increased a bit the pushback.
* Changed: Ship auto repairs itself when collecting scrap.
* Changed: Some stats have higher cap and some others lower now.
* Changed: Related to last one, ship starts with some lower base stats but upgrades changes are more powerful now.

0.7.1

* Added: basic mouse support with virtual cursor to interact with UI.
* Fixed: updated unity to fix vulnerability issue

0.7.0 

* Fixed: close confirm popups with back or escape was leaving the game unplayable in some cases.
* Fixed: navigation issues when selecting the outcomes tech window.
* Changed: initial gamepad disclaimer text.
* Changed: disabled tutorial mode for now since it doesn't say anything and the initial scroll works strange.

0.6.16 - DEMO RELEASE

* Added: Analytics and Crashes Opt-in popup on main menu (only once)
* Added: Analytics and Crashes Opt-in toggle in options menu (disabled by default)
* Fixed: Added more delay between open/close tech and pause menu to see if the xbox controller issue is solved.
* Fixed: Main menu press any key is any key now.
* Fixed: Instructions now says press submit to continue.
* Fixed: Feedback on UI when not enough resources wasn't working.
* Fixed: Anomaly had extra difficulty after adjusting projectile spawn position, reduced projectile speed and spawn position a bit and added some vfx to show incoming attack.
* Changed: Cheats are now disabled by default (can be activated with -cheats command line).
* Changed: Reduced a bit chance of blueprints per level.

0.6.15

* Changed: Increased chance of getting blueprints but also limited to 3 to 4 per asteroid.
* Changed: Don't show more blueprints after unlocking all tech.
* Changed: Tech menu navigability with left/right buttons.
* Changed: New icons for Iron and Scrap minerals.
* Fixed: Enemy attacks were being rendered over the fog.

0.6.14 - DEMO WIP

* Added: Confirmation when starting new game if there are run that can be continued.
* Changed: Activated Steam Cloud Save.
* Changed: Separated tech menu (select button) from game pause (start button).
* Changed: Show LB/RB or A/D for tab navigation depending the current input.
* Changed: Anomalies attacks don't hit each other, so now there are more bolts traveling to the player.
* Fixed: Sometimes basic minerals were pushed far away instead of picking them.
* Fixed: special case where music playlist failed to set, it was failing when trying to play next.
* Fixed: Visual issue with game mode selection.

0.6.13

* Added: New Tech Tremble Device (or how I call it: ball of destruction).
* Added: Gamepad rumble toggle in options menu.
* Added: Gamepad rumble on picking minerals. Tested rumble on mining but didn't like it yet.
* Added: Started Steamworks integration (for now just open wishlist link in steam itself).
* Changed: Now scrap can be seen when destroying debris with the ship, added a small collect delay to both scrap and iron.
* Changed: Adjusted a bit scrap and iron spawn and pickup to make it more satisfactory. 
* Changed: Now options is menu is a separated popup to start adding more things to configure.
* Changed: Added a bit of deadzone for both sticks since some old gamepads are a bit more sensible and ship was showing the ray all the time (might be an option in the future)
* Fixed: Forever gamepad rumble if game paused during a rumble. There are still some edge cases with rumble in some devices that I am trying to fix but at least the obvious one was fixed. 

0.6.12

* Added: New Tech Dkeeper available to unlock in tech menu.
* Added: new upgrade to improve ray distance.
* Added: mineral names in instructions popup as a temporary solution to name minerals.
* Changed: selected palette is saved now so it is the same after restarting the game.
* Changed: hud minerals order, now scrap is the second mineral in the ui.
* Changed: removed select destination popup for now, level is generated from game mode parameters.
* Changed: adjusted initial vision around ship and slowed down fade out.
* Changed: notification is now incoming anomaly not warning: incoming enemy, don't want to say anything at first of being an enemy.
* Changed: company logo splash now reacts to selected palette.
* Removed: experienced miner upgrade which wasn't working fine and wasn't clear (gonna re add it as a tech maybe in the future). 

0.6.11 

* Added: new placeholder game mode selection after pressing new game.
* Added: main menu has access to some options now.
* Changed: enemy miners attract and collect basic minerals (iron and scrap).
* Changed: ship is vulnerable again after pressing keep playing.
* Changed: more sound effect changes.
* Fixed: fix to cover the screen borders in some resolutions, I hope this time works xD. 
* Fixed: savegame bug when started new game and game was force closed after that (without leaving with save and leave).
* Fixed: now ui sound effects volume is affected by sfx slider too.
* Fixed: special case of trying to travel (and save the game) after completing the game. For now the game will allow that but in the future that will change. 

0.6.10

* Changed: reduced a bit the extra empty size for asteroids.
* Fixed: blueprint tech unlock after loading savegame.

0.6.9

* Added: first version of save game and continue, for now just keeping the ship progress only (upgrades, tech, minerals) but not the asteroid.
* Changed: improved explosions performance when spawning lots of basic mineral.
* Changed: added more window open/close animations.
* Fixed: tech panel was failing when all possible tech was found.
* Fixed: installing again installed tech was consuming minerals again.

0.6.8

* Changed: removed trading station for now, and reduced tech install costs.
* Changed: levels have more empty space around asteroids now to make small levels more enjoyable by reducing the confinement feeling.
* Changed: Vsync is on by default now, later I will add more graphics options.
* Fixed: unstable mining ship damage reduced to just 0.1hp (it was doing 2hp but was a bug) only if inside some close distance, otherwise it just does the pushback.
* Fixed: dpad navigation inconsistencies on Steam Deck.
* Fixed: control instructions now visually cover the game.

0.6.7 

* Added: exit dialog when quitting the game.
* Added: ui navigation and buttons sound effects (wip)
* Changed: a lot of new sound effects.
* Changed: can press esc/back to escape from upgrades scroll in outcome window now, that window needs some work for sure but at least the normal esc reaction works now.

0.6.6 - Demo WIP

* Added: Icons for steam and discord links.
* Changed: Show outcome window with game stats when quitting.

0.6.5 - Demo WIP

* Added: more tech placeholder to give idea of other tech the game is going to have but not available in demo. 
* Changed: travel station can't be killed by anomalies now.
* Changed: use d3d11 by default in windows instead of d3d12 to try to solve some graphic device issues.
* Changed: show outcome window after pressing keep playing the game and then decide to leave.
* Fixed: ship hp ui not showing ship at max hp after drone repair.
* Fixed: music loops again after defeating the game and select keep playing.

0.6.4 - Demo WIP

* Added: toggle to invert colors to start showing the game allows color changing.
* Added: button to randomize palette (not gonna be like this in the final game) and reset to default.
* Added: confirmation dialog to delete stats.
* Added: confirmation dialog to quit game.
* Added: wishlist call to action in multiple places, for now just the link, in the future will be with steam overlay.
* Added: play game sub menu, to show multiple game options like continue (doesn't work yet), new, sandbox, custom.
* Added: some Not Available in Demo popups for Custom mode and Sandbox mode (not implemented yet).
* Changed: space portal is never spawned close to the ship now.
* Changed: disabled arrow keys tabs navigation in the pause menu since it had some issues, added TAB as button now, and will add a way to move the cursor to the tab itself and change it from there with arrow keys. 

0.6.3

* Changed: allied miner drones collect minerals directly to the player.
* Changed: reduced a bit ship and drone hit points to make it a bit more dangerous to take damage. 
* Changed: internal changes to support palette swap in the future and also different resolutions.
* Changed: game should adapt better to different resolutions now, and more pixel perfect.
* Changed: terrain is more resistant now, quick test to see how to make the void ray and ray upgrade more important and to also not be able to complete the game in 3 mins.
* Added: can change the game scale in the options ui.
* Added: small extra vision where the ship starts to show a bit more of the surroundings.
* Fixed: enemy outside screen indicators are now always in the screen borders.
* Fixed: procgen sometimes placed the ship too close to the artifact and made it outside the terrain or even not spawned.

0.6.2

* Added: player stats in main menu with different data like how many runs, time played, asteroids visited, etc.
* Added: gamepad right stick can navigate ui now.
* Changed: stars have multiple parallax layers, this is a test, not sure about it yet.
* Changed: repair drones try to move better to repair targets.

0.6.1

* Changed: Inverted trade station ui to show first what you want and then the cost.
* Fixed?: Added extra checks to try to avoid bug happening when drones attach minerals to bring to ship or anomaly.

0.6.0 - Space Stations

The objective is to get test a bit how it feels having to explore to discover useful buildings and also how it feels to have to go back and forth, and not having all the actions in the ship.

* Added: Factory Space Station, spawned somewhere around the asteroid, removed drones from ship's tech menu. Build a drone takes some time now.
* Added: Trader Space Station spawned somewhere in around the asteroid, allows you to trade minerals (for now).
* Added: Friendly Miner Drone.
* Changed: Removed try again button which wasn't allowing to try again same level, it was just restarting everything, changed the continue to main menu to be explicit.
* Changed: Now drones have less hp and are targetable by anomaly attacks.
* Changed: Healing drones now heal like before, consume minerals while doing that. 
* Changed: All Space Stations have a lot of hp but can be destroyed and drop lots of debris. Repair drones can fix them.
* Changed: Removed iron cost from all tech installs.
* Changed: Enemy miners visuals are a bit more different than friendly miners now.
* Fixed: Anomaly attacks now consider closest target.
* Changed: Configuring an internal crash report tool to check for errors. 

0.5.4 - More stuff to do

This is a work in progress change, but wanted to upload something after so much time.

* Added: Enemy miners spawned from anomalies.
* Changed: Now anomalies don't fire random attacks.
* Changed: Increased a bit some mineral shape sizes in order to try to help a bit more to identify them visually.
* Changed: Drones and enemy miner spawn scrap mineral directly on death instead of spawning debris.
* Changed: Proc gen now tries to target different densities for each main mineral type.
* Changed: Space portal to travel to other asteroids is spawned with level generation.
* Added: new song named Shards by Unf0ld.

0.5.3 - Stability (bug fixing)

* Fixed lots of small internal bugs that might be making the game a bit unstable after playing some time.

0.5.2 - Replay & Progress value (content update)

* Fixed: try again button regenerates level now.
* Changed: Reduced portal cost to not require 1 anomaly core.
* Changed: Disabled ship collision damage for now.
* Internal: Minerals generation is integrated as new step in new procedural generator. 
* Changed: Disabled mineral core spots generation for now.
* Changed: Healing drone now heals the ship for some amount and autodestroys itself after that, doesn't consume drone slots.
* Changed: Hud for ship hitpoints now show some bars instead of a number and % to see if that helps a bit more understanding the current hp, did some damage rebalance too.
* Changed: Scout drones now explore the asteroid and reveal minerals.
  - They don't consume minerals anymore.
  - They die after some time.

0.5.0 - Replay & Progress value

* NEW: now asteroid shape is being generated with procedural generation and then the minerals are added over that shape.
  - Used seed and asteroid size debug in pause menu to regenerate in case there are some bugs.
* Added: buildable Travel Portal to allow the player to travel to next asteroid.
  - It is an initial exploration of "starting the asteroid in a better state", but the solution will probably change.
* Changed: terrain fill to try to reflect its current resistance. 
* Fixed: now playlist continues with next song if game is paused.
* Fixed: Don't show multiple artifact in the terrain, first one found becomes the main one (the others are deleted).
* Changed: Mineral core spots now show different states based on their current resistance.
* Fixed: some elements were being spawned at 0,0 on start and overriding themselves sometimes and/or being auto destroyed if no terrain there.
* Chest generation is removed, it is cool but not changing gameplay yet so I prefer to have it off for now.
* Fixed: advanced scanners stat.

0.4.2 - Content & Experience Update 2

* Added mineral core spots where you can get multiple of the same mineral.
* Added small particle for reveal mineral attachments. 
* Added chests that provide multiple random minerals.
* Removed supply boxes for now.
* Now blueprints are generated randomly in the asteroid like everything else.
* Fixed asteroid nodes having multiple elements inside at the same time (or not?, maybe it is not fixed).
* Added some small variation to the level generation.
* Performance improvements

0.4.1 - Content & Experience Update 1

* Added error feedback when no minerals to buy stat or tech.
* Added camera shake options to set intensity or even disable it.
* Added Radio Station to the pause menu showing current song name, time and duration.
* Added two new songs and now songs are now shuffled.
* World is a bit smaller now to experience finding stuff easier.
* Can continue playing after beating the game.

0.4.0 - Artifact & Interactables

* Artifact 
  - Has to be found in the asteroid now and manually activated. 
  - Now Ship collects minerals normally after activation, and artifact process collected minerals from it.
  - Manual activation popup contains artifact info but also in pause menu after activation.
* Trying some mining asteroid experience improvements 
  - Terrain nodes are bigger now. 
  - Particles on terrain node mined 100%.
  - Terrain nodes tremble while being mined.
  - Terrain nodes are unattached and can be pushed away, etc, when no neighbours (base for another idea in mind)
* Changed tech and stat costs, now installs use anomaly cores.
* Others
  - Scrap is heavier now to push it less distance while mining.
  - Highlight minerals in hud for selected stat or tech cost.

0.3.5 - Tech Update - 3rd Pass

* Changed tech menu to have the Stats Window that can be upgraded with minerals from the beginning.
  - Stats costs are incremented per stat level.
* Removed xp bar and level up popup window.
* Improve tech menu motivation/usage
  - Added hud notification to motivate opening menu first time.
  - Changed to not say which tech you picked up when finding blueprints.
* Added supply boxes with some random minerals inside (and sometimes blueprints too)
* Other changes:
  - Mining ray now applies small force to targets.

0.3.0 - Tech Update - 2nd Pass

* Level up by mining and select basic upgrade to improve in popup window, no minerals cost.  
* Tech (build and install) and Upgrades are in different tabs.
* Changed a bit costs between Buildable and Installable Tech Modules.
* Changed a bit mineral icons to try to make them more clear what is what.
* Terrain nodes are a bit bigger now in order to better show the minerals and other things inside it.
* Trying to improve damage feedback
  - Screen flashes now on getting damage.
  - All explosions have pushback now.
  - Damage numbers animations are a bit slower too.
* Other changes
  - Hud is always visible now, might add a special key or option somewhere at some point to toggle it again.
  - Added more background songs to the game
  - Terrain explosive cracks deal less damage to ship now.
  - Fixed some weird behaviors with terrain explosive cracks.

0.2.0 - Tech Update - 1st Pass
* Tech is unlocked by finding blueprints in terrain.
  - One idea for the future is to level up by mining 
    to upgrade normal stats and find blueprints for 
    tech in the terrain to install modules or build stuff.
* More tech.
* Some UI Style changes to make more clear with tech is selected.
* Auto select last unlocked tech when tech menu is opened.
* The Artifact needs minerals to charge now to make last part more active.
  - Idea in the future is to have to find parts of the
    artifact instead of building it.
* Changed Asteroid layout to increased exploration space
  - Idea is to take advantage of this in the future, like 
    adding spaceships, supplies, etc. 
* Other changes:
  - Speeded up opening screens.
  - Removed refinery tech for now.
  - Don't show tech level for now since it can't be upgraded.
  - Reduced attraction range to have to go for minerals.

0.1.6
* Game starts in fullscreen now.
* Hud auto opens faster now.
* Added a small enter/leave animations for hud.
* Changed Toggle HUD button in Gamepad to left shoulder.

0.1.5
* Quality of life auto movement when almost mining terrain. 
* Reduced cost of The Artifact.
* Removed game timer for now.
* Hud auto opens after some time now.
* Scout Drone:
    - Starts with ability loaded.
    - Reduced detect minerals cost and cooldown.
    - Changed visuals to make it different from other drone.
* Added feedback form link to main menu. 

0.1.4
* Added the what's new window.
* Bigger Anomaly has bigger range now.
* Music changes to action one when The Artifact is built.
* Fixed restarting level sfx muted.
* Fixed restarting level asteroid size was a small one.
* Fixed Healing Drone destroyed while healing.
* Fixed Anomaly couldn't collect minerals while in big state. 
* Fixed discord invite url.
    
0.1.3
* Artifact is more expensive now (still ~15 mins to complete)
* Ending (after The Artifact) is more intense now.
* Added refinery to convert anomaly cores into minerals.
* Reordered hud layout.
