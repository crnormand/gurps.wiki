Use this page to share any cool macros you've created for NaN's GURPS 4th Ed. Game Aid for Foundry.

## Ammunition / Resource Spend Assistant
Type: Script

Contributor: Farmeroz (Discord)

Description: Helps players and GMs manage ammunition, arrows, charges, power cells, magazines, batteries, spell charges, or any other expendable quantity stored in GGA Resource Trackers that is consumed via a ranged weapon attack.

#### User Guide:  **Read This Before Installing or Using!**

_This macro has a lot of options, so please read the below thoroughly to understand how to use it._

 GGA Ammunition / Resource Spend Assistant – User and Configuration Guide

 Purpose

The **Ammunition / Resource Spend Assistant** is a Foundry VTT macro for **GURPS Game Aid (GGA)**.  It helps players and GMs manage ammunition, arrows, charges, power cells, magazines, batteries, spell charges, or any other expendable quantity stored in GGA Resource Trackers.

The macro can work as:

1. a fully generic assistant
2. a preconfigured weapon helper
3. a silent one-click weapon macro

It does **not** include official GURPS weapon statistics, rules tables, or paid rules content.  It only uses data already present on the actor sheet and values configured by the GM or player.

---

 Requirements

Before using the macro:

1. Select exactly one token.
2. The selected token must have an actor.
3. The actor must have at least one GGA Resource Tracker.
4. To roll attacks, the actor must have a matching ranged weapon/attack in GGA.

Resource Trackers are the intended place to store values such as:

- pistol magazine
- rifle magazine
- spare rounds
- arrows
- bolts
- power cells
- blaster packs
- battery charge
- grenades
- spell charges
- hero points or other custom expendables

---

 Main modes

 Generic mode

Use generic mode when you want the macro to ask what to do each time.

Set:

```js
const PRECONFIG = {
  enabled: false,
  ...
};
```

The macro opens a dialogue where the user chooses:

- ranged weapon, if any
- ammo/resource tracker
- spend amount
- low-ammo warning
- reload mode
- spare tracker, if needed
- attack roll option
- attack timing
- private/GM whisper option

 Preconfigured dialogue mode

Use this when you want the macro to preselect a known weapon and tracker, but still let the user review or edit the choices.

Set:

```js
const PRECONFIG = {
  enabled: true,
  showDialog: true,
  ...
};
```

 Silent one-click mode

Use this when you want the macro to run immediately.

Set:

```js
const PRECONFIG = {
  enabled: true,
  showDialog: false,
  ...
};
```

Use silent mode only after testing with `showDialog: true`.

---

 CONFIG block

`CONFIG` controls general macro behaviour.

 title

```js
title: "Ammunition / Resource Spend Assistant"
```

The default macro title.

 defaultSpend

```js
defaultSpend: 1
```

The default spend amount in generic mode.

 defaultReloadAmount

```js
defaultReloadAmount: 0
```

The default reload amount in generic mode.

 defaultLowWarningAt

```js
defaultLowWarningAt: 0
```

A value of `0` means automatic:

1. selected weapon RoF, if found
2. spend amount
3. 1

 attackTiming

```js
attackTiming: "after-spend"
```

Options:

- `"after-spend"`
- `"before-spend"`

Use `"after-spend"` for the simpler workflow.  Use `"before-spend"` to roll first and spend the actual chosen RoF shots.

 debug

```js
debug: false
```

Set to `true` only while troubleshooting.  It writes extra details to the browser console.

 showTrackerPaths

```js
showTrackerPaths: false
```

Set to `true` if you need to see tracker paths in the dialogue, for example:

```text
Pistol Magazine – 8 / 15 [additionalresources.tracker.0001]
```

For normal use, leave this as `false`.

---

 PRECONFIG block

`PRECONFIG` controls optional weapon-specific setup.

 Generic macro

```js
const PRECONFIG = {
  enabled: false,
  ...
};
```

This gives the normal generic dialogue.

 Preconfigured fire button

```js
const PRECONFIG = {
  enabled: true,
  title: "Auto Pistol - Fire",

  weaponName: "Auto Pistol",
  ammoTrackerName: "Auto Pistol Magazine",
  spareTrackerName: "9mm Spare Rounds",

  defaultSpend: "auto",
  defaultReloadMode: "none",
  defaultReloadAmount: 0,

  lowWarningAt: 0,

  rollAttack: true,
  attackTiming: "before-spend",

  privateMessage: false,
  allowNegative: false,

  showDialog: true
};
```

This preselects the pistol and magazine, rolls the attack, captures the chosen RoF shots, and spends that number.

 Silent fire button

```js
const PRECONFIG = {
  enabled: true,
  title: "Auto Pistol - Fire",

  weaponName: "Auto Pistol",
  ammoTrackerName: "Auto Pistol Magazine",
  spareTrackerName: "9mm Spare Rounds",

  defaultSpend: "auto",
  defaultReloadMode: "none",
  defaultReloadAmount: 0,

  lowWarningAt: 0,

  rollAttack: true,
  attackTiming: "before-spend",

  privateMessage: false,
  allowNegative: false,

  showDialog: false
};
```

This runs immediately.  Test with `showDialog: true` first.

 Silent reload button

```js
const PRECONFIG = {
  enabled: true,
  title: "Auto Pistol - Reload",

  weaponName: "Auto Pistol",
  ammoTrackerName: "Auto Pistol Magazine",
  spareTrackerName: "9mm Spare Rounds",

  defaultSpend: 0,
  defaultReloadMode: "transfer",
  defaultReloadAmount: "to-full",

  lowWarningAt: 0,

  rollAttack: false,
  attackTiming: "after-spend",

  privateMessage: false,
  allowNegative: false,

  showDialog: false
};
```

This fills the magazine from spare rounds.

---

 Matching weapons and trackers

The macro searches the selected actor.

 Weapon matching

`weaponName` may be an exact or partial match.

```js
weaponName: "Auto Pistol"
```

This may match:

```text
Auto Pistol, .40/TL8
```

Exact names are safer.  Partial names are convenient but can be ambiguous if an actor has several similar weapons.

 Tracker matching

`ammoTrackerName` and `spareTrackerName` may also be exact or partial matches.

```js
ammoTrackerName: "Pistol Magazine"
spareTrackerName: "9mm Spare"
```

If a configured weapon or tracker is not found, silent mode falls back to opening the dialogue instead of doing something risky.

---

 Spend amount

The spend amount can be a number or a special value.

 Number

```js
defaultSpend: 1
```

Spends 1.

```js
defaultSpend: 3
```

Spends 3.

 RoF / auto

```js
defaultSpend: "rof"
```

or

```js
defaultSpend: "auto"
```

Uses the selected weapon’s parsed RoF.  If RoF cannot be found, it falls back to `CONFIG.defaultSpend`.

This is useful for burst-fire buttons.

---

 Low-ammo warning

The low-warning field controls when the macro posts a visible **LOW AMMO** warning.

A value greater than 0 uses that exact threshold.

```js
lowWarningAt: 5
```

Warns when the remaining tracker value is 5 or lower.

A value of 0 means automatic:

1. weapon RoF, if available
2. spend amount
3. 1

```js
lowWarningAt: 0
```

This answers the practical question: “Do I have enough left for one more full firing action?”

---

 Reload modes

The macro supports four reload modes.

 none

```js
defaultReloadMode: "none"
```

No reload occurs.  The macro only spends from the ammo tracker.

 add

```js
defaultReloadMode: "add"
defaultReloadAmount: 5
```

Adds the reload amount to the ammo tracker.

This is useful for abstract charge restoration or partial reloads not drawn from a spare tracker.

 set-max

```js
defaultReloadMode: "set-max"
```

Sets the ammo tracker to its maximum value.

This does not subtract from spare ammunition.

 transfer

```js
defaultReloadMode: "transfer"
defaultReloadAmount: "to-full"
spareTrackerName: "9mm Spare Rounds"
```

Transfers ammunition from the spare tracker to the ammo tracker.

If there is not enough in the spare tracker, the macro transfers what is available and warns the user.

---

 Reload amount

`defaultReloadAmount` may be a number or `"to-full"`.

 Number

```js
defaultReloadAmount: 6
```

Reloads or transfers 6.

 to-full

```js
defaultReloadAmount: "to-full"
```

Calculates enough ammunition to fill the ammo tracker after any spend.

Example:

- magazine max: 15
- current magazine: 4
- spend amount: 0
- reload amount: `"to-full"`

The macro transfers 11 from the spare tracker, if available.

---

 Attack timing

 Spend first, then roll attack

```js
attackTiming: "after-spend"
```

Order:

1. Spend configured amount.
2. Update tracker.
3. Post summary.
4. Roll selected ranged attack via GGA.

This is useful when the player already knows how many shots they are firing.

 Roll attack first, then spend captured shots

```js
attackTiming: "before-spend"
```

Order:

1. Roll selected ranged attack through GGA.
2. If GGA asks how many shots are fired, capture the chosen number.
3. Spend that captured number from the ammo tracker.
4. Post summary.

This is useful for ranged weapons where the user chooses the RoF during the normal GGA attack workflow.

---

 Insufficient ammo handling in fire-first mode

When using:

```js
attackTiming: "before-spend"
```

and selected shots exceed available ammo, the macro shows a warning dialogue before the attack roll is made.

 Fire available ammo only

Changes the attack to the number of shots actually available.

Example:

- selected shots: 3
- ammo available: 2

The macro tells GGA to proceed with 2 shots.

 Fire selected shots anyway

Keeps the selected number of shots and posts a clear chat warning that the attack used more shots than were available.

This gives the GM enough information to adjust manually.

 Cancel attack

Stops the attack and spends no ammo.

Closing the warning dialogue also counts as cancelling.

---

 RoF 1 weapons and no-prompt attacks

Some weapons do not trigger a GGA number-of-shots dialogue.  For these, the macro cannot capture a chosen RoF because there is no RoF prompt.

In fire-first mode, if the weapon has RoF 1 or no detectable RoF and there is no ammo available, the macro stops before rolling and posts an insufficient-ammo warning.

---

 Private / GM whisper

Tick **Private / GM whisper** or set:

```js
privateMessage: true
```

to whisper the macro’s summary and warnings to the GM.

The attack roll itself follows GGA’s normal attack roll handling.

---

 Allow negative ammo

```js
allowNegative: false
```

Prevents tracker values from going below zero.

```js
allowNegative: true
```

Allows the macro to spend below zero if the tracker itself permits it.

For normal ammunition, leave this as `false`.

---

 Worked examples

 Blaster power pack

```js
const PRECONFIG = {
  enabled: true,
  title: "Blaster Carbine - Fire",

  weaponName: "Blaster Carbine",
  ammoTrackerName: "Blaster Power Pack",
  spareTrackerName: "Spare Power Packs",

  defaultSpend: "auto",
  defaultReloadMode: "none",
  defaultReloadAmount: 0,

  lowWarningAt: 0,

  rollAttack: true,
  attackTiming: "before-spend",

  privateMessage: false,
  allowNegative: false,

  showDialog: true
};
```

 Bow and arrows

```js
const PRECONFIG = {
  enabled: true,
  title: "Bow - Shoot Arrow",

  weaponName: "Bow",
  ammoTrackerName: "Arrows",
  spareTrackerName: "",

  defaultSpend: 1,
  defaultReloadMode: "none",
  defaultReloadAmount: 0,

  lowWarningAt: 3,

  rollAttack: true,
  attackTiming: "after-spend",

  privateMessage: false,
  allowNegative: false,

  showDialog: true
};
```

---

 Recommended setup pattern

For each commonly used weapon, consider making two macros:

1. Fire macro
2. Reload macro

Example:

- `Auto Pistol - Fire`
- `Auto Pistol - Reload`
- `M4A1 - Fire`
- `M4A1 - Reload`
- `Bow - Shoot`
- `Bow - Restock`

Use the generic macro for unusual situations.

---

 Troubleshooting

 The tracker list shows technical paths

Set:

```js
showTrackerPaths: false
```

Technical paths are useful for debugging but not needed in normal play.

 The macro says the configured weapon was not found

Check `weaponName`.

Use a distinctive part of the attack name, or copy the exact ranged attack name from the actor sheet.

 The macro says the configured tracker was not found

Check `ammoTrackerName` and `spareTrackerName`.

The names must match Resource Trackers on the selected actor.

 The wrong tracker is selected

Use a more specific tracker name.

For example, use:

```js
ammoTrackerName: "Auto Pistol Magazine"
```

instead of:

```js
ammoTrackerName: "Magazine"
```

 The attack does not roll

Confirm:

- a ranged weapon is selected or configured
- `rollAttack: true`
- GGA is active
- the weapon name matches an actor ranged attack

 RoF is not detected

The macro reads the leading number from the weapon’s RoF field.

If the RoF field is missing or unusual, the macro falls back to the spend amount.

 Fire-first mode does not capture shots

Use spend-first mode:

```js
attackTiming: "after-spend"
```

Fire-first mode depends on the current GGA RoF prompt workflow.  If GGA changes that workflow in a future version, spend-first remains the safer fallback.

 I cancelled the roll and ammo was not spent

That is expected in fire-first mode.  If the attack is not rolled, the macro does not spend ammo.

 I fired more shots than available

If you choose **Fire selected shots anyway**, the macro posts a clear insufficient-ammo warning.  The GM can manually adjust the attack result if needed.

---

 Release notes

Tested behaviours during development included:

- generic mode
- preconfigured mode with dialogue
- silent preconfigured mode
- tracker de-duplication
- spend handling
- reload add
- reload to max
- reload transfer
- insufficient spare ammo transfer
- insufficient-ammo notification
- private/GM whisper output
- red LOW AMMO output
- RoF-derived low-warning behaviour
- RoF-derived default spend
- generic/no-weapon behaviour
- optional ranged attack rolling through GGA OtF execution
- safe fallback to dialogue when configured names are not found
- fire-first actual RoF capture
- insufficient-ammo interception before the attack roll
- clear choices for insufficient ammo

---

 IP safety note

This macro is a table utility.  It does not provide GURPS rules text, weapon statistics, equipment tables, or any paid sourcebook content.

Users must create their own actor weapons and Resource Trackers using material they own or their own campaign rules.

### **The macro**

```js

/*
Ammunition / Resource Spend Assistant
Type: Script
For: GURPS Game Aid for Foundry VTT

One macro, two modes:
- PRECONFIG.enabled = false: generic dialogue.
- PRECONFIG.enabled = true: preconfigured weapon/tracker defaults.
- PRECONFIG.showDialog = false: silent one-click mode.

Attack timing:
- "after-spend": spend selected amount first, then roll attack.
- "before-spend": roll attack first, capture GGA's chosen RoF shots, then spend ammo.

IP note:
This macro does not provide GURPS weapon stats, rules tables, or paid rules content.
It only uses existing actor data and user-created Resource Trackers.
*/

// ==================================================
// USER CONFIGURATION
// ==================================================

const CONFIG = {
  title: "Ammunition / Resource Spend Assistant",

  defaultSpend: 1,
  defaultReloadAmount: 0,
  defaultLowWarningAt: 0,

  // "after-spend" is simpler.  "before-spend" captures the chosen GGA RoF shots.
  attackTiming: "after-spend",

  fallbackBroadTrackerSearch: true,
  includePrimaryTrackers: false,

  ammoNameHints: [
    "ammo", "ammunition", "magazine", "clip", "rounds", "bullets",
    "bolts", "arrows", "shots", "charges", "battery", "cell",
    "power pack", "pack"
  ],

  debug: false,
  showTrackerPaths: false
};

const PRECONFIG = {
  enabled: false,

  title: "",

  weaponName: "",
  ammoTrackerName: "",
  spareTrackerName: "",

  defaultSpend: "auto",
  defaultReloadMode: "none",
  defaultReloadAmount: 0,

  lowWarningAt: 0,

  rollAttack: false,
  attackTiming: "",

  privateMessage: false,
  allowNegative: false,

  showDialog: true
};

// ==================================================
// BASIC CHECKS
// ==================================================

const selected = canvas.tokens.controlled;

if (!selected || selected.length === 0) {
  ui.notifications.warn("Select one token first.");
  return;
}

if (selected.length > 1) {
  ui.notifications.warn("Select only one token for this macro.");
  return;
}

const token = selected[0];
const actor = token.actor;

if (!actor) {
  ui.notifications.warn("Selected token has no actor.");
  return;
}

if (!globalThis.GURPS) {
  ui.notifications.warn("GGA was not found.  Tracker changes may still work, but attack rolling will not.");
}

// ==================================================
// HELPERS
// ==================================================

function titleText() {
  return PRECONFIG.enabled && PRECONFIG.title ? PRECONFIG.title : CONFIG.title;
}

function log(...args) {
  if (CONFIG.debug) console.log(`${titleText()}:`, ...args);
}

function escapeHtml(value) {
  return String(value ?? "").replace(/[&<>"']/g, ch => ({
    "&": "&amp;", "<": "&lt;", ">": "&gt;", "\"": "&quot;", "'": "&#039;"
  }[ch]));
}

function normalise(value) {
  return String(value ?? "").trim().toLowerCase();
}

function toNumber(value, fallback = 0) {
  const n = Number(value);
  return Number.isFinite(n) ? n : fallback;
}

function getFormElement(html) {
  if (html instanceof HTMLElement) return html;
  if (html?.[0] instanceof HTMLElement) return html[0];
  if (html?.element instanceof HTMLElement) return html.element;
  if (html?.currentTarget instanceof HTMLElement) return html.currentTarget;
  return document;
}

function fieldValue(html, selector, fallback = "") {
  const root = getFormElement(html);
  const element = root.querySelector(selector);
  return element ? element.value : fallback;
}

function fieldChecked(html, selector) {
  const root = getFormElement(html);
  const element = root.querySelector(selector);
  return !!element?.checked;
}

function trackerDisplayName(tracker, path) {
  return tracker.name || tracker.alias || tracker.label || path;
}

function isLikelyTracker(obj) {
  if (!obj || typeof obj !== "object") return false;
  return (!!obj.name || !!obj.alias || !!obj.label) &&
    Object.prototype.hasOwnProperty.call(obj, "value") &&
    Object.prototype.hasOwnProperty.call(obj, "max");
}

function isPrimaryTracker(name, path) {
  const n = normalise(name);
  const p = normalise(path);
  return ["hp", "fp"].includes(n) || p === "hp" || p === "fp" || p.endsWith(".hp") || p.endsWith(".fp");
}

function trackerSortScore(tracker) {
  const name = normalise(tracker.name);
  const path = normalise(tracker.path);
  let score = 0;
  if (path.startsWith("additionalresources.tracker.")) score += 100;
  for (const hint of CONFIG.ammoNameHints) {
    if (name.includes(hint)) score += 10;
  }
  return score;
}

function trackerOptionText(tracker) {
  const pathHint = CONFIG.showTrackerPaths ? ` [${tracker.path}]` : "";
  return `${tracker.name} — ${tracker.value} / ${tracker.max}${pathHint}`;
}

function attackOptionText(attack) {
  const rof = getWeaponRof(attack);
  return rof > 0 ? `${attack.name} — RoF ${rof}` : attack.name;
}

function optionList(items, formatter, includeBlank = false, blankText = "None", selectedIndex = "") {
  const blankSelected = selectedIndex === "" ? "selected" : "";
  const blank = includeBlank ? `<option value="" ${blankSelected}>${escapeHtml(blankText)}</option>` : "";
  return blank + items.map((item, index) => {
    const selected = String(index) === String(selectedIndex) ? "selected" : "";
    return `<option value="${index}" ${selected}>${escapeHtml(formatter(item))}</option>`;
  }).join("");
}

function clampTrackerValue(tracker, value) {
  let newValue = toNumber(value, 0);
  if (tracker?.isMinimumEnforced && Number.isFinite(Number(tracker.min))) {
    newValue = Math.max(newValue, Number(tracker.min));
  }
  if (tracker?.isMaximumEnforced && Number.isFinite(Number(tracker.max))) {
    newValue = Math.min(newValue, Number(tracker.max));
  }
  return newValue;
}

function makeTrackerRecord(obj, path) {
  return {
    name: trackerDisplayName(obj, path),
    path,
    value: toNumber(obj.value, 0),
    max: toNumber(obj.max, 0),
    min: toNumber(obj.min, 0),
    tracker: obj
  };
}

function deDuplicateTrackers(trackers) {
  const seenPaths = new Set();
  const seenNameValues = new Set();
  const out = [];

  for (const tracker of trackers) {
    const pathKey = normalise(tracker.path);
    const nameValueKey = `${normalise(tracker.name)}|${tracker.value}|${tracker.max}`;

    if (seenPaths.has(pathKey)) continue;
    if (seenNameValues.has(nameValueKey)) continue;

    seenPaths.add(pathKey);
    seenNameValues.add(nameValueKey);
    out.push(tracker);
  }

  return out;
}

function sortTrackers(trackers) {
  return trackers.sort((a, b) => {
    const score = trackerSortScore(b) - trackerSortScore(a);
    if (score !== 0) return score;
    return a.name.localeCompare(b.name);
  });
}

function collectCustomResourceTrackers(actor) {
  const root = actor.system?.additionalresources?.tracker;
  const found = [];

  if (!root || typeof root !== "object") return found;

  function visit(obj, path) {
    if (!obj || typeof obj !== "object") return;

    if (isLikelyTracker(obj)) {
      found.push(makeTrackerRecord(obj, path));
    }

    for (const [key, value] of Object.entries(obj)) {
      if (!value || typeof value !== "object") continue;
      visit(value, path ? `${path}.${key}` : key);
    }
  }

  visit(root, "additionalresources.tracker");
  return sortTrackers(deDuplicateTrackers(found));
}

function collectBroadResourceTrackers(actor) {
  const found = [];

  function visit(obj, path) {
    if (!obj || typeof obj !== "object") return;

    if (isLikelyTracker(obj)) {
      const record = makeTrackerRecord(obj, path);
      if (CONFIG.includePrimaryTrackers || !isPrimaryTracker(record.name, record.path)) {
        found.push(record);
      }
    }

    for (const [key, value] of Object.entries(obj)) {
      if (!value || typeof value !== "object") continue;
      visit(value, path ? `${path}.${key}` : key);
    }
  }

  visit(actor.system, "");
  return sortTrackers(deDuplicateTrackers(found));
}

function collectResourceTrackers(actor) {
  const custom = collectCustomResourceTrackers(actor);

  if (custom.length) {
    log("Using custom additional resource trackers:", custom);
    return custom;
  }

  if (!CONFIG.fallbackBroadTrackerSearch) return [];

  const broad = collectBroadResourceTrackers(actor);
  log("Using broad fallback trackers:", broad);
  return broad;
}

function collectNamedObjects(root, basePath, out = []) {
  if (!root || typeof root !== "object") return out;

  for (const [key, value] of Object.entries(root)) {
    if (!value || typeof value !== "object") continue;

    const path = basePath ? `${basePath}.${key}` : key;

    if (value.name) {
      out.push({ name: value.name, path, object: value });
    }

    collectNamedObjects(value, path, out);
  }

  return out;
}

function collectRangedAttacks(actor) {
  const attacks = collectNamedObjects(actor.system.ranged, "ranged");
  attacks.sort((a, b) => a.name.localeCompare(b.name));
  return attacks;
}

function findIndexByName(items, wantedName, getName) {
  const wanted = normalise(wantedName);
  if (!wanted) return "";

  const exactIndex = items.findIndex(item => normalise(getName(item)) === wanted);
  if (exactIndex >= 0) return exactIndex;

  const containsIndex = items.findIndex(item => normalise(getName(item)).includes(wanted));
  if (containsIndex >= 0) return containsIndex;

  return "";
}

function getWeaponRof(weapon) {
  const rofText = weapon?.object?.rof ?? weapon?.object?.rclrof ?? weapon?.rof ?? "";
  const rof = parseInt(rofText);
  return Number.isFinite(rof) && rof > 0 ? rof : 0;
}

function resolveSpendAmount(rawValue, weapon) {
  if (typeof rawValue === "number") return rawValue;

  const text = normalise(rawValue);
  if (text === "rof" || text === "auto") {
    const rof = getWeaponRof(weapon);
    return rof > 0 ? rof : CONFIG.defaultSpend;
  }

  const numeric = Number(rawValue);
  return Number.isFinite(numeric) ? numeric : CONFIG.defaultSpend;
}

function calculateLowWarningAt(rawValue, weapon, spendAmount) {
  const raw = Number(rawValue);
  if (Number.isFinite(raw) && raw > 0) return raw;

  const rof = getWeaponRof(weapon);
  if (rof > 0) return rof;

  if (spendAmount > 0) return spendAmount;
  return 1;
}

function calculateReloadAmount(rawValue, ammoTracker, workingAmmo) {
  if (String(rawValue).toLowerCase() === "to-full") {
    return Math.max(ammoTracker.max - workingAmmo, 0);
  }

  const amount = Number(rawValue);
  return Number.isFinite(amount) && amount > 0 ? amount : 0;
}

function getAttackTiming(rawTiming) {
  const t = normalise(rawTiming || CONFIG.attackTiming || "after-spend");
  return t === "before-spend" ? "before-spend" : "after-spend";
}

async function updateTracker(actor, tracker, newValue) {
  const value = clampTrackerValue(tracker.tracker, newValue);

  if (actor.internalUpdate) {
    await actor.internalUpdate({ [`system.${tracker.path}.value`]: value });
  } else {
    await actor.update({ [`system.${tracker.path}.value`]: value });
  }

  return value;
}

function quoteForOtf(value) {
  return String(value ?? "").replace(/\\/g, "\\\\").replace(/"/g, '\\"');
}

function getLastRollForActorOrToken(actor, token) {
  if (!globalThis.GURPS?.lastTargetedRolls) return null;

  return (
    GURPS.lastTargetedRolls[token?.id] ??
    GURPS.lastTargetedRolls[token?.document?.id] ??
    GURPS.lastTargetedRolls[actor?.id] ??
    null
  );
}

function getLatestChatMessageId() {
  const messages = Array.from(game.messages ?? []);
  return messages.length ? messages[messages.length - 1].id : null;
}

function chatMessageChanged(beforeId) {
  const afterId = getLatestChatMessageId();
  return !!afterId && afterId !== beforeId;
}

function lastRollChanged(beforeRoll, afterRoll) {
  return !!afterRoll && afterRoll !== beforeRoll;
}

async function rollSelectedRangedAttack(actor, weapon) {
  if (!weapon) {
    ui.notifications.warn("No ranged weapon selected.");
    return false;
  }

  if (!globalThis.GURPS?.executeOTF) {
    ui.notifications.warn("GGA OtF execution was not found.  Ammo was changed, but no attack was rolled.");
    return false;
  }

  const event = {
    shiftKey: false,
    ctrlKey: false,
    altKey: false,
    metaKey: false,
    data: {}
  };

  const otf = `[R:"${quoteForOtf(weapon.name)}"]`;

  log("Rolling ranged attack via OtF:", otf);

  GURPS.SetLastActor?.(actor);

  const result = await GURPS.executeOTF(otf, false, event, actor);

  log("Attack roll result:", result);
  return result;
}

class AmmoAttackCancelled extends Error {
  constructor(message = "Ammo attack cancelled.") {
    super(message);
    this.name = "AmmoAttackCancelled";
  }
}

async function chooseInsufficientAmmoAction({ requestedShots, availableAmmo, trackerName, weaponName }) {
  const safeAvailable = Math.max(Number(availableAmmo) || 0, 0);

  const content = `
    <div>
      <h3 style="margin-top: 0; color: #b00020;">⚠ Not enough ammo</h3>
      <p>
        <strong>Weapon:</strong> ${escapeHtml(weaponName)}<br>
        <strong>Tracker:</strong> ${escapeHtml(trackerName)}<br>
        <strong>Shots selected:</strong> ${requestedShots}<br>
        <strong>Ammo available:</strong> ${safeAvailable}
      </p>
      <p>Choose how to proceed before the attack roll is made.</p>
      <ul>
        ${
          safeAvailable > 0
            ? `<li><strong>Fire available ammo only</strong> changes the attack to ${safeAvailable} shot${safeAvailable === 1 ? "" : "s"}.</li>`
            : ""
        }
        <li><strong>Fire selected shots anyway</strong> keeps the attack at ${requestedShots} shots and posts an insufficient-ammo warning.</li>
        <li><strong>Cancel attack</strong> stops the attack and spends no ammo.</li>
      </ul>
    </div>
  `;

  return await new Promise(resolve => {
    let resolved = false;

    const done = value => {
      if (resolved) return;
      resolved = true;
      resolve(value);
    };

    const buttons = {};

    if (safeAvailable > 0) {
      buttons.available = {
        icon: '<i class="fas fa-bullseye"></i>',
        label: `Fire available ammo only (${safeAvailable})`,
        callback: () => done("available")
      };
    }

    buttons.anyway = {
      icon: '<i class="fas fa-exclamation-triangle"></i>',
      label: `Fire selected shots anyway (${requestedShots})`,
      callback: () => done("anyway")
    };

    buttons.cancel = {
      icon: '<i class="fas fa-times"></i>',
      label: "Cancel attack",
      callback: () => done("cancel")
    };

    new Dialog({
      title: "Not Enough Ammo",
      content,
      buttons,
      default: safeAvailable > 0 ? "available" : "cancel",
      close: () => done("cancel")
    }, {
      width: 560
    }).render(true);
  });
}

async function postInsufficientAmmoChat({
  actor,
  weaponName,
  trackerName,
  requestedShots,
  availableAmmo,
  spent,
  actionTaken,
  privateMessage
}) {
  const actionText = {
    available: "Fired available ammo only.",
    anyway: "Attack was rolled despite insufficient ammo.",
    cancel: "Attack cancelled."
  }[actionTaken] ?? "Insufficient ammo detected.";

  const content = `
    <h3 style="color: #b00020;">⚠ Insufficient Ammo</h3>
    <p>
      <strong>Actor:</strong> ${escapeHtml(actor.name)}<br>
      <strong>Weapon:</strong> ${escapeHtml(weaponName || "Generic attack")}<br>
      <strong>Tracker:</strong> ${escapeHtml(trackerName)}<br>
      <strong>Shots requested:</strong> ${requestedShots}<br>
      <strong>Ammo available before attack:</strong> ${availableAmmo}<br>
      <strong>Ammo spent:</strong> ${spent}<br>
      <strong>Result:</strong> ${escapeHtml(actionText)}
    </p>
    ${
      actionTaken === "anyway"
        ? `<p style="border: 2px solid #aa0000; border-radius: 5px; padding: 0.5em;">
             <strong>GM note:</strong> The attack was rolled for more shots than were available.  Review the attack manually if needed.
           </p>`
        : ""
    }
  `;

  const messageData = {
    user: game.user.id,
    speaker: ChatMessage.getSpeaker({ actor }),
    content
  };

  if (privateMessage) {
    messageData.whisper = ChatMessage.getWhisperRecipients("GM").map(user => user.id);
  }

  await ChatMessage.create(messageData);
}

async function rollAttackAndCaptureShots(actor, token, weapon, ammoContext) {
  if (!weapon) {
    ui.notifications.warn("No ranged weapon selected.");
    return { rolled: false, shots: 0, cancelled: true };
  }

  if (!globalThis.GURPS?.executeOTF) {
    ui.notifications.warn("GGA OtF execution was not found.");
    return { rolled: false, shots: 0, cancelled: true };
  }

  const dialogApi = foundry?.applications?.api?.DialogV2;

  if (!dialogApi?.wait) {
    ui.notifications.warn("Foundry DialogV2.wait was not found.  Cannot capture RoF shots safely.");
    return { rolled: false, shots: 0, cancelled: true };
  }

  const rofTitle = game.i18n.localize("GURPS.combat.rof.numberOfShotsTitle");
  const originalWait = dialogApi.wait.bind(dialogApi);

  let capturedShots = null;
  let requestedShots = null;
  let insufficientAction = null;
  let insufficientWasHandled = false;

  dialogApi.wait = async function patchedDialogWait(options, ...args) {
    const result = await originalWait(options, ...args);
    const title = options?.window?.title ?? options?.title ?? "";

    log("DialogV2.wait observed:", { title, result });

    if (title === rofTitle) {
      const n = Number.parseInt(result);

      if (Number.isFinite(n) && n > 0) {
        requestedShots = n;

        if (!ammoContext.allowNegative && n > ammoContext.availableAmmo) {
          insufficientWasHandled = true;

          const decision = await chooseInsufficientAmmoAction({
            requestedShots: n,
            availableAmmo: ammoContext.availableAmmo,
            trackerName: ammoContext.trackerName,
            weaponName: weapon.name
          });

          insufficientAction = decision;

          if (decision === "cancel") {
            throw new AmmoAttackCancelled();
          }

          if (decision === "available") {
            capturedShots = Math.max(ammoContext.availableAmmo, 0);
            return String(capturedShots);
          }

          if (decision === "anyway") {
            capturedShots = n;
            return result;
          }
        }

        capturedShots = n;
      }
    }

    return result;
  };

  const beforeRoll = getLastRollForActorOrToken(actor, token);
  const beforeMessageId = getLatestChatMessageId();

  try {
    const otf = `[R:"${quoteForOtf(weapon.name)}"]`;

    GURPS.SetLastActor?.(actor);

    await GURPS.executeOTF(otf, false, {
      shiftKey: false,
      ctrlKey: false,
      altKey: false,
      metaKey: false,
      data: {}
    }, actor);

  } catch (err) {
    if (err instanceof AmmoAttackCancelled) {
      return {
        rolled: false,
        shots: 0,
        cancelled: true,
        requestedShots,
        insufficientAction: "cancel",
        insufficientWasHandled: true
      };
    }

    throw err;

  } finally {
    dialogApi.wait = originalWait;
  }

  const afterRoll = getLastRollForActorOrToken(actor, token);
  const rollChanged = lastRollChanged(beforeRoll, afterRoll);
  const messageChanged = chatMessageChanged(beforeMessageId);
  const rolled = rollChanged || messageChanged;

  log("Fire-first roll detection:", {
    capturedShots,
    requestedShots,
    insufficientAction,
    insufficientWasHandled,
    rollChanged,
    messageChanged,
    rolled
  });

  if (!rolled) {
    return {
      rolled: false,
      shots: 0,
      cancelled: true,
      requestedShots,
      insufficientAction,
      insufficientWasHandled
    };
  }

  const fallbackShots = getWeaponRof(weapon) > 1 ? getWeaponRof(weapon) : 1;

  return {
    rolled: true,
    shots: capturedShots ?? fallbackShots,
    requestedShots: requestedShots ?? capturedShots ?? fallbackShots,
    cancelled: false,
    roll: afterRoll,
    insufficientAction,
    insufficientWasHandled
  };
}

function lowAmmoWarningHtml(warning) {
  if (!warning) return "";

  return `
    <div style="
      border: 2px solid #aa0000;
      border-radius: 5px;
      padding: 0.55em;
      margin: 0.5em 0;
      font-size: 1.05em;
      font-weight: bold;
      background: rgba(170, 0, 0, 0.08);
    ">
      <span style="color: #b00020;">⚠ LOW AMMO</span><br>
      <span style="font-weight: normal;">${escapeHtml(warning)}</span>
    </div>
  `;
}

async function postSummary({
  actor,
  weaponName,
  weaponRof,
  ammoTrackerName,
  beforeAmmo,
  afterAmmo,
  spent,
  attackTiming,
  capturedShots,
  reloadMode,
  reloadAmount,
  actualReloadAmount,
  spareTrackerName,
  beforeSpare,
  afterSpare,
  lowWarningAt,
  warning,
  rolledAttack,
  privateMessage
}) {
  const reloadHtml = reloadMode === "none" ? "" : `
    <p>
      <strong>Reload mode:</strong> ${escapeHtml(reloadMode)}<br>
      <strong>Reload requested:</strong> ${reloadAmount}<br>
      <strong>Reload applied:</strong> ${actualReloadAmount}<br>
      ${
        spareTrackerName
          ? `<strong>Spare tracker:</strong> ${escapeHtml(spareTrackerName)}<br>
             <strong>Spare:</strong> ${beforeSpare} → ${afterSpare}`
          : ""
      }
    </p>
  `;

  const fireFirstHtml = attackTiming === "before-spend" && rolledAttack
    ? `<br><strong>Captured shots:</strong> ${capturedShots ?? "None"}`
    : "";

  const content = `
    <h3>${escapeHtml(titleText())}</h3>
    <p>
      <strong>Actor:</strong> ${escapeHtml(actor.name)}<br>
      <strong>Weapon:</strong> ${escapeHtml(weaponName || "Generic spend")}${weaponRof ? `, RoF ${weaponRof}` : ""}<br>
      <strong>Tracker:</strong> ${escapeHtml(ammoTrackerName)}<br>
      <strong>Spent:</strong> ${spent}<br>
      <strong>Ammo:</strong> ${beforeAmmo} → ${afterAmmo}<br>
      <strong>Attack roll:</strong> ${rolledAttack ? "Requested" : "No"}<br>
      <strong>Attack timing:</strong> ${escapeHtml(attackTiming)}
      ${fireFirstHtml}
    </p>
    ${reloadHtml}
    ${lowAmmoWarningHtml(warning)}
    <p><em>Low warning threshold: ${lowWarningAt}</em></p>
  `;

  const messageData = {
    user: game.user.id,
    speaker: ChatMessage.getSpeaker({ actor }),
    content
  };

  if (privateMessage) {
    messageData.whisper = ChatMessage.getWhisperRecipients("GM").map(user => user.id);
  }

  await ChatMessage.create(messageData);
}

// ==================================================
// DETECT DATA
// ==================================================

const trackers = collectResourceTrackers(actor);
const rangedAttacks = collectRangedAttacks(actor);

log("Resource trackers:", trackers);
log("Ranged attacks:", rangedAttacks);

if (!trackers.length) {
  ui.notifications.warn("No resource trackers found on the selected actor.");
  return;
}

const preWeaponIndex = PRECONFIG.enabled
  ? findIndexByName(rangedAttacks, PRECONFIG.weaponName, item => item.name)
  : "";

const preAmmoIndex = PRECONFIG.enabled
  ? findIndexByName(trackers, PRECONFIG.ammoTrackerName, item => item.name)
  : "";

const preSpareIndex = PRECONFIG.enabled
  ? findIndexByName(trackers, PRECONFIG.spareTrackerName, item => item.name)
  : "";

const preWeapon = preWeaponIndex === "" ? null : rangedAttacks[preWeaponIndex];
const preAmmo = preAmmoIndex === "" ? null : trackers[preAmmoIndex];

const initialSpend = PRECONFIG.enabled
  ? resolveSpendAmount(PRECONFIG.defaultSpend, preWeapon)
  : CONFIG.defaultSpend;

const initialReloadMode = PRECONFIG.enabled
  ? PRECONFIG.defaultReloadMode
  : "none";

const initialReloadAmount = PRECONFIG.enabled && preAmmo
  ? (
      String(PRECONFIG.defaultReloadAmount).toLowerCase() === "to-full"
        ? Math.max(preAmmo.max - Math.max(preAmmo.value - initialSpend, 0), 0)
        : toNumber(PRECONFIG.defaultReloadAmount, CONFIG.defaultReloadAmount)
    )
  : CONFIG.defaultReloadAmount;

const initialLowWarning = PRECONFIG.enabled ? PRECONFIG.lowWarningAt : CONFIG.defaultLowWarningAt;

const initialAttackTiming = PRECONFIG.enabled && PRECONFIG.attackTiming
  ? PRECONFIG.attackTiming
  : CONFIG.attackTiming;

// ==================================================
// CORE APPLY LOGIC
// ==================================================

async function performAmmoChange(values) {
  const {
    weaponIndexRaw,
    ammoIndexRaw,
    spareIndexRaw,
    spendAmountRaw,
    reloadAmountRaw,
    lowWarningRaw,
    reloadMode,
    allowNegative,
    privateMessage,
    rollAttack,
    attackTimingRaw
  } = values;

  const ammoIndex = Number.parseInt(ammoIndexRaw);
  const spareIndex = spareIndexRaw === "" ? null : Number.parseInt(spareIndexRaw);
  const weaponIndex = weaponIndexRaw === "" ? null : Number.parseInt(weaponIndexRaw);

  if (Number.isNaN(ammoIndex) || !trackers[ammoIndex]) {
    ui.notifications.warn("Choose a valid ammo tracker.");
    return false;
  }

  const weapon = weaponIndex === null ? null : rangedAttacks[weaponIndex];
  const ammoTracker = trackers[ammoIndex];
  const spareTracker = spareIndex === null ? null : trackers[spareIndex];

  let spendAmount = resolveSpendAmount(spendAmountRaw, weapon);

  if (Number.isNaN(spendAmount) || spendAmount < 0) {
    ui.notifications.warn("Spend amount must be zero or greater.");
    return false;
  }

  const attackTiming = getAttackTiming(attackTimingRaw);

  if (rollAttack && !weapon) {
    ui.notifications.warn("Choose a ranged weapon before rolling an attack.");
    return false;
  }

  if (reloadMode === "transfer" && !spareTracker) {
    ui.notifications.warn("Transfer reload requires a spare tracker.");
    return false;
  }

  if (spareTracker && spareTracker.path === ammoTracker.path) {
    ui.notifications.warn("Spare tracker must be different from the ammo tracker.");
    return false;
  }

  const beforeAmmo = ammoTracker.value;
  const beforeSpare = spareTracker ? spareTracker.value : null;

  let capturedShots = null;
  let insufficientAttackInfo = null;

  if (rollAttack && attackTiming === "before-spend") {
    const rof = getWeaponRof(weapon);

    // RoF 1 weapons may not trigger GGA's number-of-shots prompt, so pre-check them.
    if (!allowNegative && rof <= 1 && beforeAmmo < 1) {
      await postInsufficientAmmoChat({
        actor,
        weaponName: weapon?.name ?? "",
        trackerName: ammoTracker.name,
        requestedShots: 1,
        availableAmmo: beforeAmmo,
        spent: 0,
        actionTaken: "cancel",
        privateMessage
      });

      ui.notifications.warn("Not enough ammo in the selected tracker.");
      return false;
    }

    const attackResult = await rollAttackAndCaptureShots(actor, token, weapon, {
      availableAmmo: beforeAmmo,
      trackerName: ammoTracker.name,
      allowNegative
    });

    if (!attackResult.rolled) {
      if (attackResult.insufficientWasHandled && attackResult.insufficientAction === "cancel") {
        await postInsufficientAmmoChat({
          actor,
          weaponName: weapon?.name ?? "",
          trackerName: ammoTracker.name,
          requestedShots: attackResult.requestedShots ?? "Unknown",
          availableAmmo: beforeAmmo,
          spent: 0,
          actionTaken: "cancel",
          privateMessage
        });
      }

      ui.notifications.warn("Attack was not rolled.  Ammo was not spent.");
      return false;
    }

    capturedShots = attackResult.shots;
    spendAmount = attackResult.shots;

    if (attackResult.insufficientWasHandled) {
      insufficientAttackInfo = {
        requestedShots: attackResult.requestedShots,
        availableAmmo: beforeAmmo,
        spent: attackResult.shots,
        actionTaken: attackResult.insufficientAction
      };
    }
  }

  // Normal spend-first or non-attack spend safety check.
  if (!(rollAttack && attackTiming === "before-spend") && !allowNegative && beforeAmmo < spendAmount) {
    if (rollAttack) {
      await postInsufficientAmmoChat({
        actor,
        weaponName: weapon?.name ?? "",
        trackerName: ammoTracker.name,
        requestedShots: spendAmount,
        availableAmmo: beforeAmmo,
        spent: 0,
        actionTaken: "cancel",
        privateMessage
      });
    }

    ui.notifications.warn("Not enough ammo in the selected tracker.");
    return false;
  }

  const lowWarningAt = calculateLowWarningAt(lowWarningRaw, weapon, spendAmount);

  let workingAmmo = beforeAmmo - spendAmount;

  if (!allowNegative && workingAmmo < 0) {
    // This can still happen if the user chose "Fire selected shots anyway".
    workingAmmo = 0;
  }

  const reloadAmount = calculateReloadAmount(reloadAmountRaw, ammoTracker, workingAmmo);

  let workingSpare = beforeSpare;
  let actualReloadAmount = 0;

  if (reloadMode === "add") {
    actualReloadAmount = reloadAmount;
    workingAmmo += reloadAmount;
  }

  if (reloadMode === "set-max") {
    actualReloadAmount = Math.max(ammoTracker.max - workingAmmo, 0);
    workingAmmo = ammoTracker.max;
  }

  if (reloadMode === "transfer") {
    actualReloadAmount = Math.min(reloadAmount, workingSpare);
    workingAmmo += actualReloadAmount;
    workingSpare -= actualReloadAmount;

    if (actualReloadAmount < reloadAmount) {
      ui.notifications.warn(`Only ${actualReloadAmount} available in spare tracker.`);
    }
  }

  if (!allowNegative && workingAmmo < 0) workingAmmo = 0;

  const afterAmmo = await updateTracker(actor, ammoTracker, workingAmmo);
  let afterSpare = null;

  if (reloadMode === "transfer" && spareTracker) {
    afterSpare = await updateTracker(actor, spareTracker, workingSpare);
  }

  let warning = "";

  if (lowWarningAt > 0 && afterAmmo <= lowWarningAt) {
    warning = `${ammoTracker.name} is at ${afterAmmo}, which is at or below the warning threshold.`;
  }

  await postSummary({
    actor,
    weaponName: weapon?.name ?? "",
    weaponRof: getWeaponRof(weapon),
    ammoTrackerName: ammoTracker.name,
    beforeAmmo,
    afterAmmo,
    spent: spendAmount,
    attackTiming,
    capturedShots,
    reloadMode,
    reloadAmount,
    actualReloadAmount,
    spareTrackerName: spareTracker?.name ?? "",
    beforeSpare,
    afterSpare,
    lowWarningAt,
    warning,
    rolledAttack: rollAttack,
    privateMessage
  });

  if (insufficientAttackInfo) {
    await postInsufficientAmmoChat({
      actor,
      weaponName: weapon?.name ?? "",
      trackerName: ammoTracker.name,
      requestedShots: insufficientAttackInfo.requestedShots,
      availableAmmo: insufficientAttackInfo.availableAmmo,
      spent: insufficientAttackInfo.spent,
      actionTaken: insufficientAttackInfo.actionTaken,
      privateMessage
    });
  }

  if (rollAttack && attackTiming === "after-spend") {
    await rollSelectedRangedAttack(actor, weapon);
  }

  ui.notifications.info(`${titleText()} complete.`);
  return true;
}

// ==================================================
// DIALOGUE
// ==================================================

const content = `
<form>
  <div style="display: grid; grid-template-columns: 210px 1fr; gap: 6px; align-items: center;">
    <label for="weapon-index">Ranged weapon</label>
    <select id="weapon-index">
      ${optionList(rangedAttacks, attackOptionText, true, "Generic / no weapon", preWeaponIndex)}
    </select>

    <label for="ammo-index">Ammo tracker</label>
    <select id="ammo-index">
      ${optionList(trackers, trackerOptionText, false, "None", preAmmoIndex === "" ? 0 : preAmmoIndex)}
    </select>

    <label for="spend-amount">Spend amount</label>
    <input id="spend-amount" type="number" value="${initialSpend}" min="0" />

    <label for="low-warning-at">Low warning at</label>
    <input id="low-warning-at" type="number" value="${initialLowWarning}" min="0" />

    <label for="reload-mode">Reload mode</label>
    <select id="reload-mode">
      <option value="none" ${initialReloadMode === "none" ? "selected" : ""}>No reload</option>
      <option value="add" ${initialReloadMode === "add" ? "selected" : ""}>Add reload amount to ammo tracker</option>
      <option value="set-max" ${initialReloadMode === "set-max" ? "selected" : ""}>Set ammo tracker to max</option>
      <option value="transfer" ${initialReloadMode === "transfer" ? "selected" : ""}>Transfer reload amount from spare tracker</option>
    </select>

    <label for="reload-amount">Reload amount</label>
    <input id="reload-amount" type="number" value="${initialReloadAmount}" min="0" />

    <label for="spare-index">Spare tracker</label>
    <select id="spare-index">
      ${optionList(trackers, trackerOptionText, true, "None", preSpareIndex)}
    </select>

    <label for="roll-attack">Roll selected ranged attack</label>
    <input id="roll-attack" type="checkbox" ${PRECONFIG.enabled && PRECONFIG.rollAttack ? "checked" : ""} />

    <label for="attack-timing">Attack timing</label>
    <select id="attack-timing">
      <option value="after-spend" ${initialAttackTiming === "after-spend" ? "selected" : ""}>Spend first, then roll attack</option>
      <option value="before-spend" ${initialAttackTiming === "before-spend" ? "selected" : ""}>Roll attack first, then spend captured shots</option>
    </select>

    <label for="allow-negative">Allow negative ammo</label>
    <input id="allow-negative" type="checkbox" ${PRECONFIG.enabled && PRECONFIG.allowNegative ? "checked" : ""} />

    <label for="private-message">Private / GM whisper</label>
    <input id="private-message" type="checkbox" ${PRECONFIG.enabled && PRECONFIG.privateMessage ? "checked" : ""} />
  </div>

  <p style="margin-top: 8px; font-size: 0.9em;">
    The selected resource tracker is what gets changed.  Ranged weapon is used for labelling unless attack rolling is enabled.
    A low-warning value of <strong>0</strong> means automatic: weapon RoF, then spend amount, then 1.
    <br>
    <strong>Advanced:</strong> “Roll attack first” tries to capture the actual GGA RoF shots selected before spending ammo.
  </p>
</form>
`;

function applyDialogBehaviour(html) {
  const root = getFormElement(html);

  const weaponIndex = root.querySelector("#weapon-index");
  const spendAmount = root.querySelector("#spend-amount");
  const lowWarningAt = root.querySelector("#low-warning-at");
  const rollAttack = root.querySelector("#roll-attack");
  const attackTiming = root.querySelector("#attack-timing");
  const reloadMode = root.querySelector("#reload-mode");
  const reloadAmount = root.querySelector("#reload-amount");
  const spareIndex = root.querySelector("#spare-index");

  const sync = () => {
    const hasWeapon = weaponIndex && weaponIndex.value !== "";

    if (rollAttack) {
      rollAttack.disabled = !hasWeapon;
      if (!hasWeapon) rollAttack.checked = false;
    }

    if (attackTiming) {
      attackTiming.disabled = !hasWeapon || !rollAttack?.checked;
    }

    const selectedWeapon = hasWeapon ? rangedAttacks[Number.parseInt(weaponIndex.value)] : null;

    if (PRECONFIG.enabled && (PRECONFIG.defaultSpend === "rof" || PRECONFIG.defaultSpend === "auto")) {
      const resolvedSpend = resolveSpendAmount(PRECONFIG.defaultSpend, selectedWeapon);
      if (spendAmount && Number(spendAmount.value) !== resolvedSpend) {
        spendAmount.value = resolvedSpend;
      }
    }

    if (lowWarningAt && Number(lowWarningAt.value) === 0) {
      lowWarningAt.title = `Automatic threshold: ${calculateLowWarningAt(0, selectedWeapon, Number(spendAmount?.value ?? 1))}`;
    }

    const mode = reloadMode?.value ?? "none";

    if (reloadAmount) {
      reloadAmount.disabled = mode === "none" || mode === "set-max";
    }

    if (spareIndex) {
      spareIndex.disabled = mode !== "transfer";
      if (mode !== "transfer") spareIndex.value = "";
    }
  };

  weaponIndex?.addEventListener("change", sync);
  rollAttack?.addEventListener("change", sync);
  reloadMode?.addEventListener("change", sync);
  spendAmount?.addEventListener("change", sync);
  sync();
}

async function applyAmmoChangeFromDialog(html) {
  try {
    await performAmmoChange({
      weaponIndexRaw: fieldValue(html, "#weapon-index", ""),
      ammoIndexRaw: fieldValue(html, "#ammo-index", ""),
      spareIndexRaw: fieldValue(html, "#spare-index", ""),
      spendAmountRaw: Number.parseInt(fieldValue(html, "#spend-amount", "0")),
      reloadAmountRaw: Number.parseInt(fieldValue(html, "#reload-amount", "0")),
      lowWarningRaw: Number.parseInt(fieldValue(html, "#low-warning-at", "0")),
      reloadMode: fieldValue(html, "#reload-mode", "none"),
      allowNegative: fieldChecked(html, "#allow-negative"),
      privateMessage: fieldChecked(html, "#private-message"),
      rollAttack: fieldChecked(html, "#roll-attack"),
      attackTimingRaw: fieldValue(html, "#attack-timing", CONFIG.attackTiming)
    });
  } catch (err) {
    console.error(`${titleText()} failed:`, err);
    ui.notifications.error(`${titleText()} failed. Check the console for details.`);
  }
}

function renderDialog() {
  new Dialog({
    title: titleText(),
    content,
    buttons: {
      apply: {
        label: "Apply",
        callback: html => applyAmmoChangeFromDialog(html)
      },
      cancel: {
        label: "Cancel"
      }
    },
    default: "apply",
    render: html => applyDialogBehaviour(html)
  }, {
    width: 650
  }).render(true);
}

// ==================================================
// START
// ==================================================

async function runPreconfiguredSilent() {
  if (preAmmoIndex === "") {
    ui.notifications.warn(`Configured ammo tracker "${PRECONFIG.ammoTrackerName}" was not found.  Opening dialogue instead.`);
    renderDialog();
    return;
  }

  if (PRECONFIG.rollAttack && preWeaponIndex === "") {
    ui.notifications.warn(`Configured weapon "${PRECONFIG.weaponName}" was not found.  Opening dialogue instead.`);
    renderDialog();
    return;
  }

  if (PRECONFIG.defaultReloadMode === "transfer" && preSpareIndex === "") {
    ui.notifications.warn(`Configured spare tracker "${PRECONFIG.spareTrackerName}" was not found.  Opening dialogue instead.`);
    renderDialog();
    return;
  }

  try {
    await performAmmoChange({
      weaponIndexRaw: preWeaponIndex,
      ammoIndexRaw: preAmmoIndex,
      spareIndexRaw: preSpareIndex,
      spendAmountRaw: PRECONFIG.defaultSpend,
      reloadAmountRaw: PRECONFIG.defaultReloadAmount,
      lowWarningRaw: PRECONFIG.lowWarningAt,
      reloadMode: PRECONFIG.defaultReloadMode,
      allowNegative: PRECONFIG.allowNegative,
      privateMessage: PRECONFIG.privateMessage,
      rollAttack: PRECONFIG.rollAttack,
      attackTimingRaw: PRECONFIG.attackTiming || CONFIG.attackTiming
    });
  } catch (err) {
    console.error(`${titleText()} failed:`, err);
    ui.notifications.error(`${titleText()} failed. Check the console for details.`);
  }
}

if (PRECONFIG.enabled && !PRECONFIG.showDialog) {
  await runPreconfiguredSilent();
} else {
  renderDialog();
}

```

## Alternate Form
Type: Script

Contributor: LordHelmet (Discord)

Description: Replaces a selected Token completely with a different Token, from different Actors, while playing an animation. Suitable for characters with Alternate Form, such as werewolves or superheroes who transform from Normals to Supers (such as DC's Shazam).

```js
const {x,y} = token.document;

// in the quotes the path for the animation to be played, easy to get via Sequencer Database
// const file = "modules/jb2a_patreon/Library/Generic/Particles/ParticlesSwirl01_01_Regular_Blue_400x400.webm";

// in the quotes the ID of the actor that should be there at the end of the transformation.
// get it in the console via "game.actors.getName('name of the actor').id
const tokenData = await game.actors.get("ID of the actor").getTokenDocument({x,y});

await new Sequence()
    .effect()
        .file("path for the first animation")
        .atLocation(token)
        .scale(0.3, 0.3)
        .playbackRate(2)
        .waitUntilFinished(-1000)
    .effect()
        .file("path for the second animation")
        .atLocation(token)
        .scale(0.6, 0.6)
        .scaleIn(0.2, 2000)
        .randomRotation()
        .fadeIn(2000)
        .scaleOut(3, 1500, { ease: "easeInExpo", delay: -400})
        .fadeOut(1500)
    .wait(2000)
    
    .thenDo(async function(){
        await canvas.scene.createEmbeddedDocuments("Token", [tokenData]);
        token.document.delete();
    })

    .play()
```

## Bad Footing Active Effect

Type: Script

Contributor: devakm (based heavily on Nick's example above)

Notes: Foundry V12+ and GGA 17.17+

Description:

You can run this script on one or more selected tokens, or trigger it automatically using Monk's Active Tile Triggers when a player enters difficult terrain. A typical MATT config might look like this, where StatusBadFooting is the name of the macro:

![image](https://github.com/user-attachments/assets/f6b53641-8eeb-4c54-a1b6-6c35dbdfab72)

The script applies an Active Effect with two effects: one with tag #hit so it applies -2 to attack rolls and one with tag #defense so it applies a penalty of -1 to defense rolls. Feel free to adjust these numbers for even worse footing scenarios.

```js
/* Usage: /:StatusBadFooting 
*/
// setup: 
let effectName ='BadFooting'; //   effect name, i.e. [M:BadFooting]
let effectDescription = 'Bad Footing'; // Text description of the effect
let effectPenalty = -2;
let secondaryEffectPenalty = -1;

let tokens = canvas.tokens.controlled

// If any tokens are selected ...
if (tokens && tokens.length > 0) {
    // create a new effect
    let effect = {
        icon: `systems/gurps/icons/statuses/BAD${effectPenalty}.webp`,
        id: 'badfooting',
        label: `${effectName}`,
        changes: [
            {
                key: 'system.conditions.self.modifiers',
                value: `${effectPenalty} ${effectDescription} #hit`,
                mode: CONST.ACTIVE_EFFECT_MODES.ADD,
            },
            {
                key: 'system.conditions.self.modifiers',
                value: `${secondaryEffectPenalty} ${effectDescription} #defense`,
                mode: CONST.ACTIVE_EFFECT_MODES.ADD,
            },
        ],
        duration: {
            // If a non-zero duration, show the icon on the token.
            rounds: Number.MAX_VALUE
        },
    }

    // toggle the effect for all selected tokens
    for (let t of tokens) {
        const existing = t.actor.effects.contents.filter(e => e.name === effect.label)

        if (existing && existing.length) {
        console.log("★ delete effects")
        existing.forEach(async e => t.actor.deleteEmbeddedDocuments('ActiveEffect', [e.id]))
        } else { 
        console.log("✪ create effects")
        t.actor.createEmbeddedDocuments('ActiveEffect', [effect])
        }
    }

} else {
    console.log("No tokens selected");
    ui.notifications.warn("No tokens selected");
}
```

## Clear all Active Effects
Type: Script

Description: Clears all effects on the selected token.

Note: Updated for Foundry v12+.

```js
let effect = async function() {
  const effect = _token.actor.effects.contents;

  for (let i = 0; i < effect.length; i++) {
    console.log("debug", effect[i]);
    let condition = effect[i].name;
    let status = effect[i].disabled;
    let effect_id = effect[i]._id;

    console.log(`condition: [${condition}] status: [${status}] effect_id: [${effect_id}]`)
    if (status === false) {
        await _token.actor.deleteEmbeddedDocuments("ActiveEffect", [effect_id]);
    }
  }
}

effect();
```

## Combat Reset
Type: Script

Contributor: Farmeroz (Discord)

Description: Clean up temporary combat Active Effects after a fight, without deleting long-term effects such as poison, disease, blessings, curses, injuries, etc.

Usage: Select tokens, or leave no tokens selected to default to the current combat. Run the macro, review the dry-run summary, then untick dry run to apply. Selected-token mode removes those tokens from combat without ending the whole encounter. Current-combatant and all-scene modes default to ending the combat encounter when appropriate. Edit the configuration lists at the top of the macro to control which Active Effects are removed or preserved.


```js
/*
Combat Reset / Clean End Combat
Type: Script
For: GURPS Game Aid for Foundry VTT

Purpose:
Clean up temporary combat Active Effects after a fight, without deleting
long-term effects such as poison, disease, blessings, curses, injuries, etc.

Default behaviour:
- Selected tokens: remove temporary effects and remove those tokens from combat.
- Current combatants: remove temporary effects and delete the combat encounter.
- All scene tokens: remove temporary effects and delete the current scene's combat encounter.
- Whisper a summary to the GM.

Public/IP note:
This macro does not encode rules content.  Edit the configuration lists below
to match the effect names used at your own table.
*/

// ==================================================
// USER CONFIGURATION
// ==================================================

const CONFIG = {
  title: "Combat Reset / Clean End Combat",

  exactEffectNames: [
    "Aim",
    "All-Out Attack",
    "All-Out Defense",
    "All-Out Defence",
    "All-Out Dodge",
    "Attack",
    "Change Posture",
    "Concentrate",
    "Committed Attack",
    "Defensive Attack",
    "Do Nothing",
    "Evaluate",
    "Feint",
    "Move",
    "Move and Attack",
    "Ready",
    "Wait",

    // Common temporary combat states.  Keep conservative.
    "Shock",
    "Bad Footing"
  ],

  partialEffectNames: [
    "Shock",
    "Aim",
    "Evaluate"
  ],

  preserveEffectNames: [
    "Poison",
    "Disease",
    "Curse",
    "Blessing",
    "Long-Term Injury",
    "Injury",
    "Wound",
    "Bleeding",
    "Fatigue",
    "Exhaustion"
  ],

  // Set true while troubleshooting.
  debug: false
};

// ==================================================
// PERMISSION CHECK
// ==================================================

if (!game.user.isGM) {
  ui.notifications.warn("Only the GM can run this combat reset macro.");
  return;
}

// ==================================================
// HELPERS
// ==================================================

function log(...args) {
  if (CONFIG.debug) console.log(`${CONFIG.title}:`, ...args);
}

function escapeHtml(value) {
  return String(value ?? "").replace(/[&<>"']/g, ch => ({
    "&": "&amp;",
    "<": "&lt;",
    ">": "&gt;",
    "\"": "&quot;",
    "'": "&#039;"
  }[ch]));
}

function normalise(value) {
  return String(value ?? "").trim().toLowerCase();
}

function getFormElement(html) {
  if (html instanceof HTMLElement) return html;
  if (html?.[0] instanceof HTMLElement) return html[0];
  if (html?.element instanceof HTMLElement) return html.element;
  if (html?.currentTarget instanceof HTMLElement) return html.currentTarget;
  return document;
}

function fieldValue(html, selector, fallback = "") {
  const root = getFormElement(html);
  const element = root.querySelector(selector);
  return element ? element.value : fallback;
}

function fieldChecked(html, selector) {
  const root = getFormElement(html);
  const element = root.querySelector(selector);
  return !!element?.checked;
}

function uniqueTokens(tokens) {
  const seen = new Set();
  const out = [];

  for (const token of tokens) {
    if (!token?.actor) continue;

    const key = token.document?.uuid ?? token.id ?? token.actor.id;
    if (seen.has(key)) continue;

    seen.add(key);
    out.push(token);
  }

  return out;
}

function getEffectName(effect) {
  return effect.name ?? effect.label ?? "";
}

function matchesAnyExact(name, list) {
  const n = normalise(name);
  return list.some(entry => normalise(entry) === n);
}

function matchesAnyPartial(name, list) {
  const n = normalise(name);
  return list.some(entry => {
    const e = normalise(entry);
    return e && n.includes(e);
  });
}

function shouldPreserveEffect(effectName) {
  return matchesAnyExact(effectName, CONFIG.preserveEffectNames);
}

function shouldRemoveEffect(effectName) {
  if (!effectName) return false;
  if (shouldPreserveEffect(effectName)) return false;

  return (
    matchesAnyExact(effectName, CONFIG.exactEffectNames) ||
    matchesAnyPartial(effectName, CONFIG.partialEffectNames)
  );
}

function combatIsForCurrentScene() {
  if (!game.combat || !canvas.scene) return false;

  const combatSceneId =
    game.combat.scene?.id ??
    game.combat.sceneId ??
    game.combat._source?.scene;

  // Fallback allows for cases where the active combat does not expose scene ID cleanly.
  return !combatSceneId || combatSceneId === canvas.scene.id;
}

function getSelectedTokens() {
  return uniqueTokens(canvas.tokens.controlled);
}

function getCombatantTokens() {
  const combat = game.combat;
  if (!combat) return [];

  const tokens = [];

  for (const combatant of combat.combatants) {
    const token =
      combatant.token?.object ??
      canvas.tokens.get(combatant.tokenId);

    if (token?.actor) tokens.push(token);
  }

  return uniqueTokens(tokens);
}

function getSceneTokens() {
  return uniqueTokens(canvas.tokens.placeables.filter(token => token.actor));
}

function getTokensForScope(scope) {
  switch (scope) {
    case "selected":
      return getSelectedTokens();

    case "combatants":
      return getCombatantTokens();

    case "scene":
      return getSceneTokens();

    default:
      return [];
  }
}

function getActorEffects(actor) {
  if (!actor?.effects) return [];
  return actor.effects.contents ?? Array.from(actor.effects);
}

function listHtml(items) {
  if (!items.length) return "<em>None</em>";

  return `
    <ul style="margin: 0.25em 0 0.25em 1.25em;">
      ${items.map(item => `<li>${escapeHtml(item)}</li>`).join("")}
    </ul>
  `;
}

function findCombatantsForToken(token) {
  const combat = game.combat;
  if (!combat || !token) return [];

  const tokenId = token.document?.id ?? token.id;
  const tokenUuid = token.document?.uuid;
  const sceneId = token.scene?.id ?? canvas.scene?.id;

  return Array.from(combat.combatants).filter(combatant => {
    const combatantTokenId =
      combatant.tokenId ??
      combatant.token?.id ??
      combatant.token?.object?.id;

    const combatantTokenUuid =
      combatant.token?.uuid ??
      combatant.token?.document?.uuid ??
      combatant.token?.object?.document?.uuid;

    const combatantSceneId =
      combatant.sceneId ??
      combatant.token?.parent?.id ??
      combatant.token?.object?.scene?.id;

    return (
      combatantTokenUuid === tokenUuid ||
      (combatantTokenId === tokenId && (!combatantSceneId || combatantSceneId === sceneId))
    );
  });
}

function findCombatantsForTokens(tokens) {
  const found = [];
  const seen = new Set();

  for (const token of tokens) {
    for (const combatant of findCombatantsForToken(token)) {
      if (seen.has(combatant.id)) continue;

      seen.add(combatant.id);
      found.push(combatant);
    }
  }

  return found;
}

async function deleteEffects(effectDocs) {
  const deleted = [];
  const failed = [];

  for (const effect of effectDocs) {
    const name = getEffectName(effect);

    try {
      await effect.delete();
      deleted.push(name);
    } catch (err) {
      console.error(`${CONFIG.title}: failed to delete effect ${name}`, err);
      failed.push(name);
    }
  }

  return { deleted, failed };
}

async function whisperSummary({
  tokens,
  matchedByActor,
  deletedByActor,
  failedByActor,
  preservedByActor,
  combatantStatusByToken,
  dryRun,
  deleteCombat,
  removeChosenCombatants,
  combatDeleted
}) {
  const cards = tokens.map(token => {
    const actor = token.actor;
    const matched = matchedByActor.get(actor.id) ?? [];
    const deleted = deletedByActor.get(actor.id) ?? [];
    const failed = failedByActor.get(actor.id) ?? [];
    const preserved = preservedByActor.get(actor.id) ?? [];
    const combatantStatus = combatantStatusByToken.get(token.id) ?? "Not changed";

    return `
      <div style="border: 1px solid #999; border-radius: 4px; padding: 0.5em; margin: 0.5em 0;">
        <div style="font-size: 1.1em;"><strong>${escapeHtml(token.name)}</strong></div>
        <div><strong>Matched temporary effects:</strong> ${listHtml(matched)}</div>
        <div><strong>${dryRun ? "Would delete" : "Deleted"}:</strong> ${listHtml(dryRun ? matched : deleted)}</div>
        ${failed.length ? `<div><strong>Failed to delete:</strong> ${listHtml(failed)}</div>` : ""}
        <div><strong>Preserved:</strong> ${listHtml(preserved)}</div>
        <div><strong>Combatant:</strong> ${escapeHtml(combatantStatus)}</div>
      </div>
    `;
  }).join("");

  const content = `
    <h3>${escapeHtml(CONFIG.title)}</h3>
    <p>
      <strong>Mode:</strong> ${dryRun ? "Dry run only – no effects deleted" : "Effects deleted"}<br>
      <strong>Delete whole combat:</strong> ${
        deleteCombat
          ? (combatDeleted ? "Deleted" : "Requested, but no active combat was deleted")
          : "No"
      }<br>
      <strong>Remove chosen combatants:</strong> ${removeChosenCombatants ? "Yes" : "No"}
    </p>
    ${cards}
  `;

  await ChatMessage.create({
    user: game.user.id,
    speaker: ChatMessage.getSpeaker(),
    content,
    whisper: ChatMessage.getWhisperRecipients("GM").map(user => user.id)
  });
}

// ==================================================
// CLEAN-UP LOGIC
// ==================================================

async function cleanCombat(html) {
  try {
    const scope = fieldValue(html, "#scope", "selected");
    const deleteCombat = fieldChecked(html, "#delete-combat");
    const removeChosenCombatants = fieldChecked(html, "#remove-chosen-combatants");
    const dryRun = fieldChecked(html, "#dry-run");
    const includeDisabled = fieldChecked(html, "#include-disabled");

    log("Options:", { scope, deleteCombat, removeChosenCombatants, dryRun, includeDisabled });

    const tokens = getTokensForScope(scope);

    if (!tokens.length) {
      ui.notifications.warn("No valid tokens found for that selection.");
      log("No tokens found.");
      return;
    }

    log("Tokens:", tokens.map(token => token.name));

    const matchedByActor = new Map();
    const deletedByActor = new Map();
    const failedByActor = new Map();
    const preservedByActor = new Map();
    const combatantStatusByToken = new Map();

    for (const token of tokens) {
      const actor = token.actor;
      const effects = getActorEffects(actor);

      const matchedEffects = [];
      const matchedNames = [];
      const preservedNames = [];

      log(`Checking ${actor.name}:`, effects.map(effect => ({
        id: effect.id,
        name: getEffectName(effect),
        disabled: effect.disabled
      })));

      for (const effect of effects) {
        const name = getEffectName(effect);

        if (!includeDisabled && effect.disabled) continue;

        if (shouldPreserveEffect(name)) {
          preservedNames.push(name);
          continue;
        }

        if (shouldRemoveEffect(name)) {
          matchedEffects.push(effect);
          matchedNames.push(name);
        }
      }

      matchedByActor.set(actor.id, matchedNames);
      preservedByActor.set(actor.id, preservedNames);

      if (dryRun) {
        deletedByActor.set(actor.id, []);
        failedByActor.set(actor.id, []);
      } else {
        const { deleted, failed } = await deleteEffects(matchedEffects);
        deletedByActor.set(actor.id, deleted);
        failedByActor.set(actor.id, failed);
      }

      combatantStatusByToken.set(token.id, "Not changed");
    }

    let combatDeleted = false;

    if (deleteCombat && !dryRun && game.combat) {
      await game.combat.delete();
      combatDeleted = true;

      for (const token of tokens) {
        combatantStatusByToken.set(token.id, "Combat encounter deleted");
      }

    } else if (removeChosenCombatants && !dryRun && game.combat) {
      const combatants = findCombatantsForTokens(tokens);
      const matchedTokenIds = new Set();

      // Record matches before deletion so the summary remains accurate.
      for (const token of tokens) {
        const matchingCombatants = findCombatantsForToken(token);

        if (matchingCombatants.length) {
          matchedTokenIds.add(token.id);
        }
      }

      if (combatants.length) {
        await game.combat.deleteEmbeddedDocuments(
          "Combatant",
          combatants.map(combatant => combatant.id)
        );
      }

      for (const token of tokens) {
        combatantStatusByToken.set(
          token.id,
          matchedTokenIds.has(token.id) ? "Removed from combat" : "No matching combatant found"
        );
      }

    } else if (removeChosenCombatants && dryRun && game.combat) {
      const combatants = findCombatantsForTokens(tokens);
      const matchedTokenIds = new Set();

      for (const combatant of combatants) {
        const matchingToken = tokens.find(token =>
          findCombatantsForToken(token).some(match => match.id === combatant.id)
        );

        if (matchingToken) {
          matchedTokenIds.add(matchingToken.id);
        }
      }

      for (const token of tokens) {
        combatantStatusByToken.set(
          token.id,
          matchedTokenIds.has(token.id) ? "Would remove from combat" : "No matching combatant found"
        );
      }
    }

    await whisperSummary({
      tokens,
      matchedByActor,
      deletedByActor,
      failedByActor,
      preservedByActor,
      combatantStatusByToken,
      dryRun,
      deleteCombat,
      removeChosenCombatants,
      combatDeleted
    });

    ui.notifications.info(`${CONFIG.title} complete.`);

  } catch (err) {
    console.error(`${CONFIG.title} failed:`, err);
    ui.notifications.error(`${CONFIG.title} failed. Check the console for details.`);
  }
}

// ==================================================
// DIALOGUE
// ==================================================

const defaultScope = canvas.tokens.controlled.length
  ? "selected"
  : (game.combat ? "combatants" : "scene");

const content = `
<form>
  <div style="display: grid; grid-template-columns: 190px 1fr; gap: 6px; align-items: center;">
    <label for="scope">Clean up</label>
    <select id="scope">
      <option value="selected" ${defaultScope === "selected" ? "selected" : ""}>Selected tokens</option>
      <option value="combatants" ${defaultScope === "combatants" ? "selected" : ""}>Current combatants</option>
      <option value="scene" ${defaultScope === "scene" ? "selected" : ""}>All scene tokens</option>
    </select>

    <label for="delete-combat">Delete whole combat encounter</label>
    <input id="delete-combat" type="checkbox" />

    <label for="remove-chosen-combatants">Remove chosen tokens from combat</label>
    <input id="remove-chosen-combatants" type="checkbox" />

    <label for="include-disabled">Include disabled effects</label>
    <input id="include-disabled" type="checkbox" />

    <label for="dry-run">Dry run only</label>
    <input id="dry-run" type="checkbox" checked />
  </div>

  <p style="margin-top: 8px; font-size: 0.9em;">
    This removes only effects listed in the macro configuration.  Dry run is enabled by default so you can review what would be cleared before deleting anything.
  </p>
</form>
`;

function applyScopeDefaults(html) {
  const root = getFormElement(html);
  const scope = root.querySelector("#scope");
  const deleteCombat = root.querySelector("#delete-combat");
  const removeChosenCombatants = root.querySelector("#remove-chosen-combatants");

  if (!scope || !deleteCombat || !removeChosenCombatants) return;

  const hasSceneCombat = !!game.combat && combatIsForCurrentScene();

  const sync = () => {
    if (scope.value === "selected") {
      deleteCombat.checked = false;
      removeChosenCombatants.checked = hasSceneCombat;
    }

    if (scope.value === "combatants") {
      deleteCombat.checked = hasSceneCombat;
      removeChosenCombatants.checked = false;
    }

    if (scope.value === "scene") {
      deleteCombat.checked = hasSceneCombat;
      removeChosenCombatants.checked = false;
    }

    deleteCombat.disabled = !hasSceneCombat;
    removeChosenCombatants.disabled = !hasSceneCombat;
  };

  scope.addEventListener("change", sync);
  sync();
}

new Dialog({
  title: CONFIG.title,
  content,
  buttons: {
    clean: {
      label: "Clean Combat",
      callback: html => cleanCombat(html)
    },
    cancel: {
      label: "Cancel"
    }
  },
  default: "clean",
  render: html => applyScopeDefaults(html)
}, {
  width: 560
}).render(true);
```

## Create and Toggle an Active Effect
Type: Script

Contributor: Nick Coffin, PI (for Nose)

Description: Demonstrates creating a new Active Effect and applying it to selected tokens. This example only adds effect modifiers. Toggling turns the effect on if it is currently off, or turning it off if currently on.

Notes: Needs to be updated for Foundry V12.

```js
// get selected tokens
let tokens = canvas.tokens.controlled

// If any tokens are selected ...
if (tokens && tokens.length > 0) {

  // create a new effect
  let effect = {
      icon: 'systems/gurps/icons/statuses/number-3.webp',
      id: 'distraction',
      label: 'Distraction',
      changes: [
        {
          key: 'system.conditions.target.modifiers',
          value: '-3 for Distraction',
          mode: CONST.ACTIVE_EFFECT_MODES.ADD,
        },
      ],
      duration: {
        // If a non-zero duration, show the icon on the token.
        rounds: Number.MAX_VALUE
      },
  }

  // toggle the effect for all selected tokens
  for (let t of tokens) {
    const existing = t.actor.effects.contents.filter(e => e.name === effect.label)

    if (existing && existing.length) {
      console.log("★ delete effects")
      existing.forEach(async e => t.actor.deleteEmbeddedDocuments('ActiveEffect', [e.id]))
    } else { 
      console.log("✪ create effects")
      t.actor.createEmbeddedDocuments('ActiveEffect', [effect])
    }
  }
}
```

## Fireball Damage
Type: Script

Description: Prompts the user for how much energy he is putting into the Fireball, then generates and rolls the OTF for damage. For example, if the user enters '5' into the dialog, the following OTF is rolled: `/r [5d burn *Costs 5FP]`.

```js
function fireballDamage(energy) {
 GURPS.executeOTF(`/r [${energy}d burn *Costs ${energy}FP]`)
}

new Dialog({
  title: `Fireball Damage`,
  content: `<div><label for="energy">Energy</label><input id="energy" type="text" /></div>`,
  buttons: {
    confirm: {
      label: "Confirm",
      callback: async (html) => fireballDamage(html.find('#energy').val())
    }
  }
}).render(true);
```

## Invisibilty

Type: Script

Contributor: TheFabulousIronChef (InexplicableVic on Discord)

This script macro toggles invisibility on and off, but the player controlling the token can still see himself or herself. Great fun when your teammates are swinging swords not knowing where you are! 

Notes: For Foundry V12+ 

```
const effect = token.actor.effects.find(e => e.getFlag("core", "statusId") === "invisible");
if (effect) return effect.delete();
await token.actor.createEmbeddedDocuments("ActiveEffect", [{
  icon: "icons/svg/invisible.svg",
  label: "Invisible",
  "flags.core.statusId": "invisible"
}]);
```

Notes: For Foundry V13+ 

```
const effect = token.actor.effects.find( ef => ef.statuses.has("invisible"));

if(effect) return effect.delete()

ActiveEffect.create({
  icon: "icons/svg/invisible.svg",
  label: "Invisible",
  name: "Invisible",
  statuses: ["invisible"]
}, {parent: token.actor})
```

## Last Targeted Roll demo (and Margin of Success)
Type: Script

Description: Shows the use of the `GURPS.lastTargetedRoll` variable and how to get information such as margin of success from it.

```js
let lastactor = GURPS.LastActor;
let data = GURPS.lastTargetedRolls[lastactor.id];
console.log(`check: [${data.thing}], modified target: [${data.finaltarget}], roll total: [${data.rtotal}], margin of success: [${data.margin}]`)
```

## Major Healing

Type: Script

Contributor: devakm

OtF to trigger it: ["Major Healing"/:majorHealing]

This takes inspiration from SpellDamage to let you specify the energy source. It also handles crits, which don't cost any energy, and gives a bonus on the heal when you crit. You can easily alter the crit bonus formula by editing *critHeal*. You can change which animation to play by altering *anim*, or remove the animation altogether by changing *anim*=''.
```js
// Usage: /:majorHealing

function majorHealing(energy, source) {
	let cost = `/fp -${energy}`;
	if (source === 'HP') cost = `/hp -${energy}`;
	if (source === 'EnergyReserve') cost = `/tr(EnergyReserve) -${energy}`;
	let heal=energy*2;
	let critHeal=(energy*2)+energy;
	let anim = '\\\\!/anim HealingAbility*Blue c *0.2';
	let OtF = '[/if [Sp:"Major Healing"] cs:{/hp +'+critHeal+' @target '+anim+'} s:{/hp +'+heal+' @target '+anim+' \\\\'+cost+' }]'; 
	console.log(OtF);
	GURPS.executeOTF(OtF);
 }
 
new Dialog({
 title: `Major Healing`,
 content: `
<div style='padding: 4px;'>
 <label for="energy">Energy</label>
 <input id="energy" type="text" />
</div>
<div style='padding: 4px;'>
 <label for="source">Source</label>
 <select id="source">
  <option value='FP'>FP</option>
  <option value='EnergyReserve'>Energy&nbsp;Reserve</option>
  <option value='HP' style='color: darkred;'>HP</option>
 </select>
</div>
`,
 buttons: {
  confirm: {
   label: "Confirm",
   callback: async (html) => majorHealing(
      parseInt(html.find('#energy').val()), 
      html.find('#source').val())
  }
 }
}).render(true)
```

## Manual Damage
Type: Script

Contributor: danielrab (Discord)

Description: opens a dialog that asks for damage value (for example 2d6+2) and damage type (for example cr) and rolls the damage.

```js
function manualDamage(damage, type) {
  GURPS.executeOTF(`/r [${damage} ${type}]`);
}
new Dialog({
  title: `Manual Damage`,
  content: `<div><label for="damageAmount">damage</label><input id="damageAmount" type="text" /></div>
<div><label for="damageType">type</label><input id="damageType" type="text" /></div>`,
  buttons: {
    confirm: {
      label: "Confirm",
      callback: async (html) => {
        manualDamage(html.find('#damageAmount').val(), html.find('#damageType').val());
      }
    }
  }
}, {
  width: 400
}).render(true);
```

## Mass Fright Check
Type: script

Description: Make a Fright Check for every selected token, using the current Modifier Bucket modifier. If there is a failure, set the token to have the "Stunned" status effect.

Notes: Updated to be correct. The original script set *every* token to "Stunned" if *any* token failed its Fright Check roll.

```js
async function check() {
  // Add Rule of 14 modifier
  await GURPS.executeOTF('[+0 Rule of 14 *Max:13]')

  // save the list of modifiers (including Rule of 14)
  let modifiers = GURPS.ModifierBucket.modifierStack.modifierList

  // get a list of all selected tokens
  let selected = canvas.tokens.controlled

  // save the original actor
  const originalActor = GURPS.LastActor

  const failedTokens = []

  // for each token
  for (let token of selected) {
    // select the current token
    GURPS.SetLastActor(token.actor)

    // execute the Fright Check
    if (!(await GURPS.executeOTF(`[Fright Check]`))) failedTokens.push(token)

    // reset the modifiers
    for (let mod of modifiers) {
      GURPS.ModifierBucket.addModifier(mod.modint, mod.desc)
    }
  }

  console.log("failedTokens", failedTokens)
  failedTokens.forEach(async it => await GURPS.executeOTF(`[/st + stun :${it.id}]`))

  // clear the modifier bucket
  GURPS.ModifierBucket.clear()

  //restore last actor
  GURPS.SetLastActor(originalActor)
}

check()
```

## Melee Spell Strike Handler Template

Type: Script

Requirements: Foundry V12 and GGA 17.17+

Contributor: devakm

This is a variant of the Spell Handler Template designed to handle melee attacks with a Wizard's Staff or similar attack combined with Burning Touch, Shocking Touch, Deathtouch, etc. Modify as needed.

OtF to trigger it: ["Burning Smash"/:BurningSmash]

```js
/* Usage: /:BurningSmash
 * Copy this macro and rename it to match whatever melee spell and attack combo you want to use, 
 * then reference it in an OtF like this: ["Burning Smash"/:BurningSmash]
 * Fill in the values below to match the name of the spell, the melee attack, the animations, and (optionally) outcome formulas.
 * The example success formulas roll melee strike damage first and then use the SpellDamage macro.
*/

// OtF action setup:
// change the next two lines to match your spell and meleee attack
let SpellName ='Burning*Touch'; //  Spell Name, i.e. [Sp:Burning*Touch]
let AttackName ='Wizard*Swung'; //  Attack Name, i.e. [R:Burning*Touch]
// change next two lines to match your critical result tables
let critHitTable = 'CritHit'; // name of the rolltable for critical hits; set to space ' ' to disable 
let critMissTable = 'CritMiss'; // name of the rolltable for critical misses; set to space ' ' to disable 

// Outcomes for critical success, critical failure, regular success, and regular failure
// each of these settings can be tested individually as an OtF or chat command.
// outcome animations:
let sanim = '!/anim Quarterstaff03*Regular_Purple *0.3 -0.2 +1 \\\\!/wait 1500 \\\\!/anim Impact_01_Regular_Yellow c *0.7 \\\\!/anim Flames_01_Regular_Orange c *0.5'; // success animation 
let csanim = '!/anim Quarterstaff03*Regular_Purple *0.3 -0.2 +1 \\\\!/wait 1500 \\\\!/anim Impact_01_Regular_Yellow c \\\\!/anim Flames_01_Regular_Orange c *0.8'; // critical success animation 
let fanim = '!/anim Quarterstaff03*Regular_Purple *0.3 -0.2 -0.1'; // failure animation 
let cfanim = '!/anim Impact_01_Regular_Yellow c *0.8 @self \\\\!/anim Flames_01_Regular_Orange c *0.4 @self'; // critical failure animation 

// OtF rolls for spell and melee attack
let PrimaryCheck = '[Sp:'+SpellName+']'; // alter the OtF type used for primary check
let SecondaryCheck = '[M:'+AttackName+']'; // alter the OtF type used for secondary check
let StrikeDamage = '/r [D:'+AttackName+']'; // strike damage OtF. If this penetrates DR, then apply SpellDamage
// outcome formulas:
let csformula = StrikeDamage+' \\\\/:SpellDamage title=BurningTouch dice=1 adds=+2 type=burn adjust=-8'; // critical success formula 
let cfformula ='/hp -1d-3!'; // critical failure formula 
let sformula = StrikeDamage+' \\\\/:SpellDamage title=BurningTouch dice=1 adds=0 type=burn adjust=0'; //success formula 
let fformula ='/fp -1'; // failure formula 

// add critHitTable and critMissTable to the critical success and critical failure formulas if they are not empty
if (critHitTable.length > 1) {
    csformula += ' \\\\/rolltable '+critHitTable;
}
if (critMissTable.length > 1) {
    cfformula += ' \\\\/rolltable '+critMissTable;
}
// generate OtF string
let OtF = '[/if '+PrimaryCheck+' cs:{/if '+SecondaryCheck+' {'+csanim+' \\\\'+csformula+' }} cf:{'+cfanim+' \\\\'+cfformula+'} s:{/if '+SecondaryCheck+' {'+sanim+' \\\\'+sformula+'}} f:{'+fanim+' \\\\'+fformula+'} ]'; 
console.log(OtF);
GURPS.executeOTF(OtF);
```

## Missile Spell Handler Template

Type: Script

Requirements: Foundry V12 and GGA 17.17+

Contributor: devakm

The objective for this macro is to provide a template for reducing complex OtF commands into easy-to-use macros, such as /:fireball
This example uses the SpellDamage macro (from this wiki page) to calculate attack damage, so be sure you also have that macro installed.

OtF to trigger it: ["Fireball"/:fireball]

```js
/* Usage: /:fireball
 * copy this macro and rename it to match whatever missile spell you want to cast, 
 * then reference it in an OtF like this: [/:spellname]
 * Fill in the values below to match the name of the spell, the ranged attack, the animations, and (optionally) outcome formulas.
 * The example success formulas use the SpellDamage macro
*/

// OtF action setup:
// change the next two lines to match your spell
let SpellName ='Fireball'; //  Spell Name, i.e. [Sp:Fireball]
let RangedAttackName ='Fireball'; //  Ranged Attack Name, i.e. [R:Fireball]
// change next two lines to match your critical result tables
let critHitTable = 'CritHit'; // name of the rolltable for critical hits; set to space ' ' to disable 
let critMissTable = 'CritMiss'; // name of the rolltable for critical misses; set to space ' ' to disable 

// Outcomes animations for critical success, critical failure, regular success, and regular failure
// each of these can be tested individually as a chat command. Requires JB2A.
// outcome animations:
let sanim = '!/anim FireBolt*Regular_Orange*15ft -0.2 +0.6'; // success animation 
let csanim = '!/anim FireBolt*Regular_Orange*15ft -0.2 +0.6 \\\\!/wait 500 \\\\!/anim FireballExplosion*Orange c *0.2'; // critical success animation 
let fanim = '!/anim FireBolt*Regular_Orange*15ft -0.2 -3'; // failure animation 
let cfanim = '!/anim FireballExplosion*Orange c *0.1 @self'; // critical failure animation 

// Outcome formulas for critical success, critical failure, regular success, and regular failure
// outcome formulas:
let csformula ='/:SpellDamage title=Fireball dice=1 adds=+2 type=burn adjust=-4'; // critical success formula 
let cfformula ='/hp -1d-3!'; // critical failure formula 
let sformula ='/:SpellDamage title=Fireball dice=1 adds=0 type=burn adjust=0'; //success formula 
let fformula ='/fp -1'; // failure formula 

if (critHitTable.length > 1) {
    csformula += ' \\\\/rolltable '+critHitTable;
}
if (critMissTable.length > 1) {
    cfformula += ' \\\\/rolltable '+critMissTable;
}
// OtF rolls for spell and ranged attack
let PrimaryCheck = '[Sp:'+SpellName+']'; // alter the OtF type used for primary check
let SecondaryCheck = '[R:'+RangedAttackName+']'; // alter the OtF type used for secondary check

// generate OtF string
let OtF = '[/if '+PrimaryCheck+' cs:{/if '+SecondaryCheck+' {'+csanim+' \\\\'+csformula+' }} cf:{'+cfanim+' \\\\'+cfformula+'} s:{/if '+SecondaryCheck+' {'+sanim+' \\\\'+sformula+'}} f:{'+fanim+' \\\\'+fformula+'} ]'; 
console.log(OtF);
GURPS.executeOTF(OtF);
```

## Multiple Quick Contests between a single Actor and any number of other actors.

Type: Script

Contributor: Nick Coffin, PI

Requires one actor selected -- this is the attacker -- and any number of other tokens "targeted".

The attacker rolls a Will check; then each other targeted token rolls a Will check and the results are interpreted as a Quick Contest. The margin of success of the attacker is modified by the range in yards between the attacker and a target.

```js
async function quickContest() {
  // Find the last actor ... assume this is the originator of the effect.
  const original = GURPS.LastActor

  // Quit if no last actor.
  if (!original) {
    ui.notifications.warn('No actor selected!')
    return
  }

  // Find the list of targeted tokens.
  const targets = Array.from(game.user.targets)

  // Quit if no targets.
  if (targets.length === 0) {
    ui.notifications.warn('No targets selected!')
    return
  }

  // Get the selected token... this assumes that the controlled (selected) token is the
  // token for the GURPS.LastActor.
  const selected = canvas.tokens.controlled[0]

  // Perform Will check on original actor and get the roll result and margin of success.
  await GURPS.executeOTF(`[Will]`)
  const margin = GURPS.lastTargetedRoll.margin

  // For each target...
  for (const target of targets) {
    // Get the actor of the target.
    const actor = target.actor

    if (actor) {
      // Get the distance between this token and the original.
      const distance = Math.floor(canvas.grid.measureDistance(selected.center, target.center) + 0.5)

      // Set effective target number to margin - distance.
      const targetNumber = margin - distance

      console.log(`Actor name: ${actor.name}, distance ${distance}`)

      GURPS.LastActor = actor
      await GURPS.executeOTF(`[Will]`)
      const thisMargin = GURPS.lastTargetedRoll.margin

      if (thisMargin >= margin) {
        // Defender wins.
      } else {
        // Originator wins. Do something bad to the actor.
        await GURPS.executeOTF(`/fp -2`)
      }
    }
  }

  // Reset Last Actor
  GURPS.LastActor = original
}

quickContest()
```

## Multiple Token Manoeuvre Setting

Type: Script

Contributor: Calliban (Discord) + Boifubá (Discord) for V2 dialog

Select Multiple Tokens (when in combat) and then choose the Manoeuvre to set them all to in one click.

```const maneuvers = [
  { icon: "systems/gurps/icons/maneuvers/man-nothing.png", name: "Do Nothing" },
  { icon: "systems/gurps/icons/maneuvers/man-move.png", name: "Move" },
  { icon: "systems/gurps/icons/maneuvers/man-aim.png", name: "Aim" },
  { icon: "systems/gurps/icons/maneuvers/man-change-posture.png", name: "Change Posture" },
  { icon: "systems/gurps/icons/maneuvers/man-evaluate.png", name: "Evaluate" },
  { icon: "systems/gurps/icons/maneuvers/man-attack.png", name: "Attack" },
  { icon: "systems/gurps/icons/maneuvers/man-feint.png", name: "Feint" },
  { icon: "systems/gurps/icons/maneuvers/man-ready.png", name: "Ready" },
  { icon: "systems/gurps/icons/maneuvers/man-concentrate.png", name: "Concentrate" },
  { icon: "systems/gurps/icons/maneuvers/man-wait.png", name: "Wait" },
  { icon: "systems/gurps/icons/maneuvers/man-aoa-determined.png", name: "All-out Attack (Determined)" },
  { icon: "systems/gurps/icons/maneuvers/man-aoa-double.png", name: "All-out Attack (Double)" },
  { icon: "systems/gurps/icons/maneuvers/man-aoa-feint.png", name: "All-out Attack (Feint)" },
  { icon: "systems/gurps/icons/maneuvers/man-aoa-strong.png", name: "All-out Attack (Strong)" },
  { icon: "systems/gurps/icons/maneuvers/man-aoa-suppress.png", name: "All-out Attack (Suppressing Fire)" },
  { icon: "systems/gurps/icons/maneuvers/man-move-attack.png", name: "Move and Attack" },
  { icon: "systems/gurps/icons/maneuvers/man-def-block.png", name: "All-out Defense (Block)" },
  { icon: "systems/gurps/icons/maneuvers/man-def-dodge.png", name: "All-out Defense (Dodge)" },
  { icon: "systems/gurps/icons/maneuvers/man-def-parry.png", name: "All-out Defense (Parry)" },
  { icon: "systems/gurps/icons/maneuvers/man-def-double.png", name: "All-out Defense (Double)" }
];

function view() {
  const gridStyle = `
    display: grid !important;
    grid-template-columns: repeat(5, 68px) !important;
    gap: 4px !important;
    justify-content: start !important;
    align-content: start !important;
    padding: 0 !important;
    margin: 0 !important;
    background: transparent !important;
  `;

  const cards = maneuvers.map(m => `
    <img src="${m.icon}"
         alt="${m.name}"
         title="${m.name}"
         data-name="${m.name}"
         class="gurps-man-card"
         style="width: 64px !important; height: 64px !important; cursor: pointer !important; border: none !important; background: transparent !important; padding: 0 !important; box-sizing: content-box !important;">
  `).join("");

  return `<div style="${gridStyle}">${cards}</div>`;
}

const sleep = (ms) => new Promise(r => setTimeout(r, ms));

async function applyManeuverToSelection(name) {
  const selected = canvas.tokens.controlled.slice();
  if (!selected.length) return ui.notifications.warn("Select one or more tokens first.");

  const originalIds = selected.map(t => t.id);

  try {
    for (const t of selected) {
      await t.control({ releaseOthers: true });
      await sleep(10);
      await ui.chat.processMessage(`/man ${name}`);
      await sleep(10);
    }
  } finally {
    canvas.tokens.releaseAll();
    for (const id of originalIds) {
      const tok = canvas.tokens.get(id);
      if (tok) await tok.control({ releaseOthers: false });
    }
  }
}

class ManeuverDialog extends foundry.applications.api.DialogV2 {
  static DEFAULT_OPTIONS = {
    ...super.DEFAULT_OPTIONS,
    buttons: [{ action: "noop", label: "", default: false, callback: () => {} }]
  };
  _renderButtons() { return ""; }
}

const dlg = new ManeuverDialog({
  window: { title: "GURPS Maneuvers", resizable: false, minimizable: false },
  content: view()
}, {
  id: "gurps-maneuver-picker"
});

dlg.render({ force: true });

setTimeout(() => {
  const el = dlg.element;
  if (!el) return;
  el.addEventListener("click", async (ev) => {
    const img = ev.target.closest(".gurps-man-card");
    if (!img) return;
    const name = img.dataset.name;
    await applyManeuverToSelection(name);
    // NÃO fecha ao clicar
  });
}, 50);
```

## Open/Close Helmet Visor

Type: Script

Contributor: devakm

Notes: Foundry V12+ 

If you use the GURPS Arc of Vision rules (B74), you can roughly approximate this in Foundry as sight angle 240. This prevents that token from seeing anything in the blue hexes here:

![image](https://github.com/user-attachments/assets/b44d5aeb-792c-4faa-9711-88c987706565)

Those who wear helmets with full-face protection such as a Greathelm, however, suffer the **No Peripheral Vision** disadvantage (B151), which means they also can't see the melee side red hexes (Example A). This is roughly sight angle 120 in Foundry.

If the helm has a visor, or you take it off and need to put it back on again for battle, then changing the angle setting on those tokens becomes very tedious. This script toggles between the two modes: 240 and 120.

```js
let tokenId = _token.id;
let token = canvas.tokens.get(tokenId); // Get the token object
let tokenDoc = await token.document; // wake up lazy document
if (token.document.sight.angle === 120) {
    console.log(`Visor is closed; opening it; face unprotected`);
    await tokenDoc.update({"sight.angle": 240});
} else {
    console.log(`Visor is open; closing it; face protected`);
    await tokenDoc.update({"sight.angle": 120});
}
```

## Quick Combat
Type: Script

Contributor: danielrab (Discord)

Description: add selected tokens to the combat, roll initiative for each of them, then start the combat.

```js
async function quickCombat() {
    await _token.toggleCombat();
    await game.combat.rollAll();
    await game.combat.startCombat();
}
quickCombat();
```

## Quick-Draw and Shoot
Type: Script

Contributor: Nick Coffin, PI

Description: Roll for a Quick Draw and if successful, roll a ranged attack applying the current Modifier Bucket modifiers. 

```js
async function fastDrawAndShoot() {
  // Save the current list of modifiers.
  let modifiers = GURPS.ModifierBucket.modifierStack.modifierList

  // Clear the Modifier Bucket.
  GURPS.ModifierBucket.clear()

  // Execute the fast-draw portion and give the user feedback.
  await GURPS.executeOTF(`[S:Fast*Draw*Arrow ? "You rapidly draw an arrow and shoot!", "You fiddle with the bow for a second."]`)

  // Get success or failure of the Fast-Draw roll.
  let roll = GURPS.lastTargetedRolls[GURPS.LastActor.id]

  // If Fast-Draw roll is successful:
  if (!roll.failure) {
    
    // Restore the list of modifiers to the Modifier Bucket.
    for (let mod of modifiers) {
      GURPS.ModifierBucket.addModifier(mod.modint, mod.desc)
    }

    // Roll the attack.
    await GURPS.executeOTF(`[A:Longbow*]`)
  }
}

fastDrawAndShoot()
```

## Roll an Attack and Automatically Roll on Critical Hit Table
Type: Script

Contributor: Nick Coffin, PI (for Nose)

Description: Just what the title says.

```js
const roll = async function () {
  // Attack with Great Axe
  await GURPS.executeOTF('A:Great*Axe')

  // if the attack roll was a Critical Success...
  console.log('LastTargetedRoll', GURPS.lastTargetedRoll)
  if (GURPS.lastTargetedRoll.isCritSuccess) {
    // Find a roll table with name 'Critical Hit'
    let tname = 'Critical Hit'
    let tables = game.tables.contents.filter(t => t.name.match(tname))

    console.log('tables', game.tables)
    console.log('crit table', tables)

    // if found, roll on the table and display to the chat
    if (tables.length == 1) {
      let table = tables[0]
      let r = await table.roll()
      table.draw(r)
    }
  }
}

roll()
```

## Roll Table Dialogue
Type: Script

Contributor: farmeroz (Discord)

Description: This creates a dialogue to help you choose a roll table and then roll it.  You can set it up to determine whether or not to include the Mod Bucket values in the roll so that's handled automatically when you choose which table to roll on.

```js
// Define the configuration for each table
const tableConfig = {
  "Critical Head Blow Table": { formula: "3d6", useModifierBucket: false },
  "Critical Hit Table": { formula: "3d6", useModifierBucket: false },
  "Critical Miss Table": { formula: "3d6", useModifierBucket: false },
  "Critical Spell Failure Table": { formula: "3d6", useModifierBucket: false },
 "Unarmed Critical Miss Table": { formula: "3d6", useModifierBucket: false },
"Fright Check": { formula: "3d6 + @mod", useModifierBucket: true }, 
"Threshold Calamity Table": { formula: "2d6 + @mod", useModifierBucket: true }, 
 "Reaction Rolls": { formula: "3d6 + @mod", useModifierBucket: true },
};
// Create the HTML for the dropdown menu
const options = Object.keys(tableConfig).map(name => `<option value="${name}">${name}</option>`).join('');
const content = `
  <form>
    <div class="form-group">
      <label>Select Roll Table:</label>
      <select id="roll-table" name="roll-table">
        ${options}
      </select>
    </div>
  </form>
`;
// Create a dialog to select the table and roll
new Dialog({
  title: "Roll on Table",
  content: content,
  buttons: {
    roll: {
      label: "Roll",
      callback: async (html) => {
        // Get the selected table name
        const tableName = html.find('[name="roll-table"]').val();
       
        // Get the table configuration
        const config = tableConfig[tableName];
       
        // Prepare the roll formula
        const formula = config.useModifierBucket
          ? config.formula
          : config.formula.replace(" + @mod", ""); // Remove modifier part if not used
       
        // Create the roll
        const r = new Roll(formula, { mod: config.useModifierBucket ? GURPS.ModifierBucket.currentSum() : 0 });
       
        // Find the selected roll table and draw a result
        const table = game.tables.getName(tableName);
        if (table) {
          await table.draw({ roll: r });
        } else {
          ui.notifications.error(`Table "${tableName}" not found.`);
        }
       
        // Clear the modifier bucket if used
        if (config.useModifierBucket) {
          GURPS.ModifierBucket.clear();
        }
      }
    },
    cancel: {
      label: "Cancel"
    }
  },
  default: "roll"
}).render(true);
```

## Scale Lighting
Type: Script

Contributor: Iconat20 (Discord)

Description: It scales all the lights' dim and bright values by dividing them by three. Which is the factor needed when you change the grid size from 140 to 84 and grid units from 5ft to 1yd. Specific I know but it's useful when downloading pre-made foundry scenes from someone who made it for D&D.

```js
canvas.lighting.updateAll(light => ({"config.bright": light.data.config.bright / 3, "config.dim": light.data.config.dim / 3 }))
```
Updated for V12:
```js
canvas.lighting.updateAll(light => ({"config.bright": light.document.config.bright / 3, "config.dim": light.document.config.dim / 3 }))
```

## Skill Derived Active Defence
Type: Script

Contributor: Farmeroz (Discord)

Description: Choose a skill on the selected actor, derive an active defence value from it,
then roll against that derived value.

Usage: Select one token, run the macro, choose a skill, and roll a derived active defence based on the configured formula. The default formula is floor(skill / 2) + 3, but this can be changed in the configuration block. The “Tagged modifiers as” option controls whether GGA treats the roll as Dodge, Parry, Block, or an untagged custom roll for modifier purposes including Effect Modifiers that are tagged as #defense #dodge #parry or #block as appropriate

```js
/*
Skill-Derived Active Defence
Type: Script
For: GURPS Game Aid for Foundry VTT

Purpose:
Choose a skill on the selected actor, derive an active defence value from it,
then roll against that derived value.

Default formula:
floor(skill / 2) + 3

Notes:
This macro does not reproduce any official GURPS rules table.  It simply lets a
GM or player apply a table-defined formula to an actor's existing skill level.
Change the formula in the configuration section below to suit your own campaign.
*/

// ==================================================
// USER CONFIGURATION
// ==================================================

const CONFIG = {
  title: "Skill-Derived Active Defence",

  // Change these together if your table uses a different derivation.
  formulaText: "floor(skill / 2) + 3",
  calculateDefence: skillLevel => Math.floor(skillLevel / 2) + 3,

  // Set to true if you also want spells included in the drop-down.
  includeSpells: false,

  // Default GGA modifier tag behaviour.
  // Dodge is usually the safest default because it is an active defence and
  // avoids Parry/Block item-reference handling unless deliberately selected.
  defaultTaggedRollAs: "Dodge",

  // Prevent a very large actor sheet from producing an unwieldy dialogue.
  maxDisplayedSkills: 300,

  // Set true while troubleshooting.
  debug: false
};

// ==================================================
// BASIC CHECKS
// ==================================================

const selected = canvas.tokens.controlled;

if (!selected || selected.length === 0) {
  ui.notifications.warn("Select one token first.");
  return;
}

if (selected.length > 1) {
  ui.notifications.warn("Select only one token for this macro.");
  return;
}

const token = selected[0];
const actor = token.actor;

if (!actor) {
  ui.notifications.warn("Selected token has no actor.");
  return;
}

if (!globalThis.GURPS) {
  ui.notifications.error("GGA was not found.");
  return;
}

GURPS.SetLastActor(actor);

// ==================================================
// HELPERS
// ==================================================

function log(...args) {
  if (CONFIG.debug) console.log(`${CONFIG.title}:`, ...args);
}

function escapeHtml(value) {
  return String(value ?? "").replace(/[&<>"']/g, ch => ({
    "&": "&amp;",
    "<": "&lt;",
    ">": "&gt;",
    "\"": "&quot;",
    "'": "&#039;"
  }[ch]));
}

function collectNamedLevels(root, source, path = "", out = []) {
  if (!root || typeof root !== "object") return out;

  for (const [key, value] of Object.entries(root)) {
    if (!value || typeof value !== "object") continue;

    const thisPath = path ? `${path}.${key}` : key;
    const level = Number.parseInt(value.level ?? value.import);

    if (value.name && !Number.isNaN(level)) {
      out.push({
        name: value.name,
        level,
        relative: value.relativelevel ?? "",
        source,
        path: thisPath
      });
    }

    collectNamedLevels(value, source, thisPath, out);
  }

  return out;
}

function getFormElement(html) {
  if (html instanceof HTMLElement) return html;
  if (html?.[0] instanceof HTMLElement) return html[0];
  if (html?.element instanceof HTMLElement) return html.element;
  if (html?.currentTarget instanceof HTMLElement) return html.currentTarget;
  return document;
}

function fieldValue(html, selector, fallback = "") {
  const root = getFormElement(html);
  const element = root.querySelector(selector);
  return element ? element.value : fallback;
}

function fieldChecked(html, selector) {
  const root = getFormElement(html);
  const element = root.querySelector(selector);
  return !!element?.checked;
}

async function rollWithGga(actor, target, rollName, desc, blind, taggedRollAs) {
  if (!GURPS.actionFuncs?.attribute) {
    throw new Error("GURPS.actionFuncs.attribute was not found.");
  }

  const action = {
    type: "attribute",

    // These make the action sufficiently attribute-like for GGA internals.
    attrkey: "DODGE",
    attribute: "dodge",
    path: "dodge.value",

    // We supply the target ourselves, so this does not use the actor's Dodge value.
    target: String(target),

    // Avoid colons here.  GGA may treat colon-bearing check text as an item reference.
    name: rollName,
    overridetxt: rollName,

    desc,
    blindroll: blind
  };

  const event = {
    shiftKey: blind,
    ctrlKey: false,
    altKey: false,
    metaKey: false,
    data: {}
  };

  const originalOtf = taggedRollAs || null;

  log("Rolling with action:", action);
  log("Tagged as:", originalOtf || "None");

  const result = await GURPS.actionFuncs.attribute({
    action,
    actor,
    event,
    originalOtf,
    calcOnly: false
  });

  log("Roll result:", result);
  return result;
}

// ==================================================
// BUILD SKILL LIST
// ==================================================

let choices = collectNamedLevels(actor.system.skills, "Skill");

if (CONFIG.includeSpells) {
  choices = choices.concat(collectNamedLevels(actor.system.spells, "Spell"));
}

choices.sort((a, b) => {
  const byName = a.name.localeCompare(b.name);
  if (byName !== 0) return byName;
  return String(a.relative).localeCompare(String(b.relative));
});

choices = choices.slice(0, CONFIG.maxDisplayedSkills);

const options = choices.map((skill, index) => {
  const rel = skill.relative ? `, ${skill.relative}` : "";
  const label = `${skill.name} — ${skill.level}${rel}`;
  return `<option value="${index}">${escapeHtml(label)}</option>`;
}).join("");

const content = `
<form>
  <div style="display: grid; grid-template-columns: 155px 1fr; gap: 6px; align-items: center;">
    <label>Actor</label>
    <div><strong>${escapeHtml(actor.name)}</strong></div>

    <label for="skill-index">Skill</label>
    <select id="skill-index">
      ${options || `<option value="">No skills found</option>`}
    </select>

    <label for="manual-skill">Manual skill name</label>
    <input id="manual-skill" type="text" placeholder="Optional. Overrides drop-down." />

    <label for="defence-adjustment">Defence adjustment</label>
    <input id="defence-adjustment" type="number" value="0" />

    <label for="target-override">Target override</label>
    <input id="target-override" type="number" placeholder="Optional. Ignores formula." />

    <label for="tagged-roll-as">Tagged modifiers as</label>
    <select id="tagged-roll-as">
      <option value="Dodge" ${CONFIG.defaultTaggedRollAs === "Dodge" ? "selected" : ""}>Dodge</option>
      <option value="Parry" ${CONFIG.defaultTaggedRollAs === "Parry" ? "selected" : ""}>Parry</option>
      <option value="Block" ${CONFIG.defaultTaggedRollAs === "Block" ? "selected" : ""}>Block</option>
      <option value="" ${CONFIG.defaultTaggedRollAs === "" ? "selected" : ""}>None</option>
    </select>

    <label for="blind-roll">Blind roll</label>
    <input id="blind-roll" type="checkbox" />
  </div>

  <p style="margin-top: 8px; font-size: 0.9em;">
    Formula: <code>${escapeHtml(CONFIG.formulaText)}</code>.
  </p>
</form>
`;

// ==================================================
// ROLL HANDLER
// ==================================================

async function rollSkillDefence(html) {
  try {
    const manualName = String(fieldValue(html, "#manual-skill", "")).trim();
    const indexValue = fieldValue(html, "#skill-index", "");
    const adjustmentRaw = fieldValue(html, "#defence-adjustment", "0");
    const overrideRaw = String(fieldValue(html, "#target-override", "")).trim();
    const taggedRollAs = String(fieldValue(html, "#tagged-roll-as", CONFIG.defaultTaggedRollAs)).trim();
    const blind = fieldChecked(html, "#blind-roll");

    let skill = null;

    if (manualName) {
      const found = GURPS.findSkillSpell(
        actor,
        manualName,
        !CONFIG.includeSpells,
        false
      );

      if (found) {
        skill = {
          name: found.name,
          level: Number.parseInt(found.level ?? found.import),
          relative: found.relativelevel ?? "",
          source: CONFIG.includeSpells ? "Skill/Spell" : "Skill"
        };
      }
    } else if (indexValue !== "") {
      skill = choices[Number.parseInt(indexValue)];
    }

    if (!skill || Number.isNaN(Number.parseInt(skill.level))) {
      ui.notifications.warn("Could not find a usable skill level.");
      return;
    }

    const skillLevel = Number.parseInt(skill.level);
    const derivedTarget = CONFIG.calculateDefence(skillLevel);

    const adjustment = Number.parseInt(adjustmentRaw || 0);
    if (Number.isNaN(adjustment)) {
      ui.notifications.warn("Defence adjustment is not a number.");
      return;
    }

    const overrideTarget = overrideRaw === "" ? null : Number.parseInt(overrideRaw);
    if (overrideRaw !== "" && Number.isNaN(overrideTarget)) {
      ui.notifications.warn("Target override is not a number.");
      return;
    }

    const finalTarget = overrideTarget ?? (derivedTarget + adjustment);

    if (Number.isNaN(finalTarget)) {
      ui.notifications.warn("Derived defence target is not a number.");
      return;
    }

    const adjustmentText = adjustment === 0
      ? ""
      : `, adjustment ${adjustment > 0 ? "+" : ""}${adjustment}`;

    const overrideText = overrideTarget === null
      ? ""
      : `, override target ${overrideTarget}`;

    // No colon.  This avoids GGA parsing the text as a Parry/Block item reference.
    const rollName = `Active Defence - ${skill.name}`;

    // The final space after the period prevents GGA's chat output from running
    // this description into the displayed roll name.
    const desc = `${skill.name} ${skillLevel}. ${CONFIG.formulaText} = ${derivedTarget}${adjustmentText}${overrideText}. `;

    log({
      actor: actor.name,
      skill,
      skillLevel,
      derivedTarget,
      adjustment,
      overrideTarget,
      finalTarget,
      taggedRollAs,
      blind
    });

    await rollWithGga(actor, finalTarget, rollName, desc, blind, taggedRollAs);

  } catch (err) {
    console.error(`${CONFIG.title} failed:`, err);
    ui.notifications.error(`${CONFIG.title} failed. Check the console for details.`);
  }
}

// ==================================================
// DIALOGUE
// ==================================================

new Dialog({
  title: CONFIG.title,
  content,
  buttons: {
    roll: {
      label: "Roll Defence",
      callback: html => rollSkillDefence(html)
    },
    cancel: {
      label: "Cancel"
    }
  },
  default: "roll"
}, {
  width: 540
}).render(true);
```


## Spell Damage
Type: Script

Contributor: Nick Coffin, PI

Description: GURPS Magic (the standard system) usually handles damaging spells by making the dice of damage directly proportional to the amount of mana/energy that the mage puts into it -- Fireballs doing 1d burn per point of energy is an example. Import this macro, but don't call it directly -- instead create another macro or OTF to call this one with the necessary parameters filled in. Look below this macro's source code for examples of how to call it from OTF.

Calling the macro pops up a dialog asking the player where the energy should come from, FP or another source (in this case, a resource tracker named 'EnergyReserve'). To add a different source, find where 'Energy Reserve' and 'EnergyReserve' are used in the macro and change accordingly.

![](https://raw.githubusercontent.com/mjeffw/media_assets/main/Fireball.png)

**NEW VERSION: Since Foundry v11 updated the way macros work, this script had to be updated. The original version appears below this updated one.**
```js
// Usage: SpellDamage title=<title> dice=<dice> adds=<adds> type=<type> adjust=<adjust>
//   Title - name to display on dialog
//   Dice - dice of damage per energy point; may be a fraction
//   Adds - modifier to each die of damage, zero if none
//   Type - Damage type (cr, cut, burn, etc...)
//   Adjust - Adjust the energy cost by this number
// Examples:
//   title=Fireball dice=1 adds=1 type=burn -- 1d+1 burn damage per energy point
//   title=Concussion dice=0.5 type=cr adjust=-1 -- 1d cr per 2 points of energy; reduce total cost by 1

console.log(scope)
let title = scope.title
let dice = scope.dice ? parseFloat(scope.dice) : undefined
let adds = scope.adds ? parseInt(scope.adds) : 0
let type = scope.type ?? 'dmg'
let adjust = scope.adjust ? parseInt(scope.adjust) : 0
console.log(`title:${title}; dice:${dice}; adds:${adds}; type:${type}; adjust:${adjust}`)

function damage(energy, source) {
 let limit = 0 - energy; // cost cannot be less than 0
 if (adjust < 0 && adjust < limit ) adjust = 0 - energy;
 let cost = `${energy + adjust}FP`
 if (source === 'HP') cost = `${energy + adjust}HP`
 if (source === 'Energy Reserve') cost = `${energy + adjust} tr(EnergyReserve)`

 let d = dice * energy
 let a = adds * energy
 if (a === 0) a = ''
 else if (a > 0) a = `+${a}`

 let formula = `[${d}d${a} ${type} *Costs ${cost}]`
 console.log(formula)
 GURPS.executeOTF(`/r ` + formula)
}

new Dialog({
 title: title,
 content: `
<div style='padding: 4px;'>
 <label for="energy">Energy</label>
 <input id="energy" type="text" />
</div>
<div style='padding: 4px;'>
 <label for="source">Source</label>
 <select id="source">
  <option value='Energy Reserve'>Energy&nbsp;Reserve</option>
  <option value='FP'>FP</option>
  <option value='HP' style='color: darkred;'>HP</option>
 </select>
</div>
`,
 buttons: {
  confirm: {
   label: "Confirm",
   callback: async (html) => damage(
      parseInt(html.find('#energy').val()), 
      html.find('#source').val())
  }
 }
}).render(true)
```

Example of use:

```
["Fireball Damage" /:SpellDamage title=Fireball dice=1 type=burn adjust=-1]
["Concussion Damage" /:SpellDamage title=Concussion dice=0.5 type=cr]
```
The first one creates an OTF button that does 1d burn per point of energy, and costs the caster 1 energy point less -- i.e., a 1d burn fireball would not subtract any energy from the caster's reserves, while a 2d burn would cost the caster 1 point.

The second creates an OTF button that does 1d cr damage per 2 points of energy.


=============

**ORIGINAL Version of the Spell Damage macro. Does not work with later Foundry v11 updates.**
This version of the macro is intended to be used with the Advanced Macros module in Foundry to generically handle passing arguments to script macros. 
```js
// Usage: SpellDamage <title> <dice> <adds> <type> <adjust>
//   Title - name to display on dialog
//   Dice - dice of damage per energy point; may be a fraction
//   Adds - modifier to each die of damage, zero if none
//   Type - Damage type (cr, cut, burn, etc...)
//   Adjust - Adjust the energy cost by this number
// Examples:
//   Fireball 1 1 burn 0 -- 1d+1 burn damage per energy point
//   Concussion 0.5 0 cr -1 -- 1d cr per 2 points of energy; reduce total cost by 1

console.log(args[0])
let title = args[0][1]
let dice = parseFloat(args[0][2])
let adds = args[0].length > 3 ? parseInt(args[0][3]) : 0
let type = args[0].length > 4 ? args[0][4] : 'dmg'
let adjust = args[0].length > 5 ? parseInt(args[0][5]) : 0
console.log(`title:${title}; dice:${dice}; adds:${adds}; type:${type}; adjust:${adjust}`)

function damage(energy, source) {
 let limit = 0 - energy; // cost cannot be less than 0
 if (adjust < 0 && adjust < limit ) adjust = 0 - energy;
 let cost = `${energy + adjust}FP`
 if (source === 'HP') cost = `${energy + adjust}HP`
 if (source === 'Energy Reserve') cost = `${energy + adjust} tr(EnergyReserve)`

 let d = dice * energy
 let a = adds * energy
 if (a === 0) a = ''
 else if (a > 0) a = `+${a}`

 let formula = `[${d}d${a} ${type} *Costs ${cost}]`
 console.log(formula)
 GURPS.executeOTF(`/r ` + formula)
}

new Dialog({
 title: title,
 content: `
<div style='padding: 4px;'>
 <label for="energy">Energy</label>
 <input id="energy" type="text" />
</div>
<div style='padding: 4px;'>
 <label for="source">Source</label>
 <select id="source">
  <option value='Energy Reserve'>Energy&nbsp;Reserve</option>
  <option value='FP'>FP</option>
  <option value='HP' style='color: darkred;'>HP</option>
 </select>
</div>
`,
 buttons: {
  confirm: {
   label: "Confirm",
   callback: async (html) => damage(
      parseInt(html.find('#energy').val()), 
      html.find('#source').val())
  }
 }
}).render(true)
```

Example of use:

```
["Damage" /:SpellDamage Fireball 1 0 burn -1]
["Damage" /:SpellDamage Concussion 0.5 0 cr]
```
The first one creates an OTF button that does 1d burn per point of energy, and costs the caster 1 energy point less -- i.e., a 1d burn fireball would not subtract any energy from the caster's reserves, while a 2d burn would cost the caster 1 point.

The second creates an OTF button that does 1d cr damage per 2 points of energy.

## Throwing

Type: Script

Contributor: Farmeroz (Discord)

Description: Automates ordinary GURPS throwing of improvised, non-weapon objects. Uses the selected token's actor for ST, DX, Basic Lift, thrust damage, Throwing, and Throwing Art.

```js
/**
 * GURPS Throwing Macro for Foundry VTT – GURPS Game Aid (Unofficial)
 *
 * Automates ordinary GURPS throwing of improvised, non-weapon objects.
 * Uses the selected token's actor for ST, DX, Basic Lift, thrust damage, Throwing, and Throwing Art.
 *
 * RAW handling included:
 * - Basic throwing uses DX-3 to hit a specific target, or DX to lob into a general area.
 * - Throwing skill may replace the basic DX throw for suitable small, smooth, hand-sized objects.
 * - Throwing skill at DX+1 gives +1 effective ST for throwing distance only.
 * - Throwing skill at DX+2 or better gives +2 effective ST for throwing distance only.
 * - Throwing Art may be used for anything the character can lift.
 * - Throwing Art at DX gives +1 effective ST for distance and +1 damage per die.
 * - Throwing Art at DX+1 or better gives +2 effective ST for distance and +2 damage per die.
 *
 * Deliberate limits:
 * - The maximum throwable weight and one-handed/two-handed limit use actual Basic Lift, not skill-modified ST.
 * - Throwing/Throwing Art effective ST is used only for the throwing-distance calculation.
 * - Throwing Art's damage bonus is added per die after the thrown-object weight damage adjustment.
 * - Range, SM, speed, visibility, posture, shock, All-Out Attack, and defences are left to the normal modifier flow.
 */

const token = canvas?.tokens?.controlled?.[0];
const actor = token?.actor ?? game.user?.character;

if (!actor) {
  ui.notifications.warn('Select a token with an actor, or assign yourself a character.');
  return;
}

if (globalThis.GURPS?.SetLastActor) GURPS.SetLastActor(actor);

const THROWING_DISTANCE_TABLE = [
  { ratio: 0.05, modifier: 3.5 },
  { ratio: 0.10, modifier: 2.5 },
  { ratio: 0.15, modifier: 2.0 },
  { ratio: 0.20, modifier: 1.5 },
  { ratio: 0.25, modifier: 1.2 },
  { ratio: 0.30, modifier: 1.1 },
  { ratio: 0.40, modifier: 1.0 },
  { ratio: 0.50, modifier: 0.8 },
  { ratio: 0.75, modifier: 0.7 },
  { ratio: 1.00, modifier: 0.6 },
  { ratio: 1.50, modifier: 0.4 },
  { ratio: 2.00, modifier: 0.30 },
  { ratio: 2.50, modifier: 0.25 },
  { ratio: 3.00, modifier: 0.20 },
  { ratio: 4.00, modifier: 0.15 },
  { ratio: 5.00, modifier: 0.12 },
  { ratio: 6.00, modifier: 0.10 },
  { ratio: 7.00, modifier: 0.09 },
  { ratio: 8.00, modifier: 0.08 },
];

const DAMAGE_TYPES = [
  ['cr', 'crushing'],
  ['cut', 'cutting'],
  ['imp', 'impaling'],
  ['pi-', 'small piercing'],
  ['pi', 'piercing'],
  ['pi+', 'large piercing'],
  ['pi++', 'huge piercing'],
  ['burn', 'burning'],
  ['cor', 'corrosion'],
  ['tox', 'toxic'],
];

const getProperty = foundry?.utils?.getProperty ?? ((obj, path) => path.split('.').reduce((o, p) => o?.[p], obj));

function parseNumber(value) {
  if (value === null || value === undefined) return NaN;
  const text = String(value).replaceAll(',', '').trim();
  let out = '';
  let hasDot = false;
  let hasDigit = false;

  for (const ch of text) {
    const isDigit = ch >= '0' && ch <= '9';
    if (isDigit) {
      out += ch;
      hasDigit = true;
      continue;
    }
    if ((ch === '-' || ch === '+') && out.length === 0) {
      out += ch;
      continue;
    }
    if (ch === '.' && !hasDot) {
      out += ch;
      hasDot = true;
      continue;
    }
    if (hasDigit) break;
  }

  return hasDigit ? Number(out) : NaN;
}

function htmlEscape(value) {
  return String(value ?? '').replaceAll('&', '&amp;').replaceAll('<', '&lt;').replaceAll('>', '&gt;').replaceAll('"', '&quot;').replaceAll("'", '&#39;');
}

function fmt(value, digits = 2) {
  if (!Number.isFinite(value)) return '—';
  return Number(value.toFixed(digits)).toString();
}

function signed(value) {
  const n = Number(value) || 0;
  if (n === 0) return '+0';
  return n > 0 ? `+${n}` : `${n}`;
}

function calculateBasicLift(st) {
  const raw = (st * st) / 5;
  return raw > 10 ? Math.round(raw) : Math.round(raw * 10) / 10;
}

function parseDiceFormula(formula) {
  let cleaned = String(formula ?? '').trim().toLowerCase();
  cleaned = cleaned.split(' ').join('').split('−').join('-').split('–').join('-');

  const dIndex = cleaned.indexOf('d');
  if (dIndex < 0) return null;

  const diceText = cleaned.slice(0, dIndex);
  let addsText = cleaned.slice(dIndex + 1);

  if (addsText.startsWith('6')) addsText = addsText.slice(1);

  const dice = diceText === '' ? 1 : Number(diceText);
  if (!Number.isFinite(dice) || dice < 1) return null;

  let adds = 0;
  if (addsText.length > 0) {
    const sign = addsText[0];
    if (sign !== '+' && sign !== '-') return null;
    adds = Number(addsText);
    if (!Number.isFinite(adds)) return null;
  }

  return { dice, adds };
}

function formatDiceFormula(dice, adds) {
  const prefix = `${dice}d`;
  if (!adds) return prefix;
  return adds > 0 ? `${prefix}+${adds}` : `${prefix}${adds}`;
}

function damageAdjustmentForWeight(weight, bl, dice) {
  if (weight <= bl / 8) {
    return { adjustment: -2 * dice, label: 'Up to BL/8 – thrust, -2 per die' };
  }
  if (weight <= bl / 4) {
    return { adjustment: -1 * dice, label: 'Up to BL/4 – thrust, -1 per die' };
  }
  if (weight <= bl / 2) {
    return { adjustment: 0, label: 'Up to BL/2 – thrust' };
  }
  if (weight <= bl) {
    return { adjustment: 1 * dice, label: 'Up to BL – thrust, +1 per die' };
  }
  if (weight <= 2 * bl) {
    return { adjustment: 0, label: 'Up to 2 x BL – thrust' };
  }
  if (weight <= 4 * bl) {
    return { adjustment: -Math.floor(dice / 2), label: 'Up to 4 x BL – thrust, -1/2 per die, rounded down' };
  }
  return { adjustment: -1 * dice, label: 'Up to 8 x BL – thrust, -1 per die' };
}

function getFormRoot(html) {
  return html?.[0] ?? html;
}

function formValue(root, name) {
  return root.querySelector(`[name="${name}"]`)?.value;
}

function formChecked(root, name) {
  return !!root.querySelector(`[name="${name}"]`)?.checked;
}

function skillMatchesName(skill, name) {
  return String(skill?.name ?? '').trim().toLowerCase() === name.trim().toLowerCase();
}

function findSkillFallback(container, name) {
  if (!container || typeof container !== 'object') return null;

  for (const value of Object.values(container)) {
    if (!value || typeof value !== 'object') continue;
    if (skillMatchesName(value, name)) return value;
    const contained = value.contains ? findSkillFallback(value.contains, name) : null;
    if (contained) return contained;
  }

  return null;
}

function findSkill(actor, name) {
  if (globalThis.GURPS?.findSkillSpell) {
    const found = GURPS.findSkillSpell(actor.system, name, true, false);
    if (found) return found;
  }

  return findSkillFallback(actor.system?.skills, name);
}

function skillLevel(skill) {
  const level = parseNumber(skill?.level);
  return Number.isFinite(level) ? level : null;
}

function throwingDistanceBonus(method, dx) {
  if (!method.skillLevel) return 0;
  const relative = method.skillLevel - dx;

  if (method.kind === 'throwing-art') {
    if (relative >= 1) return 2;
    if (relative >= 0) return 1;
    return 0;
  }

  if (method.kind === 'throwing') {
    if (relative >= 2) return 2;
    if (relative >= 1) return 1;
    return 0;
  }

  return 0;
}

function throwingArtDamagePerDie(method, dx) {
  if (method.kind !== 'throwing-art' || !method.skillLevel) return 0;
  const relative = method.skillLevel - dx;

  if (relative >= 1) return 2;
  if (relative >= 0) return 1;
  return 0;
}

function makeMethod(kind, label, level, otf, skill) {
  return { kind, label, baseLevel: level, skillLevel: level, otf, skill };
}

function chooseThrowingMethod(choice, qualifiesForThrowingSkill, actor, dx, throwingSkill, throwingArtSkill) {
  const throwingLevel = skillLevel(throwingSkill);
  const artLevel = skillLevel(throwingArtSkill);

  const dxMethod = { kind: 'dx', label: 'Basic DX throw', baseLevel: dx, skillLevel: null, otf: 'DX', skill: null };
  const throwingDefault = { kind: 'throwing-default', label: 'Throwing default from DX', baseLevel: dx, skillLevel: null, otf: 'DX', skill: null };

  const throwingMethod = throwingLevel
    ? makeMethod('throwing', 'Throwing skill', throwingLevel, 'S:"Throwing"', throwingSkill)
    : throwingDefault;

  const artMethod = artLevel
    ? makeMethod('throwing-art', 'Throwing Art', artLevel, 'S:"Throwing Art"', throwingArtSkill)
    : null;

  if (choice === 'dx') return dxMethod;

  if (choice === 'throwing') {
    if (!qualifiesForThrowingSkill) {
      return { error: 'Ordinary Throwing skill is RAW-appropriate only for suitable small, smooth, hand-sized thrown objects.  Tick the qualifying-object box or use DX/Throwing Art.' };
    }
    return throwingMethod;
  }

  if (choice === 'throwing-art') {
    if (!artMethod) return { error: `${actor.name} does not have Throwing Art, and Throwing Art has no default.` };
    return artMethod;
  }

  if (artMethod) return artMethod;
  if (qualifiesForThrowingSkill) return throwingMethod;
  return dxMethod;
}

function attackModeModifier(method, targetMode) {
  if (method.kind === 'dx' || method.kind === 'throwing-default') {
    return targetMode === 'specific' ? -3 : 0;
  }

  return targetMode === 'specific' ? 0 : 3;
}

async function rollAttack(actor, token, method, targetModeMod, otherMod, target) {
  if (globalThis.GURPS?.executeOTF && method.otf) {
    if (targetModeMod !== 0 && globalThis.GURPS?.ModifierBucket?.addModifier) {
      const reason = targetModeMod > 0 ? 'Throwing into a general area' : 'Throwing at a specific target';
      GURPS.ModifierBucket.addModifier(targetModeMod, reason);
    }
    if (otherMod !== 0 && globalThis.GURPS?.ModifierBucket?.addModifier) {
      GURPS.ModifierBucket.addModifier(otherMod, 'Other throwing modifiers');
    }
    await GURPS.executeOTF(method.otf, false, null, actor);
    return;
  }

  const roll = await new Roll('3d6').evaluate({ async: true });
  const total = roll.total;
  const margin = target - total;
  await roll.toMessage({
    speaker: ChatMessage.getSpeaker({ actor, token }),
    flavor: `Throwing attack vs ${target} – ${margin >= 0 ? `success by ${margin}` : `failure by ${Math.abs(margin)}`}`,
  });
}

async function promptForThrow(actor) {
  const st = parseNumber(getProperty(actor.system, 'attributes.ST.value')) || 10;
  const dx = parseNumber(getProperty(actor.system, 'attributes.DX.value')) || 10;
  const sheetBL = parseNumber(getProperty(actor.system, 'liftingmoving.basiclift'));
  const bl = Number.isFinite(sheetBL) && sheetBL > 0 ? sheetBL : calculateBasicLift(st);
  const thrust = String(getProperty(actor.system, 'thrust') ?? '').trim();
  const throwingSkill = findSkill(actor, 'Throwing');
  const throwingArtSkill = findSkill(actor, 'Throwing Art');
  const throwingLevel = skillLevel(throwingSkill);
  const artLevel = skillLevel(throwingArtSkill);

  const throwingText = throwingLevel ? `Throwing-${throwingLevel}` : 'Throwing not found';
  const artText = artLevel ? `Throwing Art-${artLevel}` : 'Throwing Art not found';
  const damageOptions = DAMAGE_TYPES.map(([code, label]) => `<option value="${code}">${code} – ${label}</option>`).join('');

  return await new Promise(resolve => {
    new Dialog({
      title: 'GURPS Throwing',
      content: `
        <form class="gurps-throwing-dialog">
          <style>
            .gurps-throwing-dialog .hint { font-size: 0.9em; opacity: 0.75; margin-top: 2px; }
            .gurps-throwing-dialog .grid { display: grid; grid-template-columns: 1fr 1fr; gap: 8px 12px; }
            .gurps-throwing-dialog input[type="number"],
            .gurps-throwing-dialog input[type="text"],
            .gurps-throwing-dialog select { width: 100%; }
            .gurps-throwing-dialog .full { grid-column: 1 / -1; }
          </style>

          <p><strong>${htmlEscape(actor.name)}</strong>: ST ${fmt(st, 0)}, DX ${fmt(dx, 0)}, BL ${fmt(bl)} lb, thrust ${htmlEscape(thrust || 'not set')}.</p>
          <p class="hint">Detected: ${htmlEscape(throwingText)}; ${htmlEscape(artText)}.</p>

          <div class="grid">
            <div class="form-group full">
              <label>Object name</label>
              <input type="text" name="objectName" value="Improvised object" />
            </div>

            <div class="form-group">
              <label>Object weight, lb</label>
              <input type="number" name="weight" min="0.01" step="0.01" required />
            </div>

            <div class="form-group">
              <label>Damage type</label>
              <select name="damageType">${damageOptions}</select>
            </div>

            <div class="form-group">
              <label>Thrust damage</label>
              <input type="text" name="thrust" value="${htmlEscape(thrust)}" placeholder="e.g., 1d-2, 1d, 3d-1" />
              <div class="hint">Pulled from the actor, but editable for mooks or odd cases.</div>
            </div>

            <div class="form-group">
              <label>Throwing method</label>
              <select name="methodChoice">
                <option value="auto">RAW auto – Art, then Throwing if object qualifies, otherwise DX</option>
                <option value="dx">Basic DX throw only</option>
                <option value="throwing">Use Throwing skill</option>
                <option value="throwing-art">Use Throwing Art</option>
              </select>
            </div>

            <div class="form-group">
              <label>Attack roll</label>
              <select name="targetMode">
                <option value="specific">Specific target</option>
                <option value="area">General area</option>
              </select>
            </div>

            <div class="form-group full">
              <label><input type="checkbox" name="qualifiesForThrowingSkill" checked /> Object qualifies for ordinary Throwing skill</label>
              <div class="hint">RAW ordinary Throwing is for suitable small, relatively smooth, hand-sized objects.  Leave unchecked for awkward large objects unless Throwing Art is used or the GM says otherwise.</div>
            </div>

            <div class="form-group">
              <label>Other attack modifiers</label>
              <input type="number" name="otherMod" step="1" value="0" />
              <div class="hint">Use for range, SM, speed, visibility, posture, shock, manoeuvre modifiers, etc.</div>
            </div>

            <div class="form-group">
              <label>Roll options</label>
              <label><input type="checkbox" name="rollAttack" checked /> Roll attack</label><br />
              <label><input type="checkbox" name="rollDamage" /> Roll damage immediately</label>
            </div>
          </div>
        </form>
      `,
      buttons: {
        calculate: {
          label: 'Calculate Throw',
          callback: html => {
            const root = getFormRoot(html);
            resolve({
              objectName: formValue(root, 'objectName')?.trim() || 'Improvised object',
              weight: parseNumber(formValue(root, 'weight')),
              damageType: formValue(root, 'damageType') || 'cr',
              thrust: formValue(root, 'thrust')?.trim() || '',
              methodChoice: formValue(root, 'methodChoice') || 'auto',
              targetMode: formValue(root, 'targetMode') || 'specific',
              qualifiesForThrowingSkill: formChecked(root, 'qualifiesForThrowingSkill'),
              otherMod: parseNumber(formValue(root, 'otherMod')) || 0,
              rollAttack: formChecked(root, 'rollAttack'),
              rollDamage: formChecked(root, 'rollDamage'),
              st,
              dx,
              bl,
              blSource: Number.isFinite(sheetBL) && sheetBL > 0 ? 'actor sheet' : 'ST fallback',
              throwingSkill,
              throwingArtSkill,
            });
          },
        },
        cancel: {
          label: 'Cancel',
          callback: () => resolve(null),
        },
      },
      default: 'calculate',
    }).render(true);
  });
}

const data = await promptForThrow(actor);
if (!data) return;

if (!Number.isFinite(data.weight) || data.weight <= 0) {
  ui.notifications.warn('Enter a positive object weight in pounds.');
  return;
}

const parsedThrust = parseDiceFormula(data.thrust);
if (!parsedThrust) {
  ui.notifications.warn('Thrust damage must be a simple dice formula such as 1d-2, 1d, 2d+1, or 3d-1.');
  return;
}

const method = chooseThrowingMethod(data.methodChoice, data.qualifiesForThrowingSkill, actor, data.dx, data.throwingSkill, data.throwingArtSkill);
if (method.error) {
  ui.notifications.warn(method.error);
  return;
}

const maxThrowable = 8 * data.bl;
const oneHandLimit = 2 * data.bl;
const canThrow = data.weight <= maxThrowable;
const handedness = data.weight <= oneHandLimit ? 'May be thrown one-handed' : 'Requires a two-handed throw';

const distanceStBonus = throwingDistanceBonus(method, data.dx);
const artDamagePerDie = throwingArtDamagePerDie(method, data.dx);
const distanceST = data.st + distanceStBonus;
const distanceBL = calculateBasicLift(distanceST);
const weightRatio = data.weight / distanceBL;
const distanceEntry = THROWING_DISTANCE_TABLE.find(row => weightRatio <= row.ratio);

const targetModeMod = attackModeModifier(method, data.targetMode);
const attackTarget = method.baseLevel + targetModeMod + data.otherMod;
const targetModeLabel = data.targetMode === 'specific' ? 'Specific target' : 'General area';

let content;
let damageFormula = null;
let damageLink = '';

if (!canThrow) {
  content = `
    <div class="gurps-throwing-results">
      <h2>Throwing: ${htmlEscape(data.objectName)}</h2>
      <p><strong>${htmlEscape(actor.name)}</strong> cannot normally throw this object.</p>
      <ul>
        <li><strong>Object weight:</strong> ${fmt(data.weight)} lb</li>
        <li><strong>Actual Basic Lift:</strong> ${fmt(data.bl)} lb (${htmlEscape(data.blSource)})</li>
        <li><strong>Maximum throwable weight:</strong> ${fmt(maxThrowable)} lb (8 x BL)</li>
      </ul>
      <p><em>Skill bonuses affect throwing distance, not whether the object can be lifted or thrown at all.</em></p>
    </div>
  `;
} else if (!distanceEntry) {
  content = `
    <div class="gurps-throwing-results">
      <h2>Throwing: ${htmlEscape(data.objectName)}</h2>
      <p>The object is within 8 x BL, but no distance-table row was found for effective weight ratio ${fmt(weightRatio)}.  Check the table embedded in the macro.</p>
    </div>
  `;
} else {
  const distance = distanceST * distanceEntry.modifier;
  const damageAdj = damageAdjustmentForWeight(data.weight, data.bl, parsedThrust.dice);
  const totalDamageAdjustment = damageAdj.adjustment + artDamagePerDie * parsedThrust.dice;
  damageFormula = formatDiceFormula(parsedThrust.dice, parsedThrust.adds + totalDamageAdjustment);
  const damageOtf = `${damageFormula} ${data.damageType}`;
  damageLink = globalThis.GURPS?.gurpslink ? GURPS.gurpslink(`[${damageOtf}]`, true) : `<code>${htmlEscape(damageOtf)}</code>`;

  const methodDetail = method.skillLevel
    ? `${method.label}-${method.skillLevel}`
    : method.label;

  const skillDistanceText = distanceStBonus === 0
    ? 'No skill ST bonus for distance'
    : `+${distanceStBonus} effective ST for distance`;

  const artDamageText = artDamagePerDie === 0
    ? 'No Throwing Art damage bonus'
    : `+${artDamagePerDie} per die from Throwing Art`;

  const attackModText = `${signed(targetModeMod)} target mode, ${signed(data.otherMod)} other`;

  content = `
    <div class="gurps-throwing-results">
      <h2>Throwing: ${htmlEscape(data.objectName)}</h2>
      <table>
        <tr><td><strong>Actor</strong></td><td>${htmlEscape(actor.name)}</td></tr>
        <tr><td><strong>ST / DX</strong></td><td>${fmt(data.st, 0)} / ${fmt(data.dx, 0)}</td></tr>
        <tr><td><strong>Actual Basic Lift</strong></td><td>${fmt(data.bl)} lb (${htmlEscape(data.blSource)})</td></tr>
        <tr><td><strong>Method</strong></td><td>${htmlEscape(methodDetail)}</td></tr>
        <tr><td><strong>Object weight</strong></td><td>${fmt(data.weight)} lb</td></tr>
        <tr><td><strong>Handling</strong></td><td>${htmlEscape(handedness)}</td></tr>
        <tr><td><strong>Distance ST</strong></td><td>${fmt(distanceST, 0)} (${htmlEscape(skillDistanceText)})</td></tr>
        <tr><td><strong>Distance BL</strong></td><td>${fmt(distanceBL)} lb</td></tr>
        <tr><td><strong>Weight ratio for distance</strong></td><td>${fmt(weightRatio)} – using table row ${fmt(distanceEntry.ratio)}</td></tr>
        <tr><td><strong>Distance modifier</strong></td><td>${fmt(distanceEntry.modifier)}</td></tr>
        <tr><td><strong>Maximum distance</strong></td><td>${fmt(distance)} yards</td></tr>
        <tr><td><strong>Attack roll</strong></td><td>${htmlEscape(targetModeLabel)}; final target ${fmt(attackTarget, 0)} (${htmlEscape(attackModText)})</td></tr>
        <tr><td><strong>Damage band</strong></td><td>${htmlEscape(damageAdj.label)}</td></tr>
        <tr><td><strong>Throwing Art damage</strong></td><td>${htmlEscape(artDamageText)}</td></tr>
        <tr><td><strong>Damage</strong></td><td>${htmlEscape(data.thrust)} → ${damageLink}</td></tr>
      </table>
      <p><em>Requires an Attack manoeuvre.  If the object is not already in hand, take the required Ready manoeuvre(s) first.  A fragile object or thrown character takes the same amount of damage it inflicts, rolled separately.</em></p>
    </div>
  `;
}

await ChatMessage.create({
  user: game.user.id,
  speaker: ChatMessage.getSpeaker({ actor, token }),
  content,
});

if (!canThrow || !distanceEntry) return;

if (data.rollAttack) {
  await rollAttack(actor, token, method, targetModeMod, data.otherMod, attackTarget);
}

if (data.rollDamage && damageFormula) {
  const damageOtf = `${damageFormula} ${data.damageType}`;
  if (globalThis.GURPS?.executeOTF) {
    await GURPS.executeOTF(damageOtf, false, null, actor);
  } else {
    await new Roll(damageFormula).toMessage({
      speaker: ChatMessage.getSpeaker({ actor, token }),
      flavor: `Thrown object damage (${data.damageType})`,
    });
  }
}
```

## Toggle Reeling (or Exhausted)
**Deprecated** -- just select the tokens and run the appropriate chat command: `/st t reeling` or `/st t exhausted`.

Type: Script

Contributor: Nick Coffin, PI

Description: For all selected tokens, flip the status of Reeling -- i.e., if reeling is currently on, turn it off; if off, turn it on.

```js
let effect = 'reeling' // change 'reeling' to 'exhausted' if needed

// for each selected token
for (let token of canvas.tokens.controlled) {
 let flag = token.actor.data.data.conditions[effect]

 // flip the effect
 token.actor.toggleEffectByName(effect, !flag)
}
```