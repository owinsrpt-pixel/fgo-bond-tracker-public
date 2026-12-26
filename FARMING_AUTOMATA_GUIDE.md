# Farming Automata guide

Farming Automata plays a quest for you, following a strategy you write, and repeats it. It works with **Fate/Grand Order NA** on **Android 14 or later**.

## Read this first

- **This is a beta.** Farming Automata has not been confirmed on a physical phone in this edition. Start with one battle.
- **Your account is at risk.** Automatic play may break the game's terms of use. The publisher can suspend your account without notice. Whether you use it is your decision.
- **Stay near the phone.** The app stops when it cannot confirm what it sees, but no reader is perfect.
- **It spends AP**, and AP fruits if you choose them. It never uses Saint Quartz, Command Spells, purchases or Exchange.

## 1. Prepare the app

1. Create an NA profile and download the catalogs.
2. Add your Servants under **Collection**, and your Craft Essences if the party uses them.
3. Open **Farming > Open Farming Simulator** and build the party you use in the game, including the support. Save it if you want to keep it.

## 2. Write a strategy

Open **Farming > Open Farming Automata > Saved Battle Configurations > Create configuration**.

1. Give it a name and choose **NA**.
2. In the **Visual Editor**, add what happens each turn: Servant skills and their target, Mystic Code skills, Order Change and Noble Phantasms. The strategy must have **three waves**, like the quest.
3. Choose the **Card Priority** used for the remaining cards.
4. Optionally link a **reference party**. The strategy then runs only with that saved party.
5. Tap **Save revision**.

The **Text Editor** shows the same strategy as a short command. You can also import `.fga` files. An imported strategy can be stored and reviewed, but Auto Battle runs only strategies created in this app.

Example: `ade14,#,4,#,4` means: Servant 1 uses skill 1; Servant 2 uses skill 1, and skill 2 on Servant 1; then Servant 1 uses the Noble Phantasm. In waves two and three, Servant 1 uses the Noble Phantasm again. `#` separates waves.

## 3. Choose the support

Select the strategy in **Farming Automata**, then open **Support Selection**.

| Option | What happens |
|---|---|
| Use party support | Looks for the same Servant as the support of your party |
| Any support | Takes the first one that meets your filters. The strategy must not depend on the support's skills or Noble Phantasm |
| Manual selection | You choose the support between battles |

You can also ask for a Craft Essence (prefer or require one, or any compatible Bond CE), Max Limit Break, minimum skill levels, and a maximum number of **Update List** refreshes.

## 4. Decide about AP

Open **AP Recovery Settings**. No fruit is selected at first, so none is used.

1. Tick the fruits you allow: Golden, Silver, Bronze or Bronzed Cobalt.
2. Put them in order.
3. Set the maximum number of fruits for one session.

Each session shows this plan before it starts, and you can untick it for that session. Without recovery, the session stops when AP runs out.

## 5. Allow what Android requires

1. In the battle session panel, tap **Read the notice** and accept it.
2. Tap **Open Accessibility settings** and turn on **FGO Bond Tracker Auto Battle**.
3. If Android says the setting is restricted, open **Settings > Apps > FGO Bond Tracker**, tap the menu in the corner, choose **Allow restricted settings**, and try again. Android does this for apps installed outside a store. The menu name can vary by manufacturer.

Turn the service off when you finish farming.

## 6. Start a session

1. In the game, enter the quest with your party and stop at **Wave 1, Turn 1** without tapping anything.
2. Go back to FGO Bond Tracker, choose the strategy, the party and the **Requested Battles**.
3. Tick the confirmation and tap **Start Auto Battle**.
4. When Android asks, share **only Fate/Grand Order**.
5. Return to the game. Keep the phone unlocked and in landscape.

You can **Pause**, **Resume** or **Stop** from the app or from its notification.

After the last battle the app stays on the Servant Bond screen and records the result, as Single Capture does. A reading it is not sure about goes to Pending review.

## What it does on its own

| Situation | Response |
|---|---|
| A notification or the notification shade covers the game | Waits without tapping, up to 60 seconds for each step |
| A phone call | Pauses until you tap Resume |
| Bond Level Up appears | Closes it and continues |
| A reading is too old to act on | Reads the screen again before tapping |
| Another app, a keyboard or the lock screen covers the game | Stops |
| It cannot confirm the screen, the fruit or the quantity | Stops |

## If it stops

The panel shows the reason. The most common ones:

| Reason | What to do |
|---|---|
| `AP_LIMIT_REACHED` | The session used the fruits you allowed. Start a new one if you want to continue |
| `AP_DIALOG_UNREADABLE`, `AP_STOCK_CONFLICT` | The fruit dialog could not be confirmed, so no fruit was used. Finish that step yourself and start again |
| `INPUT_DISABLED` | The accessibility service was turned off |
| `CONTEXT_LOST`, `VISIBILITY_TIMEOUT` | The game was not visible for too long |
| `INTERRUPTION_TIMEOUT` | Something covered the game for more than 60 seconds |

To report a problem, tap **Export diagnostics** and open a [GitHub issue](https://github.com/owinsrpt-pixel/fgo-bond-tracker-public/issues). The file has game steps and times. It has no images, profile or party names, or names of other apps. Read it before you share it, because issues are public.
