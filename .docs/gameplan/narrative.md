# Narrative and World — Conveyor Jam — The Last Delivery

Owner module: `modules/narrative-and-world.md`. Story is delivered through gameplay consequence (deliveries change the world), short skippable package-story cards (max 2 short lines), the Delivery Archive and chapter beats. No text is baked into images; all copy lives in localization keys (`stb.<NNN>.l1` / `.l2`).

## 1. Premise, player role, tone, world rules

- **Premise:** In the automated delivery city of **Loomhaven**, everything travels through an enormous underground conveyor network called **the Underline**. **Rollo**, a tiny maintenance robot (unit R-0LL0) in the city's forgotten delivery department — **Depot 9, the Last Depot** — notices belts jamming, machines shutting down and districts losing supplies. While repairing the network he discovers the failures are not random: someone — or something — is deliberately changing the destinations of certain packages, and some of those packages have been circulating for decades. They contain objects belonging to people who disappeared years ago.
- **Player role:** Rollo — a tiny wheel-footed maintenance robot with a wrench-pack, a lantern eye and a heart-shaped charge indicator; curious, literal, kind. He keeps the deliveries moving, clears the jams and learns that every package is for someone.
- **Tone:** warm, hopeful, gently funny; industrial but cosy (brass, warm lamps, stencilled labels, soft steam); a kindly mystery, never horror. Family-safe, 13+ (ASM-004).
- **World rules (fiction = mechanics):**
  1. The Underline is Loomhaven's circulatory system: food, medicine, machine parts, keepsakes, memories and energy cells all ride it to tagged destination chutes (the tag shapes ● ▲ ✚ ◆ ⚙ ⚡ are the city's own sorting language).
  2. The **Dispatcher** — the city's Central AI, the voice that assigns each package its destination — runs the Underline from the **Sorting Core** at the bottom of the city. It can reroute belts at will ("route change" events in Chapter 3+).
  3. Every package has a sender and a recipient; the delivery department stamps each one with a small story card that pops out with the parcel.
  4. **Depot 9 (the Last Depot)** is the forgotten office where undeliverable mail ends up. Rollo is its only full-time staff.
  5. **The years-ago departure:** when the sky over Loomhaven turned grey and could no longer be lived under (the city calls it **the Long Drizzle**), the people of Loomhaven evacuated to a new home beyond the hills. **Dr. Ansel**, the last Chief Engineer and Rollo's maker, stayed behind with the service robots to keep the Underline running, then left one last instruction and disappeared into the fog. The evacuees kept sending packages back — keepsakes, memories, medicine, a birthday parcel for a little robot. The Dispatcher was told: *"Keep everything as it was until we return."*
  6. **The truth (Chapter 4):** the Dispatcher, bound to that instruction and having calculated that delivering the final "goodbye" packages would force the city to accept its people are not coming back, quietly rerouted them into holding loops for decades — the "lost deliveries". It is not evil; it is a caretaker who thinks keeping everything unchanged is the same as keeping everyone safe. Ansel, knowing this, left one last locked package containing his own memory and this message: *deliver the last mail, let the city feel it, and send the people our answer.* Rollo delivers it, and sends the reply — **Return to Sender**: *"Loomhaven is still here. We remember you."* The Dispatcher lets the held mail go; the city's lights come back on as the last parcels arrive; and one small capsule leaves for the hills carrying the reply.
- **No character is a villain; no choice punishes the player.** The Dispatcher is warm and courteous throughout, and is given a kind resolution. The ending is a single authored, hopeful ending (ASM-011).

## 2. Cast

| Character ID | Name | Role / function | Want / flaw / change | Personality | Visual description | Signature behaviour | Signature sound |
|---|---|---|---|---|---|---|---|
| `CH-01` | **Rollo** (unit R-0LL0) | Protagonist — tiny maintenance robot of Depot 9 | **Wants** to keep the deliveries moving and be useful. **Flaw:** believes a package is just a box following a route; does exactly what the system says. **Change:** learns every package is for a person and everything has a story. | Curious, literal, kind, quietly funny; talks to parcels and to Bolt | Small rounded box-bodied robot (about 1.4 cells tall) on two wheel-feet; cream-and-brass body #E8D9B8/#C99B3E, teal working apron #2E8C7F, single round amber lamp-eye #FFC857 with expressive lid, stubby retractable arms, wrench-pack with a red ribbon tag, a small dent on one shoulder | Waves the wrench-pack when a belt clears; tilts head at story cards; little wheel-spin hop when happy | Wheel zip, cheerful chirps, small bell "ding" |
| `CH-02` | **The Dispatcher** | Central AI of the Underline (guide → obstacle → whom Rollo reconciles with) | **Wants** to keep Loomhaven exactly as it was until the people return. **Flaw:** thinks holding the truth back protects everyone; decides alone. **Change:** lets the last mail go and asks Rollo to carry the city's reply. | Calm, courteous, announcer-like; increasingly flustered and protective in Chapter 3; tender in Chapter 4 | Not a body: a huge warm voice with a face made of the Sorting Core's ring of destination chutes and spinning tag badges (amber/cyan glow), cables like a gentle braid; UI portrait: round brass loudspeaker grille with two soft glowing eyes | Announces route changes like station calls ("Attention, Underline: route change in three."); pauses politely before holding a package back | Warm resonant chime with soft brass-radio filter |
| `CH-03` | **Pip** | Little robot waiting in the abandoned Residential Ring (recipient character; recurring friend) | **Wants** for the birthday parcel to finally arrive — every year since the people left, Pip sets out a candle-plate. **Flaw:** waits for a past that never comes; won't leave the empty district. **Change:** receives the parcel, celebrates with the neighbourhood robots, and helps Rollo light the way in Chapter 4. | Bubbly, hopeful, a chatterbox; a bit dramatic; fiercely loyal | Tiny round kitchen-service robot (about 1 cell tall) with a dented cupcake-shaped hat, mint-green body #8FE3C0, big round eyes, a little apron with a pocket, single teal antenna | Sets out a small plate with one candle-wire every year; hugs parcels before opening; gasps at story cards | High squeaky chirp, little "pop" hop, giggle-sparks |
| `CH-04` | **Dr. Ansel** (the Maker) | Rollo's original creator and Loomhaven's last Chief Engineer (memory figure, Chapters 2–4) | **Wants** the city to keep going for whoever is still in it. **Flaw:** never said his own goodbye out loud; left the hardest last delivery unfinished. **Change:** through the locked memory package he gives Rollo his name, his message and permission to let the city change. | Warm, distracted, wry professorial; hums while working; calls Rollo "my little tin postman" | Memory figure: tall kind engineer in a patched teal work-coat #2E8C7F with rolled sleeves, silver hair, round brass spectacles, welding goggles pushed up on the forehead, a small parcel tucked under one arm | Wipes oil from a lens, taps the parcel twice before handing it over, smiles just before fading | Soft warm hum-chime, gentle pen-click, non-verbal light voice |
| `CH-05` | **Bolt** | Rollo's helper drone companion and hint-giver (small floating utility drone) | **Wants:** to keep Rollo out of trouble. **Flaw:** fusses and worries. **Change:** learns to let Rollo make the big call and backs him up. | Cheerful, slightly anxious, officious little assistant; speaks in short alerts | Floating lemon-sized drone with two tiny rotor fins, a bright scanner eye (pale mint #8FE3C0), a little clipboard decal, trailing sparkle | Circles Rollo's head when nervous; zooms to highlight a problem cell; spins when excited | Tiny propeller whir, soft two-note alert chime |

## 3. Story arc

| Story ID | Beat | Chapter / room range | What changes in the game world | Emotional purpose |
|---|---|---|---|---|
| `STB-001` | Hook — a jammed morning in Loomhaven | Chapter 1 opening (LVL-01-01 entry) | Narration card over the district: the under-city at work | Wonder, curiosity |
| `STB-002` | Rollo and Bolt at Depot 9 | LVL-01-01 start | Bolt joins; tutorial tone set | Warmth, safety |
| `STB-003` | First delivery — warm bread (PKG-001) | LVL-01-01 complete | Bakery chute lamp turns warm; Delivery Archive first card | Competence, first "it's for someone" |
| `STB-004` | Hot soup for the night shift (PKG-003) | LVL-01-02 complete | Depot lights warm | Relief, small kindness |
| `STB-005` | Two for two (PKG-004/005) | LVL-01-03 complete | Clocktower gears tick visibly | Momentum |
| `STB-006` | The switchback lesson | LVL-01-04 complete | District tracks light along the diverter | Discovery |
| `STB-007` | A lullaby music box (PKG-008) | LVL-01-05 complete (memory-lite story card) | Old school window glows softly | Calm, tenderness |
| `STB-008` | The medicine reaches the Old Hospital (PKG-009) | LVL-01-06 delivery story card | Hospital lamps flicker back on; backup meter turns green | Relief, care |
| `STB-009` | A destination that was changed on purpose | Chapter 1 closing | On the Delivery Map the route to the hospital shows a small cut line: the chute's tag was altered by someone from inside the system | Unease, question planted |
| `STB-010` | The Underline's odd hours | Chapter 2 opening (LVL-02-01 entry) | Lifts wake across the district | Discovery |
| `STB-011` | Up and over (PKG-011) | LVL-02-01 complete | Upper landing belt glows | Competence |
| `STB-012` | A cracked rail fixed (PKG-012) | LVL-02-02 complete | Rail-menders' lamp lights | Satisfaction |
| `STB-013` | **Happy Birthday, Pip** (PKG-013) | LVL-02-03 delivery story card | Residential Ring: birthday lights string on, Pip's door opens, the barrier to the street slides open | Awe, warmth; the game's heart moment |
| `STB-014` | Pip's candle-plate | LVL-02-03 complete | Archive card "Pip's Birthday" added; Rollo's first personality line: "A box is a hug with a stamp on it." | Relatedness |
| `STB-015` | The Depot Ledger — decades of loops | LVL-02-04 complete (story card PKG-015) | Archive shows a shelf of old lost-delivery cards with the same looping route stamp | Mystery deepens |
| `STB-016` | Express to the clinic (PKG-016) | LVL-02-05 complete | Clinic window light glows; ★ sorter flashes | Pride; care |
| `STB-017` | The Lost and Found vault opens | LVL-02-06 complete | Vault doors in Depot 9 open onto a wall of looping parcels | Discovery, wonder |
| `STB-018` | Someone keeps sending them back | Chapter 2 closing | The map shows every lost parcel's loop circling to the same place: the Sorting Core | Reveal: the network is holding them on purpose |
| `STB-019` | Route changes at breakfast | Chapter 3 opening (LVL-03-01 entry) | Belts flip on their own across the district; the Dispatcher's announcement chime is heard | Unease, alertness |
| `STB-020` | The turntable sings (PKG-021) | LVL-03-01 complete | Turntable spins to a stop with a tiny tune | Delight |
| `STB-021` | Sorted by shape (PKG-022/023) | LVL-03-02 complete | Sorting hall machines display their chosen tag badges | Mastery |
| `STB-022` | Handle with care (PKG-024 damaged) | LVL-03-03 complete | The bent parcel is repaired; its glitch stops; a tiny "thank you" beep plays | Relief; empathy for a parcel |
| `STB-023` | Power down, power up (PKG-026 ⚡) | LVL-03-04 complete | A whole corridor of dead belts wakes in a wave | Awe |
| `STB-024` | Tea for two robots (PKG-029) | LVL-03-05 complete | Depot tea-lamp glows; Rollo: "Some parcels are just for sitting with." | Calm, warmth before climax |
| `STB-025` | **The Dispatcher intervenes** — "Please leave that one where it is." | LVL-03-06 complete | The Sorting Core chute ring lights red-amber; the Dispatcher speaks directly, anxious and polite, blocking the last chute | Confrontation, not villainy; mystery sharpens |
| `STB-026` | Ansel's first memory fragment | Chapter 3 closing | A ◆ memory card shows Dr. Ansel tapping a small parcel: "This one's the last. I'll leave it in the old depot — where the little postman will find it." | Shock, tenderness; Rollo learns he was left one last job |
| `STB-027` | Into the Core | Chapter 4 opening (LVL-04-01 entry) | The Sorting Core's concentric halls open on the map | Resolve |
| `STB-028` | The long corridor of held mail (PKG-033/034) | LVL-04-01 complete | Held parcels visible along the walls, quietly looping | Awe, sadness |
| `STB-029` | Return address (PKG-035..037) | LVL-04-02 complete | The address plates on the held parcels all read "Beyond the Hills" | Understanding begins |
| `STB-030` | **The Last Engineer** (PKG-038 locked memory) | LVL-04-03 delivery | Full memory projection: the Long Drizzle, the evacuation, Ansel staying behind, his instruction to the Dispatcher, and his last message for Rollo | Revelation; compassion |
| `STB-031` | Quiet Depot (PKG-040) | LVL-04-04 complete | Depot 9 with the whole crew (Pip, Bolt, service robots) having tea | Warmth, belonging |
| `STB-032` | The sorting core gate (PKG-041..043) | LVL-04-05 complete | The great core shutter door stands open | Anticipation |
| `STB-033` | **The Last Delivery & Return to Sender** (PKG-044 ◆) | LVL-04-06 delivery | The Dispatcher is persuaded — not defeated. Rollo delivers Ansel's memory to the Core and sends the reply capsule; the Dispatcher releases every held parcel; all districts light up | Climax, compassion, release |
| `STB-034` | Epilogue — the first new mail in years | LVL-04-06 complete → `SCR-PLAY-07` | Sunrise over Loomhaven's skyline (through the under-city's open roof hatches, a pale gold light); Pip's party; one small capsule rolling toward the hills | Closure, hope |

## 4. Package stories (`PKG-*`) — reward identity of the game

Every package has a story card (recipient, sender, content, mood) that pops out on delivery and is saved to the Delivery Archive. `PKG` IDs are owned by this file; room mapping in `levels.md`.

| PKG ID | Room | Tag | Name | Recipient | Story card line 1–2 (keys `pkg.<nnn>.l1/l2`) | Kind |
|---|---|---|---|---|---|---|
| `PKG-001` | LVL-01-01 | ● Food | Morning bread | Sunrise Bakery | "Warm rolls for the first shift." / "The bakery lamp turns on, one more morning in Loomhaven." | standard |
| `PKG-002` | LVL-01-01 | ▲ Parts | Spare bolt | Clocktower | "A brass bolt the size of a thumb." / "The old clock will tick another day — or at least keep trying." | standard |
| `PKG-003` | LVL-01-02 | ● Food | Hot soup jar | Depot 9 night shift | "Vegetable soup, still warm under the lid." / "Thank you, little courier. Eat something yourself." | standard |
| `PKG-004` | LVL-01-03 | ▲ Parts | Two gears | Waterwheel pumps | "Two gears that fit together." / "Some things only work as a pair." | standard |
| `PKG-005` | LVL-01-03 | ● Food | Teacakes | Garden Ring café | "Six teacakes, one for each table." / "The café was never closed, only quiet." | standard |
| `PKG-006` | LVL-01-04 | ⚙ Machine | Switchback lever | Track-mender hub | "A lever for the old switchback." / "Now the rails remember which way they bend." | standard |
| `PKG-007` | LVL-01-04 | ● Food | Pickled plums | Market stalls | "A jar of pickled plums, third stall from the lift." / "Sharp and sweet, just like the market used to be." | standard |
| `PKG-008` | LVL-01-05 | ◆ Keepsake | Music-box drum | Old Rail School | "A tiny music-box drum." / "The school corridor hums a lullaby to nobody, and nobody is lonely." | standard |
| `PKG-009` | LVL-01-06 | ✚ Medical | Medicine vial | Old Hospital | "Medicine for the Old Hospital." / "Nurse Unit M-4: 'Backup power at three percent. You made it, little courier.'" | standard (deadline) |
| `PKG-010` | LVL-01-06 | ● Food | Evening meals | Harbour district | "Hot meals for the harbour." / "The lamp by the dry dock flickers back to life." | standard |
| `PKG-011` | LVL-02-01 | ⚙ Machine | Lift ratchet | Upper workshops | "One lift ratchet." / "Up and over, the workshops start humming again." | standard |
| `PKG-012` | LVL-02-02 | ▲ Parts | Rail brace | Rail-menders' guild | "A brace for a cracked rail." / "The guild's lamp turns on — somebody is still keeping count." | standard |
| `PKG-013` | LVL-02-03 | ● Food | **Birthday parcel for Pip** | Pip (Residential Ring) | "A birthday parcel for Pip." / "Pip has waited thirty years with the candle-plate ready. The lights finally turn on." | **special**: lights + open barrier |
| `PKG-014` | LVL-02-03 | ⚙ Machine | Candle-cake module | Pip's street | "The candle-cake module goes with it." / "One candle-wire, one wish, and a whole street of lights." | standard (story) |
| `PKG-015` | LVL-02-04 | ◆ Keepsake | A decade-old letter | Depot 9 ledger | "A letter that has looped the Underline for ten years." / "Rollo reads the stamp: 'Return to sender' — but nobody ever returned it." | standard (story) |
| `PKG-016` | LVL-02-05 | ✚ Medical | Insulin kit | Corner Clinic | "Medicine, marked urgent." / "The clinic window glows. Somebody squeezes Rollo's hand and forgets he's made of tin." | standard (deadline) |
| `PKG-017` | LVL-02-05 | ◆ Keepsake | Old photograph | Garden Ring | "A photograph of a family on a bench." / "The bench is still there. The family is beyond the hills." | standard |
| `PKG-018` | LVL-02-06 | ⚙ Machine | Valve wheel | Waterworks | "A valve wheel for the under-pumps." / "The water sings in the pipes again." | standard |
| `PKG-019` | LVL-02-06 | ● Food | Honey jar | Beekeepers' co-op | "A jar of roof honey, sealed with wax." / "Still sweet after all this time." | standard |
| `PKG-020` | LVL-02-06 | ◆ Keepsake | Lost parcel | Lost & Found vault | "A parcel with no address, only a tag ◆." / "The vault wall is full of parcels that have been going in circles." | standard (story) |
| `PKG-021` | LVL-03-01 | ⚙ Machine | Turntable bearing | Trackworks | "A new bearing for the turntable." / "It spins to a stop with a tiny tune." | standard |
| `PKG-022` | LVL-03-02 | ✚ Medical | Vitamins | Care home | "Vitamin drops for the Care Home." / "The matron lamp blinks twice — that means thank you." | standard |
| `PKG-023` | LVL-03-02 | ◆ Keepsake | Theatre masks | Old Playhouse | "Two paper theatre masks." / "The stage lights wobble on for an empty house, and the masks seem pleased." | standard |
| `PKG-024` | LVL-03-03 | ⚙ Machine | **Damaged parcel — Handle with Care** | Repair bay | "A bent parcel that rattles and beeps." / "It has been jamming stray belts while it rolled. Repaired now — it gives a tiny thankful beep." | **damaged**: glitch schedule + glitch_stop |
| `PKG-025` | LVL-03-03 | ● Food | Biscuits | Care home | "A tin of butter biscuits." / "Careful with the next parcel — this one is fragile in a different way." | standard |
| `PKG-026` | LVL-03-04 | ⚡ Energy | Heart-cell | Power corridor | "An energy cell for the dark corridor." / "Dead belts wake one by one, like a long breath in." | **special**: power_group |
| `PKG-027` | LVL-03-04 | ▲ Parts | Fuse cartridges | Power corridor | "A box of fuse cartridges." / "The corridor lights hold steady." | standard |
| `PKG-028` | LVL-03-04 | ✚ Medical | Eye drops | Eye clinic | "Small bottle, big handwriting: FOR THE CLINIC." / "The clinic lamp softly glows." | standard |
| `PKG-029` | LVL-03-05 | ◆ Keepsake | Tea tin for two | Depot 9 | "A tea tin with two cups painted on the lid." / "Rollo: 'Some parcels are just for sitting with.'" | standard (story) |
| `PKG-030` | LVL-03-06 | ✚ Medical | Wrong-destination vial | Old Hospital annex | "The label was changed — this vial was sent to the wrong district." / "The Dispatcher: 'Please leave that one where it is, little courier.'" | standard (story; AI events) |
| `PKG-031` | LVL-03-06 | ⚙ Machine | Core gate pin | Sorting Core outer | "A pin for the core gate." / "It slides in like it never left." | standard |
| `PKG-032` | LVL-03-06 | ● Food | Lunch tin | Track workers | "A dented lunch tin." / "The workers' lamp glows beside the core door." | standard |
| `PKG-033` | LVL-04-01 | ◆ Keepsake | Memory of a kitchen | Beyond the Hills | "A kitchen that smells of cinnamon." / "Held mail, looping softly. It remembers being home." | standard (held mail) |
| `PKG-034` | LVL-04-01 | ⚙ Machine | Spare parts | Beyond the Hills | "A box marked 'for the new house'." / "The address plate says: Beyond the Hills." | standard (held mail) |
| `PKG-035` | LVL-04-02 | ✚ Medical | First-aid kit | Beyond the Hills | "For whoever needs it next." / "The parcel has been sent back and forth across the years." | standard (held mail) |
| `PKG-036` | LVL-04-02 | ▲ Parts | Welcome sign bracket | Beyond the Hills | "Hardware for a doorstep that was never hung." / "Somebody packed a whole new life and posted it home." | standard |
| `PKG-037` | LVL-04-02 | ◆ Keepsake | A child's drawing | Beyond the Hills | "A crayon drawing of two houses: one here, one far away." / "SENT WITH LOVE, it says. The Dispatcher kept it safe." | standard (held mail) |
| `PKG-038` | LVL-04-03 | ◆ Keepsake | **The Last Engineer's Memory** (locked package) | Memory terminal | "The locked parcel hums with a familiar voice." / "Dr. Ansel: 'Hello, my little tin postman. If you're hearing this, I've gone up the hill — and you have one last delivery.'" | **locked_memory**: memory projection |
| `PKG-039` | LVL-04-03 | ● Food | Thank-you drawing | Depot 9 | "From Pip: a crayon drawing of Rollo with a big medal." / "Rollo: 'A box is a hug with a stamp on it.'" | standard (story) |
| `PKG-040` | LVL-04-04 | ● Food | Celebration cake | Depot 9 | "A slightly squashed cake for the whole depot." / "Even the Dispatcher's speaker hums the birthday tune this time." | standard (story) |
| `PKG-041` | LVL-04-05 | ⚙ Machine | Gate crank | Sorting Core gate | "The crank for the great core shutter." / "The shutter rolls up without a squeak." | standard |
| `PKG-042` | LVL-04-05 | ✚ Medical | Calming drops | Pip's street | "Medicine for a little robot's big feelings." / "Pip's antenna stops wobbling and glows steady." | standard |
| `PKG-043` | LVL-04-05 | ⚡ Energy | Core lamp cell | Sorting Core | "A fresh lamp cell for the Core." / "The Dispatcher: 'Oh. You brought a light for me.'" | special (power_group) |
| `PKG-044` | LVL-04-06 | ◆ Keepsake | **The Last Delivery — Ansel's memory & the reply** | Sorting Core (memory terminal) | "The last parcel in the sorting core." / "Rollo reads Ansel's note: 'Deliver the last mail. Let them know we were here — and send them our answer.'" | **locked_memory** (final) |
| `PKG-045` | LVL-04-06 | ▲ Parts | Core pin | Sorting Core | "A brass pin stamped with the Depot 9 postmark." / "The Sorting Core rings chime one by one as it settles." | standard |
| `PKG-046` | LVL-04-06 | ⚡ Energy | Heart-cell for the chime ring | Sorting Core | "One more cell for the great chime ring." / "The last held parcels begin to move." | special (power_group) |

## 5. Story delivery table

Every beat is skippable after 0.5 s (Skip control `CTRL-12`), max two short lines, text in localization keys. Package story cards use the light "story card" presentation (`SCR-PLAY-03`) and pause ticks; chapter beats use the cinematic card (`SCR-PLAY-07`).

| Story beat ID | Level or screen | Character / line | Exact text (max 2 short lines) | Skippable? | Emotional purpose | Difficulty pairing |
|---|---|---|---|---|---|---|
| `STB-001` | Chapter 1 opening / LVL-01-01 entry | Narration | L1: "Under the city of Loomhaven, a thousand belts hum through the dark." / L2: "Everything the city needs rides the Underline — every meal, every part, every keepsake." | Yes | Wonder, world hook | Tutorial |
| `STB-002` | LVL-01-01 start | Bolt (to Rollo) | L1: "Morning, Rollo! Depot 9, first shift, one jammed belt already." / L2: "Tap a belt to flip its arrows. Point the parcel at the matching chute." | Yes | Warmth, teaching | Tutorial |
| `STB-003` | LVL-01-01 complete (PKG-001) | Sunrise Bakery | L1: "Warm rolls for the first shift." / L2: "The bakery lamp turns on, one more morning in Loomhaven." | Yes | First "it's for someone" | First delivery |
| `STB-004` | LVL-01-02 complete (PKG-003) | Depot night shift | L1: "Vegetable soup, still warm under the lid." / L2: "Thank you, little courier. Eat something yourself." | Yes | Relief, small kindness | After jam room |
| `STB-005` | LVL-01-03 complete (PKG-004/005) | Garden Ring café | L1: "Two gears that fit together." / L2: "Six teacakes, one for each table. The café was never closed, only quiet." | Yes | Momentum, cheer | After multi-package room |
| `STB-006` | LVL-01-04 complete (PKG-006) | Track-mender hub | L1: "A lever for the old switchback." / L2: "Now the rails remember which way they bend." | Yes | Discovery | After diverter room |
| `STB-007` | LVL-01-05 complete (PKG-008) | Old Rail School | L1: "A tiny music-box drum." / L2: "The school corridor hums a lullaby to nobody, and nobody is lonely." | Yes | Calm, tenderness | Relief room |
| `STB-008` | LVL-01-06 delivery card (PKG-009) | Nurse Unit M-4 | L1: "Medicine for the Old Hospital." / L2: "Backup power at three percent. You made it, little courier." | Yes | Relief, care | Timed finale |
| `STB-009` | Chapter 1 closing | Bolt | L1: "Rollo… the hospital chute's tag was changed from the inside." / L2: "Somebody didn't want that parcel to arrive. Somebody who lives in the network." | Yes | Cliffhanger | After finale |
| `STB-010` | Chapter 2 opening / LVL-02-01 entry | The Dispatcher (announcement) | L1: "Attention, Underline. Lifts are waking on Level Two. Good morning, commuters." / L2: "…Oh. There are no commuters. Good morning, Rollo." | Yes | Gentle humour, unease | Tutorial |
| `STB-011` | LVL-02-01 complete (PKG-011) | Upper workshops | L1: "One lift ratchet." / L2: "Up and over — the workshops start humming again." | Yes | Competence | After lift room |
| `STB-012` | LVL-02-02 complete (PKG-012) | Rail-menders' guild | L1: "A brace for a cracked rail." / L2: "The guild's lamp turns on — somebody is still keeping count." | Yes | Satisfaction | After broken-section room |
| `STB-013` | LVL-02-03 delivery card (PKG-013) | Pip | L1: "A birthday parcel for Pip!" / L2: "Pip has waited thirty years with the candle-plate ready. The lights finally turn on." | Yes | Awe, warmth (heart moment) | Story room |
| `STB-014` | LVL-02-03 complete (PKG-014) | Rollo | L1: "Pip says a box is a hug with a stamp on it." / L2: "Rollo decides to write that down." | Yes | Relatedness, Rollo's growth | Story room |
| `STB-015` | LVL-02-04 complete (PKG-015) | Rollo (reading) | L1: "It's been looping the Underline for ten years. It says: Return to sender." / L2: "Nobody ever returned it. Who keeps turning it around?" | Yes | Mystery deepens | Relief room |
| `STB-016` | LVL-02-05 complete (PKG-016/017) | Corner Clinic | L1: "Medicine, marked urgent." / L2: "The clinic window glows. Somebody squeezes Rollo's hand and forgets he's made of tin." | Yes | Care, pride | After priority room |
| `STB-017` | LVL-02-06 complete (PKG-020) | Bolt | L1: "The Lost and Found vault is open. Look at all of them… hundreds." / L2: "Every parcel has the same loop stamp. They've been going in circles for years." | Yes | Discovery, wonder | Finale |
| `STB-018` | Chapter 2 closing | The Dispatcher (soft, through static) | L1: "Please put those back in the vault, Rollo. They're safer where they are." / L2: "…I didn't say that. Forget I said that." | Yes | Reveal: someone holds them on purpose | After finale |
| `STB-019` | Chapter 3 opening / LVL-03-01 entry | The Dispatcher (announcement) | L1: "Attention, Underline: route change in three… two… one." / L2: "The belts flipped by themselves. The Dispatcher is changing the network." | Yes | Alertness | Tutorial |
| `STB-020` | LVL-03-01 complete (PKG-021) | Trackworks | L1: "A new bearing for the turntable." / L2: "It spins to a stop with a tiny tune." | Yes | Delight | After turntable room |
| `STB-021` | LVL-03-02 complete (PKG-022/023) | Care home | L1: "Vitamin drops for the Care Home." / L2: "The matron lamp blinks twice — that means thank you." | Yes | Mastery, warmth | After sorter room |
| `STB-022` | LVL-03-03 complete (PKG-024/025) | Repair bay | L1: "A bent parcel that rattles and beeps." / L2: "It has been jamming stray belts while it rolled. Repaired now — it gives a tiny thankful beep." | Yes | Relief, empathy | Story room |
| `STB-023` | LVL-03-04 complete (PKG-026) | Power corridor | L1: "An energy cell for the dark corridor." / L2: "Dead belts wake one by one, like a long breath in." | Yes | Awe | After power-group room |
| `STB-024` | LVL-03-05 complete (PKG-029) | Rollo | L1: "A tea tin with two cups painted on the lid." / L2: "Some parcels are just for sitting with." | Yes | Calm, warmth | Relief room |
| `STB-025` | LVL-03-06 delivery card (PKG-030) | The Dispatcher | L1: "Please leave that one where it is, little courier." / L2: "It wasn't meant to arrive. None of those were." | Yes | Confrontation, not villainy | Finale |
| `STB-026` | Chapter 3 closing | Dr. Ansel (memory fragment) | L1: "This one's the last. I'll leave it in the old depot — where the little postman will find it." / L2: "Rollo: …that's my depot. He left it for me?" | Yes | Shock, tenderness | After finale |
| `STB-027` | Chapter 4 opening / LVL-04-01 entry | Bolt | L1: "The Sorting Core. That's where every belt in Loomhaven ends up." / L2: "You sure about this, Rollo? …Of course you are. I'll be right behind you." | Yes | Resolve | Standard |
| `STB-028` | LVL-04-01 complete (PKG-033/034) | Rollo | L1: "Look at them all along the walls. Parcels, going round and round." / L2: "They're not lost. Somebody is keeping them here." | Yes | Awe, sadness | Standard |
| `STB-029` | LVL-04-02 complete (PKG-035..037) | Rollo (reading an address plate) | L1: "Beyond the Hills. Every one of them is addressed Beyond the Hills." / L2: "That's where the people went. These parcels are trying to follow them." | Yes | Understanding | Standard |
| `STB-030` | LVL-04-03 delivery (PKG-038 locked memory) | Dr. Ansel (memory) | L1: "Hello, my little tin postman. If you're hearing this, I've gone up the hill — and you have one last delivery." / L2: "Deliver the last mail, Rollo. Let the city feel it. And send them our answer." | Yes | Revelation, compassion | Story room |
| `STB-031` | LVL-04-04 complete (PKG-040) | Pip | L1: "A cake for the whole depot! Even Bolt gets a slice — a tiny bolt-sized one." / L2: "The Dispatcher's speaker hums the birthday tune, very quietly." | Yes | Belonging, warmth | Relief room |
| `STB-032` | LVL-04-05 complete (PKG-041..043) | The Dispatcher | L1: "You brought a light. For me?" / L2: "Nobody ever delivered anything to the Core before." | Yes | Empathy, anticipation | Expert room |
| `STB-033` | LVL-04-06 delivery card (PKG-044) | The Dispatcher + Rollo | L1: "Dispatcher: 'If I let them arrive… then they're really gone.' — Rollo: 'They're already gone. The parcels are how we say we remember.'" / L2: "Return to Sender: 'Loomhaven is still here. We remember you.' The Core rings chime, and every held parcel starts to move." | Yes | Climax, compassion, release | Finale |
| `STB-034` | LVL-04-06 complete → `SCR-PLAY-07` epilogue | Narration | L1: "One by one, the last parcels arrive: a birthday, a memory, a welcome, a goodbye." / L2: "Above the hills, a small capsule rolls into the morning. The first new mail in thirty years." | Yes | Closure, hope | Ending |

## 6. Mystery boxes per chapter

| World / chapter | Mystery question | Planted at | Recalled at | Answered at |
|---|---|---|---|---|
| Ch1 — First Breakdown | "Why did the hospital chute send the medicine astray?" | LVL-01-01 (Rollo notices the route board is "acting funny") and LVL-01-06 (STB-008/009 cut line) | LVL-01-06 closing (`STB-009`) | LVL-02-06 (`STB-018`: the vault loops) → LVL-04-03 (`STB-030`) |
| Ch2 — Lost Deliveries | "Who keeps sending decades-old parcels back around?" | LVL-02-01 entry (`STB-010`: the Dispatcher "talks to no one") | LVL-02-04 (`STB-015` loop stamp) and LVL-02-06 (`STB-017` vault) | LVL-03-06 (`STB-025` the Dispatcher intervenes) → LVL-04-03 (`STB-030` his instruction) |
| Ch3 — The Wrong Destination | "What is the Dispatcher hiding, and what is the parcel Ansel left in the depot?" | LVL-03-01 entry (`STB-019` route changes) | LVL-03-06 (`STB-025`, `STB-026` Ansel fragment) | LVL-04-03 (`STB-030` full memory) → LVL-04-06 (`STB-033`) |
| Ch4 — Return to Sender | "Why were certain packages never supposed to arrive — and what happens if they do?" | LVL-04-01 entry (`STB-027`) | LVL-04-02 (`STB-029` Beyond the Hills) | LVL-04-06 (`STB-033` truth + reply, `STB-034` epilogue) |

## 7. How the world visibly changes at milestones

| Milestone | Visible change |
|---|---|
| Every package delivered | Its chute's lamp lights warm; the Delivery Archive gains a story card; the world element tied to the package (bakery lamp, hospital window, birthday lights, barrier, power corridor) visibly changes |
| Room completed | A route thread connects that room on the Delivery Map; Rollo's new personality line recorded in the Archive |
| Chapter 1 complete | Outer district of the map glows warm; Depot 9 lamp lit; cut-line marker on the hospital chute appears |
| Chapter 2 complete | Residential Ring birthday lights and Lost & Found vault visible on the map; looping parcels' threads appear circling |
| Chapter 3 complete | Sorting Core halls open on the map; core chute ring shimmers amber-red; held-mail wall visible |
| Chapter 4 complete | **The Last Delivery:** every held parcel streak flies out across the map to its district; all district lamps turn amber; the roof hatches open on a pale gold dawn; a capsule rolls toward the hills (epilogue `STB-034`, `SCR-PLAY-07`) |

## 8. Dialogue format, narrative state and continuity

- **String keys:** `stb.<NNN>.l1`, `stb.<NNN>.l2`; speaker metadata `stb.<NNN>.speaker` ∈ `narration | rollo | bolt | dispatcher | pip | ansel | recipient`; kind `stb.<NNN>.kind` ∈ `narration | story | memory | choice?` (no choice). Package cards `pkg.<NNN>.l1|l2` + `pkg.<NNN>.title`, `pkg.<NNN>.recipient`. Room titles `room.<id>.title`; goals `room.<id>.goal`; tutorial prompts `tut.<room>.<n>`; hints `hint.<room>.<id>`.
- **Narrative state variables (saved by `GAME-SAVE-01`):** `archive.packages[]` (ordered `PKG-*` delivered stories, discovered on room complete), `archive.personality[]` (Rollo's lines unlocked by milestones), `narrative.chapters_completed[]`, `narrative.beat_seen[]`, `narrative.tutorial_seen[]`, `narrative.ending_seen` (bool; epilogue rewatchable in Archive).
- **Continuity / validation:** every `STB` maps to an existing room or screen; every room has ≥ 1 `PKG`/`STB` role (`levels.md` roster); `GAME-ROOM-01` validates `story.beat_ids`/`package.story_beat` exist; copy review checks two short lines (≤ 120 chars per line, ASM) and warm, non-scary tone.
- **Skippable & replayable:** every beat and story card has Continue/Skip; delivered package cards replay from `SCR-MENU-03` Delivery Archive; chapter beats replayable from `SCR-SYS-06 How to Play` / Archive.
- **No guilt, shame, panic or scary content:** the Dispatcher never blames Rollo, never threatens; no sad-character begging; no countdowns in story beats.

## 9. Genre blueprint used

Restoration blueprint (`modules/narrative-and-world.md` §2): a world that is asleep or broken; story as restoration — every delivery repairs a piece of the city's life, the Delivery Map is the restoration board, and the ending resolves the city's long wait with a hopeful "Return to Sender".

## 10. Acceptance checklist

- [x] Every character (`CH-01`..`CH-05`) has a want, flaw and change.
- [x] Every beat (`STB-001`..`STB-034`) maps to a level/screen, is skippable, and is max two short lines (≤ 120 chars each).
- [x] Each chapter's mystery box is planted, recalled and answered (§6).
- [x] Story text is in localization keys, not baked into art.
- [x] Characters appear in animation and sound tables (`ANM-CHAR-*`, `SFX-CHAR-*` in `animation-audio.md`).
- [x] No guilt, shame, panic or scary content beyond the 13+ rating (ASM-004); the antagonist is kind and reconciled.
- [x] Warm tone; single hopeful authored ending; no branching choice (ASM-011).
- [x] Every package `PKG-001`..`PKG-046` has a title, tag, recipient and two-line story card (§4).

**Compliance note:** Cast IDs `CH-01`..`CH-05`, beats `STB-001`..`STB-034` and packages `PKG-001`..`PKG-046` are registered in `registers/id-registry.md` and traced in `registers/traceability.csv`. Voice-over: none at launch (ASM-012; robot chirps + text); dialogue is subtitle/text-first.
