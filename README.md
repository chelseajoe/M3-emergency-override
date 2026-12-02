# Emergency Override

A one-screen, *Keep Talking and Nobody Explodes*–style speaking game for **Unit 6: Know the Rules** (New Frontiers 3).

The emergency panel goes on the projector. One student, the **operator**, stands at the laptop and is the only person who touches it. The rest of the team are **experts**: they sit with their backs to the screen and hold the printed manual. The team can only defuse the panel by talking to each other in English.

## Files

| File | What it is |
| --- | --- |
| `index.html` | The whole game: the panel, the options and the rules slides. |
| `expert-manual-print.pdf` | The printed manual for the experts: 6 A4 pages, black and white. |
| `README.md` | This file. |

## Put it on GitHub Pages

1. Create a new **public** repository and upload the three files to its top level.
2. Open **Settings → Pages**, choose **Deploy from a branch**, pick `main` and `/ (root)`, and save.
3. After about a minute the game is at `https://YOUR-USERNAME.github.io/REPOSITORY-NAME/`.

**No internet?** Download `index.html` to the laptop or a USB drive and double-click it. Everything works offline; only the fonts look plainer.

## Before class

1. Print `expert-manual-print.pdf`, one copy per team or one set to pass to the playing team.
2. Open the game on the projector laptop and click **Options**.
3. Set the number of teams, the time limit, the modules per round and the team names, then click **Save options**.
4. Click **Rules** to show the two rules slides: how to play, and an example of what to say for each module.

## The panel screen

| Button | What it does |
| --- | --- |
| Options | Teams (2–10), team names, the time limit (1–20 minutes), modules per round (4, 6 or 8), which module types to use, and Reset all scores. Always available. Opening it during a round pauses the clock: **Cancel** carries on with the round, and **Save options** restarts the round for the same team with the new options. |
| Rules | Two rules slides for the projector. Use the arrow keys or Next / Previous. |
| Pause | Stops the clock. Resume carries on. |
| +30 s | Adds 30 seconds during a round, or while paused. |
| Give a strike | Gives the playing team a strike if you see a rule broken, such as an expert looking at the screen. |
| Sound on / off | Turns the alarm, ticking and other sounds on or off. |

**Before each round,** the panel shows *“[Team], you’re up”*. You can:
- tap another team’s name to choose who plays,
- change the time for that round only, with −30 s / +30 s,
- press **Start the countdown**.

## How to play

1. **One operator, the rest are experts.** Only the operator touches the laptop. Experts sit with their backs to the screen and use the printed manual.
2. **Take turns.** Each time a module turns green, the next person on the team becomes the operator. The panel reminds them.
3. **Operators describe what they see** in full sentences: “There is…”, “I can see…”, “The light is…”, “The button says…”.
4. **Experts find the rule** in the manual and give instructions: “Cut the first wire.”, “Press it when the light is green.”
5. **Ask before you touch:** “May I…?”, “Can I…?”, “Do you mind if I…?”. Answer with “Yes, you may.” or “No, you may not.”
6. **Mistakes are strikes.** Each strike takes **15 seconds** off the clock. **Three strikes, or the clock reaching 0:00, and the panel explodes.**
7. **Solve the modules in any order.** Each module’s corner light turns green and shows **Safe** when it’s solved.

## Scoring

- **A defused panel:** the score is the **time left on the clock**, for example 2:15.
- **An explosion:** the score is 0:00.
- **Best score kept:** each team keeps its best score, and the leaderboard is sorted from most time left to least.
- **Typing scores:** click **Type scores** on the leaderboard to type or change any team’s score. Type a time like `2:15` or a number of seconds like `135`, then press Enter or click Done. Leave a box empty to clear that score.
- **Saved on this laptop:** scores, names and options are saved in this browser, so a tournament can continue next lesson. **Options → Reset all scores** clears the scores and keeps the names.

## What changes every round

Everything comes from the printed manual. Only which options appear, and in which order, changes.

- **Modules take turns.** The module types used least so far are picked first, so with 4 modules per round every type comes up equally often.
- **No repeats.** Every module draws its puzzle like a shuffled deck: each option in the manual comes up once before any option repeats, and a new deck never starts with the option that just came up. So nothing appears in two rounds in a row: not the disaster, light color, room, button word, rule broken, emergency or symbol column.
- **The wire rules take turns,** so the answer isn’t always “cut the second wire.”
- **The symbol pictures change** even when a column comes up again.
- **Positions change:** where the modules are on the panel and the order of the supply keys change every round.
- **Saved on this laptop:** the decks are saved in the browser, so the variety carries on from one lesson to the next.

## The eight modules

Any mistake in a module is a strike.

### Supply crate
The operator describes a disaster. The experts name exactly two items, and the operator taps those two keys.

| Disaster | The operator sees | Take these two |
| --- | --- | --- |
| Flood | water everywhere, the street is like a river | whistle and radio |
| Fire | smoke, very hot | dust mask and flashlight |
| Earthquake | the floor is shaking, books are falling | first aid kit and whistle |
| Storm | very strong wind, trees are falling | radio and blanket |
| Gas leak | a strange smell, people are coughing | dust mask and water |
| Power cut | the lights are off, computers stopped | flashlight and can opener |

### Permission lock
The operator says the warning-light color, then must read each lever’s permission question aloud and tap **They said yes** or **They said no**. Once every allowed lever is up, they tap **Lock the levers**.

| Light | Allow | Do not allow |
| --- | --- | --- |
| Red | shut the red valve, keep the blue wire | delay the alarm |
| Yellow | delay the alarm | keep the blue wire, shut the red valve |
| Blue | keep the blue wire, delay the alarm | shut the red valve |
| Green | shut the red valve | keep the blue wire, delay the alarm |

### Safe place keypad
The operator reads three details. The experts find the matching room, and the operator types its number and taps **Enter**.

| Room | Floor | Door | Next to |
| --- | --- | --- | --- |
| 128 | 1 | Blue | the library |
| 184 | 2 | Red | the library |
| 246 | 2 | Red | the stairs |
| 290 | 3 | Red | the kitchen |
| 315 | 1 | Red | the elevator |
| 333 | 2 | Blue | the kitchen |
| 402 | 1 | Green | the stairs |
| 455 | 3 | Green | the library |
| 507 | 1 | Green | the kitchen |
| 568 | 3 | Blue | the elevator |
| 619 | 2 | Green | the elevator |
| 721 | 3 | Blue | the stairs |

### The button
The operator reads the word on the button. They press it when the changing light strip shows the right color. The button’s own color doesn’t matter.

| Button says | Press when the strip is |
| --- | --- |
| Evacuate | Green |
| Hold | Red |
| Release | Blue |
| Abort | Yellow |

### Rule breaker
The operator describes the rule being broken. The experts find the fine, and the operator builds that amount on the money counter (+1000, +100, −100) and taps **Issue fine**.

| Rule broken | The operator sees | Fine |
| --- | --- | --- |
| Parking next to a fire hydrant | a car next to a fire hydrant | 1,000 baht |
| Taking photos in a museum | a camera in a museum | 400 baht |
| Not recycling | bottles in the wrong bin | 200 baht |
| Filming a movie in the cinema | a video camera in the cinema | 2,000 baht |
| Riding without a helmet | a motorcycle rider with no helmet | 600 baht |
| Dropping litter | rubbish on the street | 800 baht |

### Wires
The operator says how many wires there are and their colors, from the top. The experts read these rules **in order** and follow the **first** one that is true:

1. If there are no red wires, cut the second wire.
2. If the last wire is white, cut the last wire.
3. If there is more than one blue wire, cut the last blue wire.
4. If none of these rules is true, cut the first wire.

### Emergency phone
The operator describes the emergency. The experts choose the service and read the number one digit at a time, and the operator dials it and taps **Call**. These are the real Thai emergency numbers.

| If the operator sees | Call | Number |
| --- | --- | --- |
| smoke or fire in a building | Fire department | 199 |
| someone is hurt or very sick | Ambulance | 1669 |
| a crime, like stealing | Police | 191 |
| a car accident on the highway, nobody hurt | Highway police | 1193 |
| a tourist needs help | Tourist police | 1155 |
| a flood, storm or other disaster | Disaster hotline | 1784 |

### Symbol keypad
The operator describes four pictures. The experts find the column that has all four, and the operator presses them in the order they appear in that column, from top to bottom.

| Column 1 | Column 2 | Column 3 |
| --- | --- | --- |
| star | house | ring |
| moon | heart | flag |
| heart | cross | drop |
| drop | star | diamond |
| lightning | triangle | moon |
| arrow | diamond | house |

The **comms radio** is not a module. It shows the operator sentence starters for the module they touched last, and reminds teams to switch operator.

## Unit 6 language practiced

- **Section A (rules):** rules, fine, trouble, instructions.
- **Section B (permission):** keep, shut, delay, plus “May I…?” and “Yes, you may.”
- **Section C (emergencies):** alarm, emergency, disaster, kit, evacuate, whistle, manual.
- **Section D:** follow, look for, exactly, place, details, allow.
- **Grammar:** conditionals, in the wires and the button (“When the light turns green, press it”).

If you change any of the game’s content lists in `index.html` (`DIS`, `PERM`, `ROOMS`, `BTN`, `FINES`, `WIRE_RULES`, `CALLS`, `SYMCOLS`), update the printed manual to match.
