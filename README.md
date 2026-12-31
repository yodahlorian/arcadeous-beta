# Arcadeous — iPhone beta

**Own an arcade. Play every machine.**

[![This beta](https://img.shields.io/github/downloads/yodahlorian/arcadeous-beta/latest/total?label=this%20beta&color=38c8ff)](../../releases/latest)
[![Earlier betas](https://img.shields.io/badge/dynamic/json?url=https%3A%2F%2Fraw.githubusercontent.com%2Fyodahlorian%2Farcadeous-beta%2Fmain%2Fdownloads.json&query=%24.retired&label=earlier%20betas&color=6a7f99)](downloads.json)

Downloads count AltStore / SideStore installs and direct downloads together.

Run your own arcade: build the floor, buy cabinets, keep them working, empty the coin boxes — and play every machine yourself,
from the fighter dojo to the claw. Beta by **Devious Developments**.

**Play on PC:** [github.com/yodahlorian/arcadeous](https://github.com/yodahlorian/arcadeous/releases/latest)

## Install with AltStore (updates itself)

1. In **AltStore** → **Sources** → **+**, add this source:
   `https://raw.githubusercontent.com/yodahlorian/deviousdevelopments/main/source.json`
2. Open **Devious Developments** → **Arcadeous** → **Free / Get**. New betas show up as updates.

## Or SideStore (refreshes anywhere, no computer after setup)

Add the same source in **[SideStore](https://sidestore.io)** → Sources → +. It works exactly like AltStore.

## Or Sideloadly (Windows / macOS)

1. Install **[Sideloadly](https://sideloadly.io)** on your computer (Windows also needs iTunes from apple.com, not the Microsoft Store).
2. Download the newest `Arcadeous-<version>.ipa` from **[Releases → Latest](../../releases/latest)**.
3. Plug your iPhone in with a cable, unlock it and tap **Trust** if it asks.
4. Open Sideloadly, drag the `.ipa` onto it, enter your Apple ID and press **Start**.
5. On the phone: **Settings → General → VPN & Device Management** → tap your Apple ID → **Trust**.
6. iOS 16 and newer: **Settings → Privacy & Security → Developer Mode** → on (the phone restarts).
7. Open Arcadeous and play in landscape. To update, repeat steps 2–4 with the new `.ipa`.

A free Apple ID signs apps for 7 days; re-sideload to refresh. Each new beta replaces the file (one release, one file).

## Touch controls

Left thumb moves (or steers the joystick in a cabinet), drag on the right to look, tap on the right to use. The on-screen
buttons are the cabinet's own buttons. Menus are plain taps; ✕ BACK is bottom-right.

## Changelog



### 0.12.3.1 — 2026-12-31

**Weather or Not, We're Open**

### New
- **Weather.** Clouds, rain, storms with thunder, and snow in winter. You see it and hear it from inside the shop too.
- **Umbrellas and winter coats.** People dress for the day they're having.
- **You can watch your employees work.** They empty the coin box, fill the change machine, carry deliveries in and unpack them, clean out The Claw and order at the desk. Every job has its own motions and sounds.
- **Repairs go over the bench.** An employee takes the bad part out, carries it to the bench, then brings the good one back and fits it.
- **Machine colours.** Every machine now comes in colours. Pick one as you place it, and it keeps that colour while you play.

### Changed
- Swapping a part takes an employee longer than before, because now they really do it. Somebody new needs about 80 seconds.
- After a game the machine shows its high scores, with your new one blinking.
- People are lit by the room they're standing in.

### Fixed
- **High scores.** Your best score is always on the machine's table now, with the place it really has.
- **Stepping away counts.** Walk off in the middle of a game and the score you had goes on the table.
- **Paid and never played.** Somebody who took too long to reach a machine once could pay for the next few games and walk off without playing them.

### 0.12.2.1 — 2026-12-30

### Fixed
- **Customers falling through the floor.** The first few people through the door each morning could sink into the floor and disappear. They stay on their feet now.

### 0.12.1.1 — 2026-12-30

**Insert Person to Continue**

### New
- **Everybody in town is a real person now.** New faces, hair, clothes and walks, nobody the same twice. They pay, play, throw, roll, dance and drive with their own hands.
- **Zach runs his shop.** He's behind the counter while you're open and at his bench after closing. Some days he visits you instead.
- **Pick who you hire.** Woman or man, then hit Random until you like them. That's who shows up for work.
- **People come out of the shops.** Your customers walk out of the diner, the pizza place, the barber and every other open shop on the block, use the crosswalk, and head back into a shop when they're done.
- **Real lines.** However many people need change, they line up in rows next to the machine and stay out of your doorway. Same thing at the prize counter.
- **Packed means packed.** Your arcade only holds so many people, and every machine you add makes room for more. The end of day receipt tells you how many it was too packed for.
- **Your building starts worn out.** Peeling paint, dirty windows, dead neon. That's what the old owner left you.
- **Repair the storefront.** It's the new last task of the first week, and it opens the Storefront program right then. It isn't a level 5 unlock anymore.

### Changed
- **Closing time.** Everybody walks out at closing, and you can shut the doors once the last one is outside. They hurry home so the street is clear for the next day.
- **Opening time.** The first customers are already on their way when you flip the sign.
- A new game takes in a little less until the front is repaired. After that, more people come in.
- If you finished the first week already, nothing changes for your shop.

### Fixed
- **Chomp Man:** a long stutter can't throw him off the board anymore.
- **Tornado Twist:** customers no longer line up on the wrong side of it.
- **Rescue Grid:** one coin door instead of two.

### 0.11.97.1 — 2026-12-29

### Fixed
- **Training no longer crashes the game.** This hit saves that already had staff before the last update.
- **The work week is saved.** Changes to those employees' days were lost.
- **Your old crew is back at work.** They come back with what they knew, five days a week, and keep any speed you trained since.

### 0.11.95.1 — 2026-12-28

This is a big one: four new ticket machines, a prize counter you run yourself, and a crew you can train.

### New
- **Four new ticket machines.** Dumper Dave's, Record Breaker, Clown Knockdown and Tornado Twist. They open at levels 10 and 11.
- **Run the prize counter.** Guests show you the toy they want. Tap it in its bin and hand it over before they lose patience. All 36 prizes have their own bin.
- **Employees you can train.** Give them a nickname, train them up, pick their five days and tell each one what to do. Miss their pay and they stay home. If you already had staff, check what they cost now.
- **81 storefront designs.** Nearly all of them come in your own colors, with a new marquee part and characters from the games on your floor.
- **The Machines page.** Set the price, the length of a game and the payout. On Clown Knockdown you also set the points and the bonus.
- **New settings and pause menus.** Field of view, brightness, reduced flashing and more.

### Improved
- **At a machine.** The text at the bottom is one small line now, and your tickets sit in the corner instead of over the picture.
- **Your wallet.** Real bills and tickets in place of the odd symbols.

### Fixed
- You can't get stuck in the tutorial by closing up before the change machine is refilled. The sign tells you what's left to do, and a save that was already stuck carries on.
- Hopper doesn't talk about tickets anymore. It's a quarter game: it plays for score and pays nothing.
- Wall decor stays on its wall when you expand the shop.
- The start line on the flat screen cabinets doesn't run into the line above it anymore.

### 0.11.89.1 — 2026-12-28

This one's about the outside of the building.

### New
- **Make the front your own.** Open Storefront on the computer and tap Designs. There are fifteen to start with: signs, awnings, walls, roof lights and things for the pavement, from a movie palace marquee that lists the games on your floor to a red carpet at the door. Buy one once and swap whenever you like. Every design you own brings a few more people in.
- **Wear you can see.** Letters and neon go out one at a time, paint peels, rain streaks the brick, and the windows get dirty. Repairs show up right away, there's a Restore all button, and the bill grows with your shop.
- **A real window display.** Prizes and presents on the sill and stars over them. It doesn't take any floor space.

### Improved
- **High score bonus.** First place on a machine's board pays $10, second $5 and third $2.50, every time. The screen used to promise $50 and pay 50 cents.
- **Levels come from running the arcade.** Playing your own machines doesn't give experience anymore.
- **Cars.** Clear glass from every side, and whitewall tires that don't blink while you look around.
- **The change machine.** The quarters inside sit in a real heap, and the coin bowl has its steel back.

### Fixed
- The big 3D machines only say NEW HIGH SCORE when you've earned it.
- You can walk right up to the far wall of the theater.
- The bins at Pete's and in your back room hold real trash.
- The D in twelve cabinet names doesn't look like an O anymore.

### Fixed on phones
- **The street at night.** The arcade's sign lights up its own wall and pavement now, the way it does on a computer. On a phone the front used to stay dark after sunset.
- **The sky.** It has its colour back by day. It used to be plain white.

### 0.11.88.2 — 2026-12-26

### Fixed on phones
- **Drop-down lists scroll now.** On a phone, a long list ran off the screen and there was no way to reach the rest: patterns, colours, regions, all of them. Every drop-down now opens as a big list you drag with your finger. Tap a row to pick it, tap beside the list to close it.

### 0.11.88.1 — 2026-12-26

This catches the phones up with the big holiday update. The whole tutorial was also tested again by touch, start to finish, and what got in the way is fixed.

### Fixed on phones
- **Hanging decor crashed the game.** Picking a poster, a neon sign or anything else for the walls closed the game on the spot. It's fixed, and you get PLACE and CANCEL buttons while you're holding it.
- **Turning a part on the workbench.** If a new part comes out of the bin the wrong way round, there's a Turn it round button now. Before, a phone had no way to do it.
- **Order forms that fit a thumb.** Zach's BUY boxes and the minus at Pete's have much bigger touch areas.
- **Instructions in phone words.** The bench, Zach's and the decor task say tap, BUILD and PLACE.

### New
- **New art on every cabinet.** New side art, marquees, bezels, control panels and posters. The sit-down tables have a coloured edge that follows their colourway.
- **The big machines, rebuilt.** The Claw, Buzzer Beater, High Rise, Tumbler, Gopher Bash, the Puck Table, Rhythm Pad, High Striker, Drop Zone and the change machine all have new bodies, modelled on the real thing.
- **A new coin pusher.** About 600 thin coins that lean, overlap and hang over the edge, prizes in the pile, and a gold tower that walks to the front and goes over. Your pile is saved, and customers play the same one.
- **Pulling a toy is an event.** The capsule rises, cracks open and falls away, and your toy grows and turns in a light show for its rarity. When ticket machines open there's a short lesson, and your first pull is free.
- **Repairs, taught properly.** The first week walks you through a hand repair: test until you've found every dead piece, buy exactly those at Pete's, fit them, then strip a part for its good pieces. Red circles show the way, and you can keep them on in Settings.
- **Stripping several parts at once.** Free as many parts as you like with the iron, then lift them all out.
- **The prize booth.** It starts empty and has its own spot by the back room. Order prizes in batches of 5, set a ticket price for each kind, and carry the box to the bins.

### Improved
- **Quicker deliveries.** Spare parts take 8 to 15 seconds instead of up to two minutes. A delivery you've paid for is still at the door if you quit before picking it up.
- **Customers behave better.** They walk in before they take a place in line, lines can be longer, they use the change machine properly, and nobody gets stuck on the spot next to it.
- **A clearer end of day.** The report shows bills exchanged as money in, and lists your machines by number of plays.
- **A better street.** New parked cars, a round of fixes in every shop, and real cardboard boxes and wooden crates for your deliveries.
- **A computer tidy-up.** Store Control sets play length, prices, payouts and prizes in one place. The license list sorts by its headings and can hide what you own.
- **Game speed.** There's a new 1.5x between 1x and 2x. Your old save keeps its day length.

### Fixed
- **The workbench softlock.** A part on the workbench could leave you with nothing you could do to it, and the tutorial stopped there. I'm sorry if it cost you a save.
- **Black-light posters** were plain white. They glow again.
- **Ordering prizes** with too little money no longer pops up the same message over and over.
- The carpet no longer repeats in a grid, walls meet when you expand, and Ice Push has retired. If you owned it, you get its full price back.

### 0.11.85.1 — 2026-12-24

### Fixed
- **The free cabinet arrives.** Buying your first cabinet at Zach's puts its crate at your front door straight away. It only showed after a save and reload, which could leave the tutorial stuck.
- **How to order at Zach's.** His order form now says plainly how to tick the boxes.
- **Cabinet colours.** Any cabinet set to a colourway was showing its artwork in the wrong colours. The colour data never made it into the game files; it's in now.
- **Cabinet edging on the right side.** The trim lines that follow the front edge of the side art were landing across the middle of the right-hand side on 64 cabinets. Both sides match now.
- **The empty shop is boarded up properly.** The boards over the unrented arcade cover the front door and the name again.

### 0.11.83.1 — 2026-12-24

### New
- **Every cabinet redesigned.** Each game's cabinet has its own artwork: side art, marquee, bezel and control panel, plus a poster for every game.
- **Pete's Parts.** An electronics parts store on Main Street, beside the cinema. Fill in Pete's order book for components and donor units, carry the box home, and stock your bench bins. His shelves are packed with real parts, and the donor shelf holds game boards, power supplies, coin mechs and picture tubes.
- **Zach's Wholesale.** Used cabinets are now sold in a real shop, on the other side of the cinema. Every day five machines stand on his floor, switched off and sold as seen. Pay to know more: a free look-over gives the condition, a $15 inspection checks each part, and a $35 bench test gives the exact health and finds hidden faults. Buy from his stock list and it is delivered to your door. This replaces the Used Cabinets app on the computer, and your first used cabinet is still free.
- **Hands-on bench repairs.** Four repair games at the workbench: the game board, the picture tube, the power supply and the coin mech. Find the fault with the meter, desolder it, fit the new part, solder it in, and prove it with the power test. A clean repair gives the part a little extra health.
- **The hanging leaderboard.** A four-sided split-flap board hangs from the arcade ceiling. One pair of faces shows MOST 1STS and TOTAL POINTS, and the other pair shows two random games' top 10. They swap every 40 seconds with a full flap wave.
- **World leaderboards on Steam.** Every game has its own leaderboard, plus Total Points, and your new bests go up automatically. Settings > Leaderboards: Global (everyone), Friends (your Steam friends) or Local (this arcade's own records, no Steam needed).
- **Wall decor.** Movie and black-light posters, neon signs (ARCADE, GAMES, TOKENS, OPEN, a shooting star), neon digital clocks in 12-hour and 24-hour time that run on game time, a GAME ROOM mirror, house rules and a price sign. Buy them from the build menu, hang them on any wall, and move or sell them later. Decor lifts your arcade's appeal and your customers' mood.
- **The computer, redesigned.** A period desktop: every app is a proper window with working menus and F1 help, and your task card docks as a window while the computer is open.
- **Bench bays per part type** in the Workshop.
- **New mood icons,** drawn as pixel art, plus a heart for a customer who loved their play.

- **The redemption booth.** A glass prize counter you place yourself from the build menu, free. It is an L of glass showcases full of clear bins of prizes: mini figures, bouncy balls, rings and foam dice, each bin tagged with its ticket price. Stock it from its menu; it arrives empty. When a customer cashes in, you watch their prize lifted out of its bin and handed over the counter, and an empty bin stays empty until you restock. Once you have ticket machines on the floor, the shop needs a booth before it can open. Move it any time from its menu.
- **The prize collection.** Your toy collection now has its own display: walnut display cases hung along the back room wall, one set to a bay, each set on a stepped stand from Common at the front to Legendary at the back. Beside them is an 80s capsule vendor packed with capsules that churn when you are near. Your six favourites are shown in a lit case above the back room door, facing the arcade.
- **A bigger back room.** The back room runs further back, with the parts shelves, the repair bench and the bin along one wall and the computer at the far end. The door to the arcade has moved along a little.
- Name your staff: give each hired worker a nickname in the Staff program. It shows in the staff list and the Day Log, and stays when you change their grade.

### Improved
- The end-of-day report is now a printed till tape: money in and money out, net for the day, cash in hand and what is still in the machines, rent due and whether your cash covers it, the day's customers, games played and best three machines, breakdowns, jams and fixes, then experience and unlocks. Click to print it all at once.
- Your arcade's door, the hanging leaderboard and your shop name on the back wall now line up on the centre of the arcade floor at every size.
- The ceiling is raised to fit the leaderboard, and your shop name on the back wall shows beneath it from the door.
- Money follows your Region everywhere: prices, signs and order books. Signs already on the wall update when you change the region.
- The TOKENS, GRAND OPENING and HIGH SCORES posters by the entrance are gone, so your walls are yours to decorate.
- Expansion on the computer is just Widen and Deepen. The change machine and cabinets are in the build menu.
- Doors and drawers close by themselves once the job is done: emptying the bill mech, refilling the quarter drawer, emptying a cash box, fitting a part and putting on a new ticket roll.
- Every machine part has one name everywhere: Power Supply, CRT, Game Board and Coin Mech. On a machine, the doors are the screen and the coin door.
- The top bar shows the day of the week, so the opening hours by the door make sense.
- The Day Log is a program on the computer. L still opens it anywhere.
- The workbench says plainly when a part is dead and cannot be repaired, and when it is good and needs nothing. It no longer offers to rebuild a healthy part.
- Tutorial hints name the computer program to use, and Zach's and Pete's open their order books at their own tutorial step (you can still walk in and look around).
- Breakdowns scale with the size of your floor: more cabinets, more breakdowns, so a technician on a big arcade has real work every day.

- Wall decor is unlocked as you level up: the house rules and price signs from the start, then posters, neon and clocks over the levels, up to the big ARCADE neon at level 10. Game posters come with their game's license. If you are already past a level, everything up to it is open straight away, and decor already on your walls stays.

- One-page tips teach what the first week does not reach, the first time it happens: a jammed coin mech, a full cash box, a full bill mech, rent you cannot yet cover (rent cannot be paid late), and the end of the first week. Level-ups now say what each new system is and where to find it, and the ticket machines' payout dial is explained when they arrive.

### Fixed
- Bespoke machines (Alley Roller, Buzzer Beater, Coin Pusher, the claw and others) no longer clip into the walls, including ones already placed in your save.
- Customers no longer reach through the claw machine's glass to collect a prize.
- Customers waiting at a claw machine that has been turned no longer stand inside its glass case.
- A machine moved out of a wall on load could land where customers could not reach it. It now goes where they can.
- The right side of the computer's monitor bezel no longer gets cut off on some screen shapes.
- Customers in sunglasses no longer flash their eyes through the lenses when they blink.
- A coin mech jam that locks the machine now really locks it (it used to behave like a free-play jam).
- Control panel score tables print each row's points properly, with no magenta boxes, and never borrow another game's picture.
- On two-player control panels the tips and score tables no longer sit under the button labels, and the 1-PLAYER and 2-PLAYER labels no longer print over each other.

### 0.11.81.1 — 2026-12-20

- **The whole street is rebuilt.** Every shop front and interior is now full 3D: real shopfronts with glass bays and tiled door recesses, a proper sign for each trade, and every shop 5 m deep and fully furnished.
- **Shop by shop.** The movie theater has a marquee with chasing lights, a ticket booth, a full popcorn machine and six original movie posters. The bar has its jukebox, pool table and booths. The diner, laundromat, pizza place, barber, record store, pawn shop and grocery are all fitted out, and wall clocks run on game time.
- **The buildings above the shops.** Real brick in four colours, three window styles (sash, arched and 1930s steel), stone bands, cornices on every roofline, and chimneys, air-conditioning units and water towers on the roofs. The buildings on your side of the street now vary in height.
- **A wider street.** There's a parking lane on each side now, with cars parked along both curbs.
- **Your back room** uses your shop's carpet, walls and ceiling, and its lamp takes your lighting colour.
- **The Origin carpet.** The carpet your shop came with is now a free choice in Decor, always available.
- **Pattern size and rotation.** Two new sliders size and turn the pattern on every patterned surface, the Origin carpet included.
- **A backdrop for your name.** A rounded panel behind your shop's name on the back wall, with its own colours and patterns in Decor.
- **A new tutorial step.** Once patterns unlock, the tutorial shows you how to lay one, and your first pattern is free.
- **Customers play from in front of the machine.** Some customers started a game from their place in the queue, arms stretched out a metre or more to the controls. They now step up to the machine first. (Thanks to the player who sent the screenshot.)
- **The parts bin says "exhausted"** instead of "finished", and the shop readout says "curb appeal".

### 0.11.79.1 — 2026-12-19

- **The free used cabinet arrives.** In the tutorial, taking the free used cabinet gave you its licence but no cabinet. It now arrives in its crate like any other, and if you were stuck on that step, taking it again works.
- **Customers stop reaching across the room.** A customer who wanted another go but had run out of coins walked to the change machine still holding the last game's controls, arms out toward it. They now let go of the game before they walk away.

### 0.11.77.1 — 2026-12-18

- **Music is half as loud.** The music now sits under the effects instead of over them.
- **Cabinet colourways are right.** A colourway now sets the cabinet's main colour, so emerald is green, not brown.
- **Cocktail cabinets stay out of the wall.** They no longer sink into the wall behind them.
- **The sun is in the sky.** You can now see the sun during the day.
- **Coins, not quarters.** Outside the US and Canada the game says coins instead of quarters.
- **Neon changes straight away.** Neon colours you pick on the computer now change the sign at once.
- **No more glare.** Cabinet lights no longer glare on customers' faces.
- **Readable diagnostics.** The parts diagnostics panel widens so every line can be read.
- **Safer binning.** The bin can no longer be reached through the back-room wall, and binning a part that still has life left asks you to hold the click to confirm.
- **Move mode.** Press M, click a cabinet to pick it up, and press Esc to put it back where it was.
- **Customers line up properly.** They step right onto their spot and face the machine before they play, and no longer stand inside each other.
- **A better first repair.** In the tutorial the used cabinet now comes before the repair lesson. The first one is free, and it is a wreck: a dead power supply and every other part nearly worn out. A new step rebuilds a part at the workbench, which stays locked until then. The app is now called Used Cabinets.

### 0.11.76.1 — 2026-12-18

- **Bays for every part.** The bench is rebuilt around the parts you actually repair: docks the power supplies plug into, mats the game boards lie on, clamps for coin mechs, and cradles for picture tubes on two shelves underneath.
- **Upgrades add a bay of every kind.** You start with one bay of each. Each bench upgrade (money, the prize shelf, level 8) now adds one more bay of every kind, up to four of each, instead of a single extra slot.
- **See the work.** A part on the bench sits in its own bay with a lamp beside it: amber while it is being worked on, green when it is ready to collect. A full set of power supply docks no longer stops a board going on its mat.
- **A proper test setup.** A bench meter with red and black test leads lives on the shelf above the mats.
- **Easier to use.** Look at any part of the bench to open its menu.
- **Watch your stock grow.** New racking with four decks per bay, and a sign over every bay that shows what is stocked and how much. Parts fill the bottom deck first, front row first, so you can see a delivery go onto the shelf.
- **Stored the way a real stockroom keeps them.** Picture tubes stand face out on a stepped rack (16 per bay, up from 3), game boards stand in card racks (40, up from 6), and power supplies (104) and coin mechs (48) stand in neat rows.
- **A desk someone works at.** The computer is rebuilt in period detail: a CRT monitor with a rounded bezel and our logo drifting round the screen as a screensaver, a full keyboard, a ball mouse, a desk phone with a coiled cord, a tower with its drives and lights, a desk lamp, and every cable running to the back of the computer. Someone has left their coffee and a few tokens on the desk.
- **Technicians work like technicians.** They check a fault again before fixing it, keep the parts they pull instead of binning them, and never fit a part that is dead.
- **Technicians use the workbench.** They collect finished bench jobs, pull dead parts for a rebuild when you allow it, and swap out and service worn parts below your threshold, but only when you have a healthier spare on the shelf.
- **No more stuck queues.** A job a technician cannot finish is set aside instead of blocking everything behind it, and staff messages go to the day log instead of popping up over your game.
- **Cars.** Five period cars now park on the street: a sedan, a wood-panelled station wagon, a hatchback, a minivan and a pickup, each built from photos of the real thing.
- **Phone booths, hydrants and posters.** Two kinds of phone booth, a classic and a glass one, plus hydrants, and cinema posters either side of the ticket booth.
- **New faces.** 15 new hair styles, baseball caps (some worn backwards), beanies, glasses, sunglasses, headphones, jackets and two-tone outfits, beards, moustaches and goatees, and teenagers in the crowd. The people already in your arcade keep the faces they had.
- **Clothes move with people.** Jackets and trousers now bend with the body when someone leans in to pay or sits down.
- **Keyboard rebinding.** Settings > Keyboard lets you rebind walking, sprint, crouch, use, the play button, rotate, build, the day log and hide HUD. A change swaps the two keys so nothing is ever left unbound, and the on-screen prompts follow your keys.
- **Game speed.** Choose 0.5x, 1x, 2x or 4x in Settings > Game. 2x is the pace the game has always run at; a full day takes 72, 36, 18 or 9 minutes.
- **Your currency.** Pick your region in Settings > Game, or type your own symbol and choose where it sits. Money is written the way your region writes it, and prices are scaled so a game costs what a play cost there. Switching never touches your save.
- **Tidier tabs.** Settings now has five tabs: Sound, Display, Controller, Keyboard and Game.

### 0.11.74.1 — 2026-12-17

- **Hopper always gives you a way across.** Diving turtles were meant to surface again, but some rows of them stayed underwater for good, so a river row could come up with nothing on it to jump to. Turtles now dive and come back up, only half of a turtle row ever goes under at once, they blink before they dive, and logs are spaced so one always reaches you within a few seconds. The attract demo plays properly now too.
- **Claim's demo fences off ground again.** It used to draw one fence, drive into a corner and sit there. It now claims ground the way a player does.
- **Super Claim: the empty shield means something.** When your shield runs out, the hunters now come for you, so waiting on your own ground is no longer free. Each new life starts with a full shield.
- **Chrono Flight and Chrono Flight II keep the pressure on.** Enemy planes you outflew used to fall behind for good, so holding one heading left an empty sky. They now come back around ahead of you.
- **Snake waits for you.** The snake used to set off the moment the coin dropped and could hit the wall before your hand was on the stick. It now holds still for 2 seconds, or until your first turn.
- **Every cabinet checked.** After the Hopper fix I played every screen game in the arcade with an automated test: left alone, mashed with random input, and in its attract demo, looking for losses you cannot avoid, games that never end, things off screen and controls that do nothing. The fixes above are what it found.

### 0.11.72.1 — 2026-12-15

- **Customers play again.** If two of your machines were clipping into each other, customers could gather in corners and groups and stop playing, and a whole day could earn nothing.
- **Machines can no longer clip into each other.** Placement now checks each machine's real shape, so two machines set corner to corner or at different angles can no longer cut into each other. The spot shows red with "it would clip into ...".
- **Your save is repaired.** The first time you load after this update, any machine already clipping into another is moved to a clear spot. Machines that are only close together stay where they are.

### 0.11.70.1 — 2026-12-15

- **Attract screens cycle properly again.** After their first demo, machines got stuck showing the high score board for the rest of the day. They now run through their demos the way an arcade machine should.
- **Stockhands stock deliveries.** A hired stockhand never put delivered parts away. Now they do.
- **Your view sits a little lower,** so the arcade no longer feels like you are looming over it.
- **Cinema posters** now hang either side of the ticket booth.

### 0.11.68.1 — 2026-12-13

- **Customers no longer give up at the change machine.** After a day or two, customers would walk to the change machine, get a red thumbs down and walk out, even with the machine full and working, until you reloaded. Returning customers were carrying a timer over from the day before, so after getting change they could not pick a game. Every new day now starts them fresh.
- **The cash collector works quietly.** Emptying machines no longer pops a message in the middle of the screen every time. The day log now shows one line for the day: how many boxes your collector emptied and how much they collected.
- **The end-of-day screen fits on screen.** On a busy night (rent due, a level up, several unlocks) the summary ran off the bottom. It now scrolls, and the Start the next day button always stays in view.
- **No more flicker at the front door.** The floor laid for the neighbouring shops' window displays ran under your doorway at exactly your floor's height, so the two flashed against each other. The door glass also sat exactly on its frame. Both fixed.

### 0.11.66.1 — 2026-12-12

- **The street no longer flickers.** Turning the camera made the road flash between shades, with dark blocky patches. The ground under the street sat at exactly the same height as the road, so the two fought over every pixel. Now the road always wins.

### 0.11.64.1 — 2026-12-11

- **A day log.** Click the day in the top-left bar (or press L) for a calendar of every day: customers, earnings, what broke, what you repaired, coin jams and the day's events.
- **End of day shows what you earned.** If you emptied the machines before closing, the summary used to say $0. It now shows Daily Earnings, plus what is still left in the machines.
- **Fewer breakdowns and far fewer coin jams.**
- **Coin jams come in two kinds.** Sometimes the coins fall straight through and the game plays for free; sometimes the mech holds the coin and the machine will not start. Either way, clearing it is free.
- **Any colour on every surface.** Carpet, walls, ceiling, tickets and the sign each get a Custom colour pair: one colour for the background and one for the pattern.
- **Neon in any colour.** The OPEN sign and the tubes over the front door each get their own colour picker.
- **Carpet motifs are bigger and spaced out.** They alternate across the floor.
- **There is a moon.** It rises over the street at night.
- **The back room has room to work.** The parts shelves stand further from the computer, and the shelf you are looking at is the one you use, so you no longer have to stand dead in front of the PSU shelf.
- **The change machine line keeps moving.** After a day or two, one customer could hold the counter without using it, and the whole line waited, gave a thumbs down and walked out.
- **Customers walk through each other** instead of jostling and jittering in a crowd.
- **Scrolling a cabinet's colours while placing it** no longer turns it solid white.
- **Event banners wrap and stay up long enough to read.** A celebrity's visit no longer runs off the screen.
- **The Decor page opens much faster.**
- **You start outside the cinema's ticket booth, not inside it.** You can no longer walk through the booth either.
- **No more flicker** on the street signs and the door frame.
- **Frogger:** no more dying for no reason when hopping from log to log.
- **Snake's head stays on its body.** Moving left or down, the head was drawn one square off, on top of its own neck. The same fix puts every mirrored sprite in every game exactly where it belongs.
- **Chomp Man** turns smoothly instead of skipping frames at corners.
- **The parts computer shows prices in dollars.**
- **Closing the game is clean.** The Discord status also reconnects if Discord was not ready when the game started.

### 0.11.62.1 — 2026-12-11

- **Closing the game is clean.** Quitting could end in an error behind the scenes as the game shut down. Nothing was ever lost, and now it closes cleanly.

### 0.11.60.1 — 2026-12-11

- **The repair lesson always has something to repair.** In your first week, the step that sends you to find a broken machine used to show up the night before anything broke. Now a machine breaks the moment the step appears.

### 0.11.59.1 — 2026-12-10

- **Pinball has been removed from the game.** If your arcade had one, it is gone and you get back everything you paid for it (every cabinet and the licence), plus $1,000.
- **Ticket games now arrive together at level 6:** three ticket machines, the redemption booth, the prize wall and restocking for both. Two more ticket machines unlock at each of levels 7, 8 and 9.
- **The prize wall hangs on the back wall by itself** once it unlocks. You no longer buy or place it. If you had already bought one, you get that money back too.
- Machines can no longer be placed in front of the prize wall. A cabinet already standing there is moved to a free spot.

### 0.11.58.1 — 2026-12-08

- Renaming your arcade on the computer no longer snaps back to Arcadeous.
- Decor patterns you have not unlocked are greyed out and cannot be picked.
- You use what you are looking at, not whatever happens to be nearby. A faint + marks the centre of the view.
- Cabinets break down and jam less often, and the breakdown limit now survives saving and loading.
- Customers queue in order, never past the line limit, and the change machine line moves much faster.
- Customers no longer chase the change machine while you carry it.
- Leaving a game is instant, and every customer is still where you left them.
- Games no longer draw over the frame around their screen.
- Store hours sit under the OPEN sign, and your next delivery counts down on screen.
- The tutorial goes in order: a later step waits until the earlier ones are done.
- Customers playing across the room no longer flicker their arms.
- A used cabinet arrives in a crate outside the front door. Click it to place the machine; if it will not fit where you try, it goes back in the crate.
- Machines can no longer be placed in front of the front door.

### 0.11.57.1 — 2026-11-25

- **Same build as the PC and Steam release (0.11.57).** Its change is for PC: a controller can type in every text box through
  an on-screen keyboard. On a phone your own keyboard still opens as before, so nothing changes here.

### 0.11.56.1 — 2026-11-09

- **Placing a machine no longer opens its neighbour's menu (again).** One more way the PLACE tap could also reach a cabinet
  nearby is closed: while you are placing or moving a machine, nothing else on the floor answers.
- **Cloud saves upload when you leave the app.** Switching away or closing the app now really sends your latest save to the
  cloud; before, that upload could fail without a word.
- **Joysticks sit on their washers.** The stick on every joystick cabinet floated a little above its base. Fixed.
- **Better bug reports.** Report a bug now includes a short record of the last session, so a crash can be traced even after
  the app has been reopened. (Thanks to the Android tester who tested build after build this week.)

### 0.11.55.1 — 2026-11-03

- **A machine you moved answers again.** After moving a cabinet, standing in front of it could show the prompt and open the
  menu of a different machine nearby — and the moved one had no menu at all until the app was restarted. Each moved machine
  now answers from its own front. (Thanks to the tester who sent the recording.)

### 0.11.54.1 — 2026-11-03

- **Placing a machine no longer opens its neighbour's menu.** Setting a machine down (or moving one) with PLACE could also
  open the menu of a cabinet standing nearby — the one tap did both. It only places now.
- **Report a bug works on phones.** The report is saved in the app's own storage, and if anything goes wrong the menu says so
  in the middle of the screen instead of a message hidden at the bottom edge. The question to send it sits on screen too.
  (Thanks to the tester who sent both of these with /bug.)

### 0.11.53.1 — 2026-11-03

- **Come and hang out.** The title screen and the pause menu now have a button to join our Discord
  (discord.gg/xftJz6JvGU) — news, betas, and the people who make the game.

### 0.11.52.1 — 2026-11-03

- **The OPEN sign is easy to switch.** Opening or closing the arcade meant lining your view up with the very middle of the
  sign, which was fiddly up close — the prompt now shows whenever you're looking at any part of the sign.
  (Thanks to the tester who sent this with /bug.)

### 0.11.51.1 — 2026-11-02

- **Cocktail tables are back to how they were.** The stools in 0.11.50 went out before they were finished; they'll return
  when they're ready. The memory fix from 0.11.50 stays.

### 0.11.50.1 — 2026-11-02

- **The scrambled-shop glitch, fixed properly this time.** The last fix for the shop turning into static and stretched shapes
  partway through a session made phones hold more graphics memory, not less. The shop now builds with far less at its peak,
  and lets go of the floor's pictures while you're playing a cabinet game instead of carrying them along. (Thanks again to
  the tester who sent the second recording.)
- **Stools at the cocktail tables.** Customers now sit on a stool to play the cocktail-table machines instead of folding
  over the glass. The stool takes up floor space: you can't set another machine down on it, and customers walk around it.

### 0.11.49.1 — 2026-10-31

- **No more scrambled carpet and cabinets.** Partway through a session the carpet could turn to static or flat purple and the
  sides of the cabinets go white. The shop's printed art (carpet, cabinet sides, posters) is now kept as ordinary pictures
  on phones, which hold up for the whole session. (Thanks to the tester who sent this with /bug and a screen recording.)

### 0.11.48.1 — 2026-10-31

- **Smoother frame rate on phones.** On the shop floor the frame rate could keep jumping up and down, dropping as low as
  15 fps. The floor's movement now steps exactly once per frame on a phone, and "no cap" on a phone now means a steady
  60 fps instead of running the screen flat out until the phone heats up and slows down. You can still pick 120 fps in
  Settings › Display & Touch › Frame Rate Cap. (Thanks to the tester who sent this with /bug.)

### 0.11.47.1 — 2026-10-31

- **Your staff stay put while you play.** Playing a game at a cabinet made every member of staff walk out and come back in
  through the front door when you stepped away from it. They now carry on exactly where they were. (Thanks to the tester who
  sent this with /bug.)

### 0.11.46.1 — 2026-10-31

- **No more invisible wall.** Moving a machine could carry the shop's floor with it: the solid part of the floor was set down
  where the machine went, leaving an invisible ledge across the middle of the shop that stopped you (and confused customers and
  the build pad) until you restarted. The floor now stays where it is. (Thanks to the tester who sent this with /bug, and who
  shared their cloud save so we could find it.)

### 0.11.45.1 — 2026-10-31

- **Your shop's name, in any colour.** The computer's Decor app has a new Shop name box: pick any colour you like for the name on
  the wall inside and for the name over the front door, each on its own. It changes the moment you pick; Default puts the
  pink back.
- **Back closes, it doesn't also pause.** Closing a menu, cancelling a move, or tapping the on-screen CANCEL could close the
  thing AND open the pause menu with the same press. One press now does one thing. (Thanks to the tester who sent this with
  /bug.)
- **Staff pay shows dollars and cents.** The console listed a trainee as "450/day"; it now reads "$4.50/day", the same as
  the Hire button. (Thanks to the tester who sent this with /bug.)

### 0.11.44.1 — 2026-10-31

- **One controller press is one press.** Many Bluetooth controllers make Android send its own Back as well as their B (on a
  Nintendo-style pad that is the button marked A), so one press both did its job and paused the game — or left a cabinet.
  The extra Back is now ignored; the button does only what Settings › Controller says. (Thanks to the tester who sent this
  with /bug.)

### 0.11.43.1 — 2026-10-30

- **No more invisible machines on phones.** On some phones a machine could stop being drawn while still standing there — a
  change machine became an invisible wall in the middle of the floor, and a racing cabinet lost its lower half up close.
  Phones now draw every machine in view. (Thanks to the tester who sent this with /bug.)
- **A swipe no longer throws you out of a game.** Mid-round on a phone or a controller, Back (the Android Back swipe, or B)
  now asks first: press it again within two seconds to leave. Before, one Back mid-fight quit the cabinet. (Thanks to the
  tester who sent this with /bug.)

### 0.11.42.1 — 2026-10-30

- **A red pad says why.** Moving or placing a machine on a red pad used to say only "something is in the way", even on
  open floor. It now says the reason: too close to a machine, keep the doorway clear, or customers could not reach a
  machine past it (the aisle in front of a row is where its players stand). (Thanks to the tester who sent this with /bug.)
- **Change machines move again.** The change machine's menu has MOVE THE CHANGE MACHINE, like every cabinet's. Before, the
  one you inherit could only be moved once, and a change machine you bought could never be moved. (Thanks to the tester who
  sent this with /bug.)
- **Android tells the truth about your own music.** The radio told Android players to drop mp3s in an iPhone folder. Android
  has no folder like that yet, so it now says the house stations play; the bug-report button points to /bug in our Discord.
  (Thanks to the tester who sent this with /bug.)

### 0.11.41.3 — 2026-10-30

- **Only Menu pauses.** On the floor, B no longer opens the pause menu — so swapping A with B in Settings › Controller can
  never put Pause on A. The pause menu is on Menu (OPTIONS / + on other pads), which no swap moves. B still cancels moving a
  machine and still closes menus. (Thanks to the tester who sent this with /bug.)
- **Racing cabinets stay solid up close.** Walking up to a cabinet with a steering wheel made its lower half vanish and
  flicker, showing the floor through it. The seat, wheel, pedals and plate now stay drawn at any distance. (Thanks to the
  tester who sent this with /bug.)

### 0.11.40.1 — 2026-10-30

- **Back no longer closes the game on Android.** The system Back swipe or button quit Arcadeous on the spot, mid-shift. It
  now works like the game's own back: it closes the open menu, or pauses on the floor.

### 0.11.39.1 — 2026-10-30

- **Swapping buttons tells you what moved.** Swapping two buttons in Settings › Controller moves BOTH jobs, so swapping A
  with B puts Back (and Pause) on A. The page now says exactly which button does what after a swap; Reset to default puts
  everything back. (Thanks to the tester who sent this with /bug.)
- **A remapped controller names the right buttons.** After you swapped buttons in Settings › Controller, a game's hints
  could still name the old button (and on a Nintendo-style pad, A and B could come out swapped). Every prompt now names the
  button you chose. (Thanks to the tester who sent this with /bug.)
- **Every on-screen button works where it's drawn.** Since full screen, a tap on ☰ (or BUILD, or any on-screen button) on
  a wide phone landed to the left of where you touched, so you had to tap to the right of the icon. Every tap lands
  exactly where you touch now.
- **The opening cards are centred.** The studio logo and the title card sat off to one side on a wide phone or an iPad,
  with the title and its tagline out of line. Both are centred and fill the screen now.
- **Cloud saves show your money right.** The cloud panel showed $72125 where it meant $721.25.

### 0.11.38.1 — 2026-10-30

- **Cloud saves: your arcade on every device.** Main menu › CLOUD SAVES: type your email, then the 6-digit code we send.
  No password, ever. Your saves follow you between PC, iPhone, iPad and Android, and a newer save is never overwritten
  without asking. We never store your email address, and deleting your account is immediate and permanent.
- **Full screen on phones and iPads.** No more black bars: the arcade fills the screen and the menus stay where your thumbs
  can reach them.
- **Cabinet games show the whole screen.** The game was shifted right in the cabinet view and its right edge was cut off
  (scores, the ends of hints). It's centred now.
- **Real racing cabinets.** Pole Run, Chase Car and Coast Run now stand in stand-up racing cabinets, the way their originals
  did: a wheel, a gear stick, pedals on a plate, and nine paint schemes. Customers pay at the coin door, step up and drive,
  both hands on the wheel, shifting now and then.
- **The parts shelf shows what's really on it.** When your technician took a part for a repair, the shelf kept showing it
  until you touched the stock yourself. It updates the moment anyone takes or puts back a part now. (Thanks to the tester who
  sent this with /bug.)

### 0.11.37.1 — 2026-10-30

- **Bluetooth controllers on your phone.** Pick up a pad and every prompt names its buttons instead of the touch controls,
  and the on-screen controls step aside; touch the screen and they come back.
- **Remap your controller.** Settings has a new Controller tab: press Change, then the button you want. The two buttons swap,
  so nothing can ever end up unreachable. Every prompt shows your new layout.

### 0.11.36.1 — 2026-10-29

- **Every game tells you the touch controls.** Some games, Sky Lance among them, still gave PC instructions on the phone ("Press
  SPACE …"). Every game's hints and messages now name the controls in your hand: the on-screen stick and buttons on the phone,
  the buttons on a controller. (Thanks to the tester who sent this with /bug.)
- **Your wall design is on every wall.** Some walls kept the old colour when you picked a new wall design: the street wall, the
  back room's walls, and the strip over its door. And a saved shop came back with the design on none of them until you changed
  it again. Every wall now takes the design, and a loaded shop shows it straight away. (Thanks to the tester who sent this with
  /bug.)

### 0.11.35.1 — 2026-10-29

- **A cabinet stuck in a wall is moved out.** Shops saved before 0.11.34 could still hold a used cabinet set into the back-room
  wall, where nobody could reach it. Load your game and it's moved to the nearest free spot on the floor, ready to use. Nothing
  else moves. (Thanks to the tester who sent this with /bug.)

### 0.11.34.1 — 2026-10-29

- **Used cabinets never land inside a wall.** Once the walls filled up, a used cabinet could be set down in the corner by the
  back room, half inside the wall, where nobody could reach it. Every used cabinet now goes to a spot with room for it and room
  to stand at it. If there's no such spot left, the ArcadeList won't sell it, and nothing is charged. (Thanks to the tester who
  sent this with /bug.)

### 0.11.33.1 — 2026-10-29

- **Your technician gets in through the front door.** Before you open for the day, the doors only swung for you, so a hired
  technician walked into a shut door, and if you came up behind them it swung into them. The doors now open for anyone
  walking through and stay open until they are clear. (Thanks to the tester who sent this with /bug.)

### 0.11.32.1 — 2026-10-29

- **The ticket machines are really here now.** 0.11.29 to 0.11.31 opened the redemption booth at level 10 but left every
  ticket machine saying "COMING SOON!" on the licence page. They now unlock from level 10 (Drop Zone) to 18 (Coin Pusher), at
  the new lower prices. (Thanks to the tester who sent this with /bug.)

### 0.11.31.1 — 2026-10-29

- **Ticket machines are priced to earn their keep.** They used to cost nearly three times a video cabinet and earn about the
  same, so one took about 55 days to pay for itself. Every ticket machine and The Claw now costs about half, and pays back in
  about a month. At default prices and payout a ticket machine earns what a video cabinet does.
- **A toy at the booth costs 150 tickets** (was 130), so the prizes your customers take home stay a fair share of what they spent.

### 0.11.30.1 — 2026-10-29

- **The redemption booth opens with the ticket machines, at level 10.** It used to open a level later, so the first tickets your
  customers won had nowhere to go.

### 0.11.29.1 — 2026-10-29

**The ticket tier opens.** From level 10 your arcade gets ticket machines, a redemption booth and the prize shelf.

- **Ticket machines, one a level from 10 to 18.** Drop Zone comes first at level 10, then Tumbler, High Rise, High Striker and
  The Claw, Gopher Bash, Buzzer Beater, Alley Roller and Coin Pusher. They're on the licence page now.
- **Tickets come off a roll.** Every ticket a customer wins is torn off that machine's roll. When the lamp on the ticket door
  turns amber, open the ticket door from the machine's menu and click to put a new roll on. An empty roll pays nobody, and
  customers notice.
- **Set each ticket machine's payout** from its menu. A stingy machine earns the same and puts people off.
- **The redemption booth (level 10, with the first ticket machine).** Customers who leave happy trade their tickets at the counter for a toy. Keep its
  shelves stocked from the counter's menu: an empty booth sends people home disappointed.
- **The prize shelf (level 15).** Pull a guaranteed new piece for your collection with tickets or cash, choose six for the
  display case, and see what your toys are doing for the shop. Every piece you own gives a bonus: cheaper rent and power,
  cheaper licences, more customers, fuller wallets, happier crowds, more celebrity visits and more used cabinets for sale.
- **The Claw is stocked with the collection's toys.** When you win one yourself, it joins your collection.
- **Your stockhand** now changes ticket rolls and restocks the booth and the claw.
- **Pinball, the puck table, the rhythm pad and every ticket machine can be repaired by hand.** Their board is behind the
  service panel, which now opens from the machine's menu. They no longer carry a picture tube they don't have.

### 0.11.28.6 — 2026-10-27

- **Your own music on the radio, on the phone.** The radio said to drop songs into an "Arcadeous" folder that an iPhone doesn't
  have. Put them in the Files app under On My iPhone › Arcadeous › music, and the radio says so. (Thanks to the tester who sent
  this with /bug.)

### 0.11.28.5 — 2026-10-27

- **Cabinets keep their art.** After you left a game or bought from the ArcadeList, every machine on the floor turned white:
  the shop rebuilt itself, and the new cabinets were copied from ones whose artwork had just been thrown away. Each rebuild now
  paints its own. (Thanks to the tester who sent this with /bug.)
- **Typing never hides behind the keyboard.** Some text boxes didn't move up when the phone's keyboard opened, so you typed
  into a box you couldn't see. Every one lifts above it now.

### 0.11.28.4 — 2026-10-27

- **The ArcadeList says when a licence is included.** A used cabinet for a game you haven't licensed yet costs the cabinet plus
  that game's licence, and the button showed that total with no word about the licence, so it looked like the wrong price.
  Each row now reads "+ $180.00 licence" and the button "buy + licence — $293.26". (Thanks to the tester who sent this with /bug.)

### 0.11.28.3 — 2026-10-27

- **A cabinet's cash box counts quarters.** Standing at a machine showed its takings in cents ("100 coins" for $1.00). It now
  reads "4 quarters ($1.00)", which is what you get when you empty it. (Thanks to the tester who sent this with /bug.)
- **▶ starts every game.** On the 3D machines (the ones with rounds) the ▶ button in the corner did nothing — only their main
  button started a round. It starts all of them now.
- **✕ BACK in the shop console goes back a page.** It used to throw you out of the console altogether.

### 0.11.28.2 — 2026-10-27

- **The whole shop speaks phone, not just the games.** Your task card, the out-of-quarters lesson, the pop-up notices and the
  celebration screen still said "click" and "Esc". They now say tap, USE, BACK and the other words on your buttons.
- **Swiping long menus works in a busy arcade.** With a full floor the game can slow down, and a quick swipe on a long list
  (like the build menu) was read as too slow, so the page didn't turn. A quick swipe turns the page however busy it gets.

### 0.11.28.1 — 2026-10-26

- **Every game speaks phone.** The cabinets' button legend, "PRESS ENTER TO PLAY" and How to Play named keyboard keys
  (SPACE, ENTER, arrows, the mouse). They now name the buttons on your screen — STICK, GO, DROP, ✕ and the rest — the same
  words the buttons wear. (Thanks to the tester who sent this with /bug.)

### 0.11.27.2 — 2026-10-26

- **CANCEL cancels.** Moving a cabinet and tapping CANCEL opened the pause menu and left the cabinet in your hands. Now it puts
  the cabinet back where it was and the game carries on. (Thanks to the tester who sent this with /bug.)

### 0.11.27.1 — 2026-10-26

- **Used cabinets get their own spot.** Every used machine was set down on the same spot, so a second one landed on top of
  the first and looked like it had replaced it. Each one now goes to the next free space on your floor, like a new machine.
  If there is no free space, the sale doesn't go through and nothing is charged.
- **Used cabinets can be moved.** MOVE THIS CABINET was greyed out on them ("part of the fittings"). It works now, including on
  one you already bought — so two that ended up on one spot can be pulled apart.
- The PC and iPhone builds share one version again: this is the game at 0.11.27.

### 0.11.26.13 — 2026-10-26

- **A change machine in a corner works again.** You could only use it from its side, so tucked into a corner with that side
  against a wall it couldn't be reached at all. Now you stand at its front, like every other machine.
- **The price list shows the new price straight away.** After you picked a price, the list still marked the old one as current.

### 0.11.26.12 — 2026-10-26

- **You can charge a real price for a game.** The price list stopped at 5 cents. It now runs from FREE up to $2.50 in
  quarters, and every machine's normal price is on it. A game you set to a few cents in an older build is moved up to the
  matching quarter price when you load.
- **Swiping a menu no longer picks the row under your finger.** A row is chosen when you tap it and let go. A swipe turns the
  page, one page per swipe, on long lists like the build menu.

### 0.11.26.11 — 2026-10-25

- **Quarters no longer run out.** Customers used to change their whole wallet into quarters at the door and walk out with whatever
  they didn't spend — about a third of your change machine's float, every day, until it ran dry by day four. Now they only take
  the quarters they actually play, so the store's quarters stay in the store.
- **Some customers bring their own quarters** and spend those first, so your float slowly grows instead of shrinking.

### 0.11.26.10 — 2026-10-25

- **The pause menu stays open.** Tapping ☰ opened it and closed it again straight away — the menu read your finger, still
  on the button, as a second press. A button you are holding when the screen changes now counts only once you let go.

### 0.11.26.9 — 2026-10-24

- **Delivery boxes pick up in one click.** One tap used to pick the box up and put it straight back down, so it crept a little each time.

### 0.11.26.8 — 2026-10-24

- **When the change machine runs dry, the day pauses for a lesson:** customers and the clock stop, you empty a coin box and refill
  the changer (open → click → shut, both), and the day carries on — with a card on how the coin loop works. Once, the first time.
- **Change machines from day one:** the licence is included — it is first in the build menu before you own any game, and the
  licences page shows it. $250 each, charged when you place it (it was charging $2.50), refunded if you cancel.
- **The prize shelf is unreleased again:** it is no longer sold (new or used), and as furniture it has no parts that can break.
- **The bill stacker fills up:** it holds 150% of a full hopper's value ($750). A full stacker takes no more notes — empty the
  bill mech to bank them.

### 0.11.26.7 — 2026-10-24

- **Every door works the same way: open it → click to do the job → click to shut it.** Cabinet coin doors, monitors and the
  change machine. The menu only opens the door; emptying the coins, pulling a dead part and fitting a new one are clicks on
  the open machine, one job per click. The tutorial cards say it the same way.
- **Cash boxes hold $625** — more than a full change machine can hand out, so the changer runs dry (and is refilled from the boxes) before a box can fill and stop its machine. A busy first day no longer stops the whole floor.
- **A cash box pays out the right number of quarters** — $1.00 in the box is 4 quarters in your pocket (it was paying 100).
- "Diagnose a fault" no longer claims a machine is dead before one is: it tells you to open for the day and find it.

### 0.11.26.6 — 2026-10-24

- **New icon:** a neon quarter with the Arcadeous A stamped in it.
- **The pause menu pauses the game**, says PAUSED, and sits centred under it; ✕ BACK closes it.
- **Report a bug** no longer pushes the menu off the bottom of the screen — its message shows below the menu.
- The build menu can no longer be shut by a stray back press while it is still opening.
- **Settings → Display & Touch scrolls** — every setting can be reached.
- The money / day / time bar is centred on its text, and it no longer follows you back to the main menu.
- No Quit button on the phone's main menu (iOS apps leave with the home gesture — the button did nothing).

### 0.11.26.5 — 2026-10-23

- **Coin collection works on the phone.** A quick tap on the right is USE even when the frame rate dips in a full arcade — it
  used to read as a look, so the coin door never opened.
- **Menus:** the tap after a menu pick is no longer swallowed (it was eating the coin door and the change drawer on every second visit).
- **Back room rearranged:** the four supply shelves, then the workbench, in one line on the side wall; the bin across the aisle;
  the ordering computer on the back wall. Every shelf can be reached now.
- **Whatever you stand nearest is what a tap uses** — computer, bench, bin or shelf. No more pinpointing.

### 0.11.26.4 — 2026-10-23

- SideStore now sees every phone build as an update (the version carries the build number).

### 0.11.26.3 — 2026-10-23

- **The Claw and the Coin Pusher:** an on-screen stick and a DROP button; their prompts speak touch ("tap DROP").
- **Money shows once**, in the top bar — a faint second copy behind it is gone (on PC too). Ticket and prize counts sit under the bar.
- Every bespoke machine has touch labels (stick, d-pad, its own button words); the prize shelf has PULL and BENCH SLOT.
- Placing a machine: PLACE · TURN · ◀ ▶ colour · ✕, with icons; no colour change while moving one.
- Settings → **Display & Touch:** button size, transparency, left-handed layout, look sensitivity.
- HUD centred on the phone; ✕ BACK on every menu, bottom-right; the build menu no longer flashes shut.
- "BUILDING YOUR ARCADE…" while the world loads; the pause menu shows money properly; bug reports save to the Files app.

### 0.11.26.1 – 0.11.26.2 — 2026-10-23

- **First iPhone builds.** An on-screen controller: left thumb moves (rim = sprint), drag right to look, tap right to use,
  BUILD, DUCK, ☰. Cabinets get their own buttons; menus are plain taps, swipe to scroll.
- Text fields lift above the keyboard; the arcade letter grid types on a tap.
