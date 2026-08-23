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

## Spell and Power Casting Assistant
Type: Script

Contributor: Farmeroz (Discord)

Description: The GGA Spell / Power Casting Assistant helps run spells, powers, RPM effects, threshold magic, and similar actor-sheet abilities in GURPS Game Aid for Foundry VTT.

#### User Guide2  **Read This Before Installing or Using!**

_This macro has a lot of options, so please read the below thoroughly to understand how to use it._

 GGA Spell / Power Casting Assistant v1.2.5 Guide

Type: Script Macro  
For: GURPS Game Aid for Foundry VTT  
Status: Full unified release package with consolidated documentation

 Purpose

The GGA Spell / Power Casting Assistant helps run spells, powers, RPM effects, threshold magic, and similar actor-sheet abilities in GURPS Game Aid for Foundry VTT.

It provides:

- spell, power, and relevant skill browsing
- actor-sheet metadata display
- FP, HP, Energy Reserve, Powerstone, Threshold, Tally, and custom Resource Tracker handling
- cost and energy calculation
- standard spell skill cost reduction where appropriate
- critical success free-cost handling
- failure and critical failure spend policies
- linked melee and ranged attack support
- Innate Attack skill support
- native GGA damage follow-on support
- first-pass scaled damage
- parsed/custom damage output
- practical HP healing and FP recovery output
- RollTable helper buttons
- GGA PDF page-reference links
- PRECONFIG favourite/profile support
- RPM / Power profile parsing

The macro reuses GGA’s own spell, skill, attack, damage, PDF reference, RollTable, and chat-card behaviour wherever practical.  It does not ship official spell text, spell rules, damage tables, critical tables, or book content.

 Installation

1. Create a new Foundry macro.
2. Set the macro type to **Script**.
3. Paste in `GGA_Spell_Power_Casting_Assistant_v1_2_5.js`.
4. Save.
5. Select a token with spells, powers, or relevant skills.
6. Run the macro.

The `.txt` file contains the same source and is provided as a fallback for systems that handle `.js` downloads cautiously.

 Basic workflow

1. Select a token.
2. Run the macro.
3. Search or filter the actor’s spells, powers, or power-relevant skills.
4. Select the spell, power, or activation skill.
5. Review metadata and page references.
6. Enter base energy or cost.
7. Choose whether to apply standard skill-based cost reduction.
8. Assign final cost across FP, HP, Energy Reserve, Powerstone, Threshold, Tally, or other Resource Trackers.
9. Roll the activation spell or skill.
10. Resolve linked attack or Innate Attack skill if applicable.
11. Roll native, scaled, or parsed/custom damage if applicable.
12. Apply healing or FP recovery output if applicable.

 Interface overview

The dialogue is organised around the following work areas:

 Spell / power selection

Use the browser and filters to find actor spells, spell-like powers, or relevant power/RPM skills.  The selection panel shows useful actor-sheet metadata, including level, class, college, cost, casting time, duration, resistance, and page reference.

 Cost and resources

Set the base cost or energy, apply optional skill reduction, and assign the final cost across available actor resources.

 Linked attack and damage

Choose a linked ranged attack, melee attack, or attack skill where appropriate.  The macro can then roll the linked attack and damage after the casting/activation roll succeeds.

 Healing and recovery output

For healing and FP recovery spells or powers, choose the effect type, amount, and recipient behaviour.

 RPM / Power parser

Paste RPM or power profile text, parse it, and apply the extracted values to the assistant.  Parsed values can also be copied into a PRECONFIG favourite.

 Resource handling

The macro distinguishes ordinary expendable resources from Threshold/Tally-style accumulators.

 Ordinary resources

Ordinary resources spend downward:

- FP
- HP
- Energy Reserve
- Powerstones
- ordinary custom Resource Trackers

Example:

```text
FP: 12 → 8
```

 Threshold / Tally resources

Threshold-like resources build upward.  For these, `value` is the current tally and `max` is treated as the threshold limit.

Example:

```text
Threshold: 5 → 38
```

If the post-cast tally exceeds the limit, the summary offers a Threshold/Calamity table button and adds the overage to the table roll.

Example:

```text
Current tally: 8
Limit: 10
Cost: 5
New tally: 13
Over limit by: 3
Threshold/Calamity table modifier: +3
```

Detection is name/path-based.  A Resource Tracker with a name such as `Threshold`, `Tally`, or `Calamity` will be treated as a threshold-style accumulator.

 Cost handling

The macro can detect simple cost ranges from actor spell data, such as:

```text
1 to 4
1-3
1 to Magery
```

Where the limit is numeric, the macro can warn when a base cost is outside the range.  Where the limit is non-numeric, it warns less aggressively and leaves final judgement to the GM/player.

For standard spells, skill-based cost reduction can be enabled.  For RPM/threshold-style profiles, the parser disables standard spell skill reduction by default so parsed energy remains intact unless deliberately changed.

 Criticals and failure policies

The macro can:

- make critical success cost free
- spend nothing, one point, or full calculated cost on ordinary failure
- spend nothing, one point, or full calculated cost on critical failure
- show configured RollTable buttons for spell critical success/failure
- show configured RollTable buttons for attack critical success/failure
- show a Threshold/Calamity table button only when a threshold-style tally exceeds its limit

RollTable contents must already exist in your world.

 Linked attacks

The macro can link a spell or power to:

- a ranged attack
- a melee attack
- an Innate Attack skill
- another attack-relevant skill

Native actor attacks can provide GGA damage follow-ons such as:

```text
D:"Lightning"
```

Skill-based linked attacks roll as skill rolls, for example:

```text
[S:"Innate Attack (Beam)"]
```

If the same Innate Attack skill is selected as both the activation roll and linked attack roll, the macro reuses the activation roll instead of rolling the same skill twice.

 Damage output

The macro can use three damage routes:

1. **Parsed/custom damage formula** – highest priority when filled.
2. **Scaled linked-attack damage** – for simple parseable actor attack strings.
3. **Native GGA damage follow-on** – fallback, such as `D:"Lightning"`.

Custom parsed damage examples:

```text
4d+2 burn
3d cr ex
2d cor
```

If the custom damage field is filled and damage rolling is enabled, it takes priority over scaled or native linked-attack damage.  Clear the custom damage field to return to actor-sheet/native linked-attack behaviour.

 Healing and recovery output

The macro has practical first-pass support for HP healing and FP recovery.

It can infer common cases:

- Major Healing: HP healing based on base cost
- Minor Healing: HP healing based on base cost
- Lend Energy: FP recovery based on base cost
- Lend Vitality: HP healing based on base cost

It can apply output to selected or targeted recipient tokens.  Self/caster application is off by default but can be enabled.

If a recipient is already at maximum HP or FP, the macro posts a no-change message.

 Page references

Actor spell page references such as:

```text
M91, B248
M196
```

render as inline clickable reference text using GGA’s `PDF:` OtF behaviour where available.

They are clickable spans rather than HTML anchors, preserving the browser-navigation fix from v1.0.1.

 RPM / Power Profile Parser

 What the parser does

The parser turns pasted RPM or power-profile text into assistant settings.  It can populate:

- title/name
- base energy/cost
- resource split
- threshold/tally resource preference
- custom damage formula
- healing/recovery output
- PRECONFIG favourites

It is a helper, not a rules-construction engine.

 Good input examples

 RPM damage profile

```text
Power of Auri
Spell Effects: Greater Destroy Matter.
Inherent Modifiers: Damage, External Burning.
Typical Casting: Greater Destroy Matter (5) + Damage, External Burning 4d+2 (2). 33 energy (11×3).
```

Expected extracted values:

```text
Cost: 33
Damage: 4d+2 burn
```

 Simple power profile

```text
Psychic Burst
Cost: 8
Damage: 2d cr
```

Expected extracted values:

```text
Cost: 8
Damage: 2d cr
```

 Healing profile

```text
Restore Vitality
Cost: 5
Effect: Heal 5 HP
```

Expected extracted values:

```text
Cost: 5
Effect: Heal HP
Amount: 5
```

 FP recovery profile

```text
Lend Energy
Cost: 6
Restore 6 FP
```

Expected extracted values:

```text
Cost: 6
Effect: Restore FP
Amount: 6
```

 Parser workflow

1. Select the actor.
2. Select the closest spell, power, ritual, or activation skill.
3. Paste the RPM/power text.
4. Click **Parse and apply profile**.
5. Review parsed cost, damage, effect output, and resource split.
6. Cast, or copy a PRECONFIG favourite.

 Threshold preference

For RPM/ritual-looking text, v1.2.5 should prefer a Threshold/Tally/Calamity-like resource over default FP.  The parser looks for signs such as:

- RPM
- ritual
- threshold
- tally
- calamity
- Greater/Lesser effects
- Typical Casting

If the first resource row is still the ordinary default FP/HP pool, the parser may replace it with Threshold/Tally.  If you have already selected a custom non-FP resource, the parser is more conservative unless the text explicitly says Threshold/Tally/Calamity.

 Innate Attack skill workflow

For actors that do not have a separate ranged/melee attack entry, use an Innate Attack skill as the linked attack.

Workflow:

1. Select the actor.
2. Select the RPM/power activation skill.
3. Paste and parse the profile.
4. Select `Innate Attack (...)` as the linked attack.
5. Ensure custom parsed damage is filled.
6. Cast.

The macro will roll activation, roll Innate Attack unless it was already the same activation roll, then roll custom parsed damage on success.

 Profiles and favourites

The `PRECONFIG` block near the top of the macro can make a favourite version of a spell, power, RPM profile, or threshold effect.

Use:

```js
showDialog: true
```

for a prefilled dialogue.

Use:

```js
showDialog: false
```

for a silent favourite macro after testing.

The dialogue includes:

- **Copy current PRECONFIG block**
- **Copy parsed PRECONFIG**

These helpers generate copy-paste configuration blocks for duplicate macros.

 Suggested first tests

1. Major Healing with base cost 4 and healing output.
2. Minor Healing with base cost 3.
3. Lend Energy with FP recovery.
4. Lightning with linked attack, scaled damage, and critical hit table.
5. Fireball with linked attack where available.
6. RPM/threshold profile with parsed cost and custom damage.
7. RPM/threshold profile using a Threshold/Tally tracker.
8. Innate Attack skill with custom parsed damage.
9. PRECONFIG favourite with `showDialog: true`.
10. PRECONFIG favourite with `showDialog: false`.

 Known limits

- This is a table helper, not a complete spell-rules engine.
- The parser is conservative and works best with clear text.
- The parser does not create or edit actor-sheet spells, skills, or attacks.
- The parser does not validate full RPM construction legality.
- Damage scaling works only with simple parseable actor damage strings.
- Custom parsed damage must be GGA-friendly.
- Healing/recovery is practical HP/FP handling, not a complete healing spell rules engine.
- Magery limits, charging time, and spell-specific exceptions remain GM/player judgement points.
- Threshold/Tally detection is name/path-based.
- World-specific RollTables may still require GM judgement about exact modifier handling.

### The Macro2

```js
/*
GGA Spell / Power Casting Assistant v1.2.6
Type: Script Macro
For: GURPS Game Aid for Foundry VTT

Purpose:
A working release for selecting a spell/power, rolling the casting
spell/skill through GGA, spending FP/HP/ER/resource trackers, optionally rolling
a linked melee/ranged attack, optionally triggering or scaling damage, applying
healing/recovery output, and exporting favourite PRECONFIG profiles.

Design notes:
- Reuses GGA spell, attack, and damage OtFs instead of recreating damage logic.
- Spell objects are treated as casting/cost metadata.
- Melee/ranged attacks are treated as delivery/damage objects.
- Cost/rule handling is configurable and deliberately visible to the user.
- This macro does not ship official spell text, damage tables, or roll tables.
- v1.1 added RPM / Power Profile parsing helpers on top of the stable v1.0.1 release.
- v1.2 adds parser-to-resource sync and Innate Attack skill support as linked attack skills.
- v1.2.1 prevents duplicate skill rolls when the same skill is selected as both activation and linked attack.
- v1.2.3 fixes Threshold/Tally table modifiers so overage is added to the roll rather than subtracted.
- v1.2.5 improves RPM/threshold parser resource preference so threshold-like profiles prefer a threshold/tally tracker even when FP was the default source.
- v1.2.6 adds fixed and dice-based healing/recovery expressions from manual entry, PRECONFIG, parser text, or common sheet note/OtF fields, and fixes the auto-amount checkbox state.
*/

// ==================================================
// USER CONFIGURATION
// ==================================================

const CONFIG = {
  title: "GGA Spell / Power Casting Assistant v1.2.6",

  defaultCost: 1,
  defaultApplySkillCostReduction: true,
  criticalSuccessMakesCostFree: true,

  // Failure spend policies:
  // "none"  = spend nothing on failure
  // "full"  = spend the calculated cost on failure
  // "one"   = spend 1 point on failure, limited by calculated cost
  defaultFailureCostPolicy: "none",
  defaultCriticalFailureCostPolicy: "full",

  // Attack/damage workflow defaults.
  defaultAutoRollLinkedAttack: false,
  defaultAutoRollDamageFollowOn: false,
  defaultScaleDamageFromEnergy: true,

  // Healing/recovery output.  This is intentionally a lightweight helper, not a full healing rules engine.
  defaultCreateEffectOutput: true,
  // When true, ordinary healing/recovery entries infer amount from spell/base cost.
  // Explicit PRECONFIG, parser, manual, or sheet formulas turn this off automatically.
  defaultAutoEffectAmount: true,
  defaultAutoApplyEffectOutput: false,
  // Default false because many healing/recovery spells should not affect the caster under RAW.
  // Enable in the dialogue for powers, house rules, or effects that can affect self.
  defaultAllowSelfEffectRecipient: false,

  // When true, the first resource split row tracks calculated cost until the user edits resource split manually.
  defaultAutoSyncResourceSplit: true,

  // Warn before rolling when a numeric cost range such as "1 to 4" is exceeded.
  warnWhenCostOutsideDetectedRange: true,

  // Warn before rolling if the resource split assigns more than the final calculated cost.
  warnWhenResourceSplitExceedsCost: true,

  // If true, exact name matches are selected before fuzzy matches.
  preferExactAttackNameMatch: true,

  // Default roll tables by name. Blank means no default.
  defaultCriticalSuccessTable: "",
  defaultCriticalFailureTable: "Critical Spell Failure Table",
  defaultThresholdTable: "Threshold Calamity Table",
  defaultAttackCriticalSuccessTable: "Critical Hit Table",
  defaultAttackCriticalFailureTable: "Critical Miss Table",

  // Show system paths in lists while debugging.
  showPaths: false,

  // Page references render as inline hyperlink-style spans and use the native GGA PDF: OtF where available.  No href is used, to avoid browser-tab navigation side effects.
  showReferenceButtons: true,

  debug: true,

  // Include skill-based attack rolls such as Innate Attack in the linked attack dropdown.
  includeSkillAttackRolls: true,

  // Include power/RPM-relevant skills in the main spell/power browser so actors without spell entries can still use the assistant.
  includePowerSkillsInBrowser: true,

  waitAfterRollMs: 700
};

/*
Preconfigured / favourite mode.

Use this to make a dedicated macro copy for a favourite spell or power.  Leave
PRECONFIG.enabled false for the normal browser/dialogue mode.

Examples:
- Lightning favourite: set spellName "Lightning", baseCost 4, linkedAttackName
  "Lightning", rollLinkedAttack true, rollDamageFollowOn true, and
  scaleDamageFromEnergy true.
- Major Healing favourite: set spellName "Major Healing", baseCost 4,
  effectType "heal-hp", effectAmount "auto", and no linked attack.

Special values:
- baseCost: "auto", "min", "max", number, or blank.
- effectType: "auto", "none", "heal-hp", or "restore-fp".
- effectAmount: "auto", number, dice formula such as "1d-3!", or a full
  GGA-style recovery command such as "/hp +1d-3!" or "/fp +1d!".
- resourceDefaults amount: "auto" means use the calculated final cost for the
  first matching row; later rows default to 0 unless given a number.
*/
const PRECONFIG = {
  enabled: false,
  title: "",
  showDialog: true,

  spellName: "",
  initialSearch: "",
  initialFilter: "all",

  baseCost: "auto",
  applySkillReduction: null,
  criticalSuccessMakesCostFree: null,
  failureCostPolicy: "",
  criticalFailureCostPolicy: "",

  linkedAttackName: "",
  rollLinkedAttack: null,
  rollDamageFollowOn: null,
  scaleDamageFromEnergy: null,

  // Optional free-form damage/effect profile support.
  // customDamageFormula examples: "4d+2 burn", "3d cr ex".
  // The assistant wraps it as a GGA damage OtF when auto damage is enabled.
  customDamageFormula: "",
  parserText: "",

  createEffectOutput: null,
  effectType: "auto",
  effectAmount: "auto",
  autoApplyEffectOutput: null,
  allowSelfEffectRecipient: null,

  resourceDefaults: [
    { name: "FP", amount: "auto" },
    { name: "", amount: 0 },
    { name: "", amount: 0 },
    { name: "", amount: 0 }
  ],

  criticalSuccessTable: "",
  criticalFailureTable: "",
  attackCriticalSuccessTable: "",
  attackCriticalFailureTable: "",
  thresholdTable: ""
};

if (PRECONFIG.enabled && PRECONFIG.title) {
  CONFIG.title = PRECONFIG.title;
}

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

if (!globalThis.GURPS?.executeOTF) {
  ui.notifications.warn("GGA executeOTF was not found.");
  return;
}

// ==================================================
// HELPERS
// ==================================================

function log(...args) {
  if (CONFIG.debug) console.log(`${CONFIG.title}:`, ...args);
}

function escapeHtml(value) {
  return String(value ?? "").replace(/[&<>\"']/g, ch => ({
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

function wait(ms) {
  return new Promise(resolve => setTimeout(resolve, ms));
}

function toNumber(value, fallback = 0) {
  const n = Number(value);
  return Number.isFinite(n) ? n : fallback;
}

function quoteForOtf(value) {
  return String(value ?? "").replace(/\\/g, "\\\\").replace(/"/g, '\\"');
}

function parsePageRefs(raw) {
  const text = String(raw ?? "").trim();
  if (!text) return [];

  const refs = [];
  const seen = new Set();

  const urls = text.match(/https?:\/\/[^\s,;]+/gi) ?? [];
  for (const url of urls) {
    const key = `url:${url}`;
    if (!seen.has(key)) {
      seen.add(key);
      refs.push({ type: "url", ref: url, label: "Link" });
    }
  }

  // Common GURPS/GGA page refs: B248, M91, P145, HT12, etc.
  const pageRefs = text.match(/\b[A-Z]{1,5}\s*\d+[A-Z]?\b/g) ?? [];
  for (const ref of pageRefs) {
    const clean = ref.replace(/\s+/g, "").toUpperCase();
    const key = `pdf:${clean}`;
    if (!seen.has(key)) {
      seen.add(key);
      refs.push({ type: "pdf", ref: clean, label: clean });
    }
  }

  return refs;
}

function referenceLinksHtml(raw, className = "gga-spell-ref-link") {
  const text = String(raw ?? "").trim();
  if (!text) return "-";
  if (!CONFIG.showReferenceButtons) return escapeHtml(text);

  const refRegex = /https?:\/\/[^\s,;]+|\b[A-Z]{1,5}\s*\d+[A-Z]?\b/gi;
  let result = "";
  let lastIndex = 0;

  text.replace(refRegex, (match, offset) => {
    result += escapeHtml(text.slice(lastIndex, offset));

    if (/^https?:\/\//i.test(match)) {
      result += `<span role="button" tabindex="0" class="${className}" data-ref-type="url" data-ref="${escapeHtml(match)}" style="color: var(--color-text-hyperlink, #3a8fd9); text-decoration: underline; cursor: pointer;">${escapeHtml(match)}</span>`;
    } else {
      const clean = match.replace(/\s+/g, "").toUpperCase();
      result += `<span role="button" tabindex="0" class="${className}" data-ref-type="pdf" data-ref="${escapeHtml(clean)}" style="color: var(--color-text-hyperlink, #3a8fd9); text-decoration: underline; cursor: pointer;">${escapeHtml(match)}</span>`;
    }

    lastIndex = offset + match.length;
    return match;
  });

  result += escapeHtml(text.slice(lastIndex));
  return result;
}

// Backwards-compatible name for older internal calls.  v1.0 renders inline hyperlinks, not separate buttons.
function referenceButtonsHtml(raw, className = "gga-spell-ref-link") {
  return referenceLinksHtml(raw, className);
}

async function openPageReference(refType, ref) {
  if (!ref) return;

  if (refType === "url") {
    window.open(ref, "_blank", "noopener");
    return;
  }

  const otf = `[PDF:${quoteForOtf(ref)}]`;

  try {
    await GURPS.executeOTF(otf, false, {
      shiftKey: false,
      ctrlKey: false,
      altKey: false,
      metaKey: false,
      data: {}
    }, actor);
  } catch (err) {
    console.error(`${CONFIG.title} page reference failed:`, err);
    ui.notifications.warn(`Could not open page reference ${ref}.`);
  }
}


function getFormElement(html) {
  if (html instanceof HTMLElement) return html;
  if (html?.[0] instanceof HTMLElement) return html[0];
  if (html?.element instanceof HTMLElement) return html.element;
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

function safeClone(value, depth = 5, seen = new WeakSet()) {
  if (value === null || ["string", "number", "boolean"].includes(typeof value)) return value;
  if (typeof value === "undefined") return "[undefined]";
  if (typeof value === "function") return "[Function]";
  if (typeof value !== "object") return String(value);

  if (seen.has(value)) return "[Circular]";
  seen.add(value);

  if (depth <= 0) {
    if (Array.isArray(value)) return `[Array(${value.length})]`;
    return "[Object]";
  }

  if (Array.isArray(value)) {
    return value.slice(0, 80).map(v => safeClone(v, depth - 1, seen));
  }

  const out = {};
  for (const [key, child] of Object.entries(value).slice(0, 160)) {
    out[key] = safeClone(child, depth - 1, seen);
  }
  return out;
}

function collectNamedObjects(root, basePath = "") {
  const out = [];
  const seen = new WeakSet();

  function visit(obj, path, depth) {
    if (!obj || typeof obj !== "object") return;
    if (seen.has(obj)) return;
    seen.add(obj);
    if (depth > 10) return;

    if (typeof obj.name === "string" && obj.name.trim()) {
      out.push({
        name: obj.name,
        path,
        object: obj
      });
    }

    for (const [key, value] of Object.entries(obj)) {
      if (!value || typeof value !== "object") continue;
      visit(value, path ? `${path}.${key}` : key, depth + 1);
    }
  }

  visit(root, basePath, 0);
  return out.sort((a, b) => a.name.localeCompare(b.name));
}

function isLikelyTracker(obj) {
  if (!obj || typeof obj !== "object") return false;

  const hasValue = Object.prototype.hasOwnProperty.call(obj, "value");
  const hasMax = Object.prototype.hasOwnProperty.call(obj, "max");
  const hasName = !!obj.name || !!obj.alias || !!obj.label;

  return hasName && hasValue && hasMax;
}

function trackerName(obj, path) {
  return obj.name || obj.alias || obj.label || path;
}

function resourceValue(obj) {
  if (!obj || typeof obj !== "object") return null;

  const raw = obj.value ?? obj.current ?? obj.points ?? obj.score;
  const max = obj.max ?? obj.maximum ?? obj.value;
  const min = obj.min ?? obj.minimum ?? 0;

  if (!Number.isFinite(Number(raw))) return null;

  return {
    value: Number(raw),
    max: Number.isFinite(Number(max)) ? Number(max) : Number(raw),
    min: Number.isFinite(Number(min)) ? Number(min) : 0
  };
}

function makeSource({ name, kind, path, object, priority = 50 }) {
  const values = resourceValue(object);
  if (!values) return null;

  return {
    name,
    kind,
    path,
    value: values.value,
    max: values.max,
    min: values.min,
    object,
    priority
  };
}

function collectResourceSources(actor) {
  const sources = [];

  const hp = makeSource({
    name: "HP",
    kind: "attribute",
    path: "HP",
    object: actor.system?.HP,
    priority: 20
  });

  const fp = makeSource({
    name: "FP",
    kind: "attribute",
    path: "FP",
    object: actor.system?.FP,
    priority: 10
  });

  if (fp) sources.push(fp);
  if (hp) sources.push(hp);

  const seen = new WeakSet();

  function visit(obj, path, depth) {
    if (!obj || typeof obj !== "object") return;
    if (seen.has(obj)) return;
    seen.add(obj);
    if (depth > 10) return;

    if (isLikelyTracker(obj)) {
      const record = makeSource({
        name: trackerName(obj, path),
        kind: "tracker",
        path,
        object: obj,
        priority: path.startsWith("additionalresources.tracker") ? 30 : 60
      });

      if (record) sources.push(record);
    }

    for (const [key, value] of Object.entries(obj)) {
      if (!value || typeof value !== "object") continue;
      visit(value, path ? `${path}.${key}` : key, depth + 1);
    }
  }

  visit(actor.system?.additionalresources, "additionalresources", 0);

  const unique = [];
  const keys = new Set();

  for (const source of sources.sort((a, b) => a.priority - b.priority || a.name.localeCompare(b.name))) {
    const key = `${normalise(source.name)}|${source.path}`;
    if (keys.has(key)) continue;
    keys.add(key);
    unique.push(source);
  }

  return unique;
}


function isLikelyAttackSkill(entry) {
  const name = normalise(entry?.name);
  const path = normalise(entry?.path);
  return /innate\s+attack|throwing\s+art|throwing\s+skill/.test(`${name} ${path}`);
}

function isLikelyPowerBrowserSkill(entry) {
  const name = normalise(entry?.name);
  const path = normalise(entry?.path);
  return CONFIG.includePowerSkillsInBrowser && /innate\s+attack|thaumatology|ritual\s+magic|ritual\s+path|path\s+of|symbol\s+drawing|body\s+control|breath\s+control|mental\s+strength/.test(`${name} ${path}`);
}

function asPowerSkillEntry(entry) {
  const cloned = {
    ...(entry.object ?? {}),
    name: entry.name,
    class: entry.object?.class || "Skill / Power",
    college: entry.object?.college || "Power/RPM",
    cost: entry.object?.cost || "Varies",
    maintain: entry.object?.maintain || "-",
    duration: entry.object?.duration || "-",
    casttime: entry.object?.casttime || "-",
    pageref: entry.object?.pageref || entry.object?.reference || "",
    level: entry.object?.level ?? entry.object?.import ?? entry.object?.relativelevel ?? 0
  };

  return {
    ...entry,
    sourceKind: "skill",
    object: cloned
  };
}

function preferParsedResourceSource(root, parsed) {
  const sourceSelect = root.querySelector("#source-1");
  if (!sourceSelect || !sources.length) return;

  const raw = normalise(parsed?.raw ?? "");
  const looksRpm = !!(parsed?.greaterEffects?.length || parsed?.lesserEffects?.length || parsed?.typicalCasting || /(^|[^a-z])rpm([^a-z]|$)|ritual|threshold|tally|calamity/.test(raw));

  function findSource(patterns, { preferThresholdLimit = false } = {}) {
    const matches = sources
      .map((source, index) => ({ source, index }))
      .filter(row => patterns.some(pattern => pattern.test(`${row.source.name} ${row.source.path}`)));

    if (preferThresholdLimit) {
      const withLimit = matches.find(row => Number(row.source.max) > Number(row.source.min ?? 0));
      if (withLimit) return withLimit.index;
    }

    return matches.length ? matches[0].index : -1;
  }

  const current = sourceSelect.value;
  const currentSource = current !== "" ? sources[Number(current)] : null;
  const currentText = normalise(`${currentSource?.name ?? ""} ${currentSource?.path ?? ""}`);
  const currentIsDefaultSpendPool = !currentSource || /(^|[^a-z])fp([^a-z]|$)|fatigue|(^|[^a-z])hp([^a-z]|$)/.test(currentText);
  const currentIsThresholdLike = currentSource ? isThresholdLikeSource(currentSource) : false;

  // RPM/ritual profiles usually use Threshold/Tally in this workflow.  Prefer a
  // threshold-like tracker even if FP was preselected as the normal default,
  // but avoid overwriting an already selected non-FP custom pool unless the
  // pasted text explicitly says Threshold/Tally/Calamity.
  const forceThreshold = /threshold|tally|calamity/.test(raw);
  const shouldPreferThreshold = (forceThreshold || looksRpm) && !currentIsThresholdLike && (forceThreshold || currentIsDefaultSpendPool);

  if (shouldPreferThreshold && sources.length) {
    const thresholdIndex = findSource([/threshold/i, /tally/i, /calamity/i], { preferThresholdLimit: true });
    if (thresholdIndex >= 0) {
      sourceSelect.value = String(thresholdIndex);
      return;
    }
  }

  if (!currentSource) {
    const fpIndex = findSource([/(^|[^a-z])fp([^a-z]|$)/i, /fatigue/i]);
    if (fpIndex >= 0) sourceSelect.value = String(fpIndex);
  }
}

function forceFirstResourceToCalculatedCost(root) {
  const amount1 = root.querySelector("#amount-1");
  if (!amount1) return;
  amount1.dataset.autoSync = "true";
  syncFirstResourceToCalculatedCost(root, true);
}

function sourceOptionList(sources, selectedIndex = "") {
  const blank = `<option value="">None</option>`;
  return blank + sources.map((source, index) => {
    const selected = String(index) === String(selectedIndex) ? "selected" : "";
    const path = CONFIG.showPaths ? ` [${source.path}]` : "";
    return `<option value="${index}" ${selected}>${escapeHtml(source.name)} — ${source.value}/${source.max}${path}</option>`;
  }).join("");
}

function attackOptionList(attacks, selectedIndex = "") {
  const blank = `<option value="">None</option>`;
  return blank + attacks.map((attack, index) => {
    const selected = String(index) === String(selectedIndex) ? "selected" : "";
    const mode = attack.kind === "ranged" ? "R" : (attack.kind === "skill" ? "S" : "M");
    const damage = attack.object?.damage ? `, ${attack.object.damage}` : (attack.kind === "skill" ? ", skill roll" : "");
    const level = typeof attack.object?.level !== "undefined" ? ` (${attack.object.level})` : "";
    const path = CONFIG.showPaths ? ` [${attack.path}]` : "";
    return `<option value="${index}" ${selected}>${escapeHtml(mode + ":" + attack.name + level + damage + path)}</option>`;
  }).join("");
}

function tableOptionList(tables, selectedName = "") {
  const blankSelected = !selectedName ? "selected" : "";
  const blank = `<option value="" ${blankSelected}>None</option>`;
  return blank + tables.map(table => {
    const selected = table.name === selectedName ? "selected" : "";
    return `<option value="${escapeHtml(table.id)}" ${selected}>${escapeHtml(table.name)}</option>`;
  }).join("");
}

function findTableById(id) {
  if (!id) return null;
  return game.tables.get(id) ?? null;
}

function getSpellLevel(spell) {
  return toNumber(spell?.object?.level ?? spell?.object?.import, 0);
}

function getSpellClass(spell) {
  return String(spell?.object?.class ?? "");
}

function getSpellCollege(spell) {
  const c = spell?.object?.college;
  if (Array.isArray(c)) return c.join(", ");
  return String(c ?? "");
}

function parseCostHint(costText) {
  const text = String(costText ?? "");
  const match = text.match(/\d+/);
  return match ? Number(match[0]) : CONFIG.defaultCost;
}

function parseCostBounds(costText) {
  const text = String(costText ?? "").trim();
  if (!text) return null;

  // Safe numeric ranges, e.g. "1 to 4", "1-3", "6 or 10".
  // Avoid treating formulas such as "2-2xMagery" or "1-Magery" as bounded ranges.
  let match = text.match(/(\d+)\s+to\s+(\d+)\b/i);
  if (!match) match = text.match(/(\d+)\s*-\s*(\d+)\b(?!\s*[x×])/i);
  if (!match) match = text.match(/(\d+)\s+or\s+(\d+)\b/i);

  if (!match) return null;

  const a = Number(match[1]);
  const b = Number(match[2]);
  if (!Number.isFinite(a) || !Number.isFinite(b)) return null;

  return {
    min: Math.min(a, b),
    max: Math.max(a, b),
    text
  };
}

function costIsVariable(costText) {
  const text = normalise(costText);
  return /\bto\b|\bor\b|\d\s*-\s*\d|magery|varies|per/.test(text);
}

function standardSpellCostReduction(level) {
  // Toggleable helper for the common Basic/Magic spell-skill reduction.
  if (level >= 20) return 2;
  if (level >= 15) return 1;
  return 0;
}

function calculateBaseCost({ enteredCost, applyReduction, spell }) {
  const base = Math.max(toNumber(enteredCost, 0), 0);
  const reduction = applyReduction ? standardSpellCostReduction(getSpellLevel(spell)) : 0;
  const final = Math.max(base - reduction, 0);
  return { base, reduction, final };
}

function attackMatchesSpell(attack, spell) {
  const a = normalise(attack.name);
  const s = normalise(spell.name);
  if (!a || !s) return 0;
  if (a === s) return 100;
  if (a.includes(s) || s.includes(a)) return 70;

  const spellWords = s.split(/\s+/).filter(w => w.length >= 4);
  const attackWords = new Set(a.split(/\s+/).filter(w => w.length >= 4));
  const shared = spellWords.filter(w => attackWords.has(w)).length;
  return shared ? 30 + shared : 0;
}

function bestLinkedAttackIndex(spell, attacks) {
  let best = { index: "", score: 0 };

  attacks.forEach((attack, index) => {
    const score = attackMatchesSpell(attack, spell);
    if (score > best.score) best = { index, score };
  });

  return best.score > 0 ? best.index : "";
}


function findIndexByName(items, wantedName, getName = item => item?.name) {
  const wanted = normalise(wantedName);
  if (!wanted) return "";

  const exact = items.findIndex(item => normalise(getName(item)) === wanted);
  if (exact >= 0) return exact;

  const contains = items.findIndex(item => normalise(getName(item)).includes(wanted));
  if (contains >= 0) return contains;

  const reverseContains = items.findIndex(item => wanted.includes(normalise(getName(item))));
  if (reverseContains >= 0) return reverseContains;

  return "";
}

function configuredValue(value, fallback) {
  return value === null || typeof value === "undefined" || value === "" ? fallback : value;
}

function configuredBool(value, fallback) {
  return typeof value === "boolean" ? value : fallback;
}

function resolveConfiguredBaseCost(spell) {
  const raw = PRECONFIG.enabled ? PRECONFIG.baseCost : "auto";
  const text = normalise(raw);
  const bounds = parseCostBounds(spell?.object?.cost);

  if (raw === "" || text === "auto") return spell ? parseCostHint(spell.object?.cost) : CONFIG.defaultCost;
  if (text === "min" && bounds) return bounds.min;
  if (text === "max" && bounds) return bounds.max;

  const n = Number(raw);
  return Number.isFinite(n) ? Math.max(n, 0) : (spell ? parseCostHint(spell.object?.cost) : CONFIG.defaultCost);
}

function resolveConfiguredSpellIndex() {
  if (!PRECONFIG.enabled || !PRECONFIG.spellName) return spells.length ? 0 : "";
  const index = findIndexByName(spells, PRECONFIG.spellName);
  return index === "" ? (spells.length ? 0 : "") : index;
}

function resolveConfiguredAttackIndex(spell) {
  if (PRECONFIG.enabled && PRECONFIG.linkedAttackName) {
    const configured = findIndexByName(attacks, PRECONFIG.linkedAttackName);
    if (configured !== "") return configured;
  }
  return spell ? bestLinkedAttackIndex(spell, attacks) : "";
}

function resolveConfiguredSourceIndex(row, fallbackName = "") {
  const wanted = row?.name || fallbackName;
  if (!wanted) return "";

  const exact = sources.findIndex(source => normalise(source.name) === normalise(wanted));
  if (exact >= 0) return exact;

  const contains = sources.findIndex(source => normalise(source.name).includes(normalise(wanted)) || normalise(source.path).includes(normalise(wanted)));
  return contains >= 0 ? contains : "";
}

function resolveConfiguredAmount(row, calculatedFinal, isFirstAutoRow) {
  const raw = row?.amount;
  if (normalise(raw) === "auto") return isFirstAutoRow ? calculatedFinal : 0;
  const n = Number(raw);
  return Number.isFinite(n) ? Math.max(n, 0) : 0;
}

function resolveConfiguredTableName(configuredName, defaultName) {
  if (PRECONFIG.enabled && configuredName) return configuredName;
  return defaultName;
}

function damageCapability(attack) {
  if (!attack) return "No linked attack.";

  const damage = String(attack.object?.damage ?? "").trim();
  if (!damage) return attack.kind === "skill" ? "Skill roll only; use parsed/custom damage for output." : "Linked attack has no damage string.";

  const traits = [];
  if (damage.startsWith("+")) traits.push("variable/build-up");
  if (/\/\s*point/i.test(damage) || /\bper\b/i.test(damage)) traits.push("per-point");
  if (/\d+d/i.test(damage)) traits.push("dice");

  return traits.length ? `${damage} (${traits.join(", ")})` : damage;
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

function rollLooksLike(lastRoll, name) {
  if (!lastRoll) return false;
  return normalise(lastRoll.thing) === normalise(name) || String(lastRoll.chatthing ?? "").includes(name);
}

function getMessageIds() {
  return new Set(Array.from(game.messages ?? []).map(message => message.id));
}

function getNewMessages(beforeIds) {
  return Array.from(game.messages ?? []).filter(message => !beforeIds.has(message.id));
}

async function executeOtfAndCapture(otf, expectedName) {
  const beforeIds = getMessageIds();
  const beforeRoll = getLastRollForActorOrToken(actor, token);

  let executeResult = null;
  let executeError = null;

  try {
    GURPS.SetLastActor?.(actor);

    executeResult = await GURPS.executeOTF(otf, false, {
      shiftKey: false,
      ctrlKey: false,
      altKey: false,
      metaKey: false,
      data: {}
    }, actor);

    await wait(CONFIG.waitAfterRollMs);
  } catch (err) {
    executeError = err;
    console.error(`${CONFIG.title} OTF failed:`, err);
  }

  const afterRoll = getLastRollForActorOrToken(actor, token);
  const newMessages = getNewMessages(beforeIds);

  const rollChanged = !!afterRoll && afterRoll !== beforeRoll;
  const expectedRoll = rollLooksLike(afterRoll, expectedName);
  const messageCreated = newMessages.length > 0;

  return {
    otf,
    executeResult,
    executeError,
    beforeRoll,
    afterRoll,
    newMessages,
    rollChanged,
    expectedRoll,
    messageCreated,
    happened: expectedRoll || rollChanged || messageCreated
  };
}

function buildSpellOtf(spell) {
  return `[S:"${quoteForOtf(spell.name)}"]`;
}

function buildAttackOtf(attack) {
  if (attack.kind === "skill") return `[S:"${quoteForOtf(attack.name)}"]`;
  const prefix = attack.kind === "ranged" ? "R" : "M";
  return `[${prefix}:"${quoteForOtf(attack.name)}"]`;
}

function activationRollCanServeAsLinkedAttack(spell, attack) {
  if (!spell || !attack) return false;
  if (attack.kind !== "skill") return false;
  if (spell.sourceKind !== "skill") return false;

  const samePath = !!spell.path && !!attack.path && spell.path === attack.path;
  const sameName = normalise(spell.name) === normalise(attack.name);

  return samePath || sameName;
}

function buildDamageOtf(attack) {
  return `[D:"${quoteForOtf(attack.name)}"]`;
}

function formatDiceFormula(dice, adds, damageType) {
  const d = Math.max(Number(dice) || 0, 0);
  const a = Number(adds) || 0;
  const addText = a === 0 ? "" : (a > 0 ? `+${a}` : `${a}`);
  return `${d}d${addText} ${damageType}`.trim();
}

function buildScaledDamageOtf(attack, spell, energy) {
  const damage = String(attack?.object?.damage ?? "").trim();
  const n = Math.max(Math.floor(Number(energy) || 0), 1);
  if (!damage || n <= 1) return null;

  const variableDamage =
    damage.startsWith("+") ||
    /\/\s*point/i.test(damage) ||
    /\bper\b/i.test(damage) ||
    costIsVariable(spell?.object?.cost);

  if (!variableDamage) return null;

  const cleaned = damage
    .replace(/^\+\s*/, "")
    .replace(/\/\s*point.*$/i, "")
    .replace(/\bper\s+point.*$/i, "")
    .trim();

  const match = cleaned.match(/^(\d*)d([+-]\d+)?\s+(.+)$/i);
  if (!match) return null;

  const dicePerPoint = match[1] ? Number(match[1]) : 1;
  const addsPerPoint = match[2] ? Number(match[2]) : 0;
  const damageType = match[3].trim();

  if (!Number.isFinite(dicePerPoint) || !Number.isFinite(addsPerPoint) || !damageType) return null;

  const formula = formatDiceFormula(dicePerPoint * n, addsPerPoint * n, damageType);
  return `[${formula}]`;
}

function thresholdLimitForSource(source) {
  if (!isThresholdLikeSource(source)) return null;
  const limit = Number(source?.max);
  if (!Number.isFinite(limit)) return null;
  return limit;
}

function thresholdOverByForValues(source, value) {
  const limit = thresholdLimitForSource(source);
  if (limit === null) return 0;
  return Math.max((Number(value) || 0) - limit, 0);
}

function clampSourceValue(source, value) {
  let out = Number(value);
  if (!Number.isFinite(out)) out = source.value;

  if (isThresholdLikeSource(source)) {
    // Threshold/tally resources build upward.  Do not clamp to max; max is the Threshold limit, not an expendable capacity.
    return Math.max(out, source.min ?? 0);
  }

  if (source.object?.isMinimumEnforced || source.kind === "attribute") {
    out = Math.max(out, source.min ?? 0);
  }

  if (source.object?.isMaximumEnforced) {
    out = Math.min(out, source.max);
  }

  return out;
}

async function updateSource(source, newValue) {
  const value = clampSourceValue(source, newValue);
  const updatePath = `system.${source.path}.value`;

  if (actor.internalUpdate) {
    await actor.internalUpdate({ [updatePath]: value });
  } else {
    await actor.update({ [updatePath]: value });
  }

  source.value = value;
  return value;
}

function collectSpendPlan(values, sources) {
  const rows = [
    { sourceIndex: values.source1, amount: values.amount1 },
    { sourceIndex: values.source2, amount: values.amount2 },
    { sourceIndex: values.source3, amount: values.amount3 },
    { sourceIndex: values.source4, amount: values.amount4 }
  ];

  const plan = [];

  for (const row of rows) {
    if (row.sourceIndex === "") continue;

    const source = sources[Number(row.sourceIndex)];
    const amount = Math.max(toNumber(row.amount, 0), 0);

    if (!source || amount <= 0) continue;

    const existing = plan.find(p => p.source.path === source.path);
    if (existing) existing.amount += amount;
    else plan.push({ source, amount });
  }

  return plan;
}

function planTotal(plan) {
  return plan.reduce((sum, row) => sum + row.amount, 0);
}

async function spendResources(plan, costToSpend) {
  const spent = [];
  let remaining = Math.max(costToSpend, 0);

  for (const row of plan) {
    if (remaining <= 0) break;

    const requested = Math.min(row.amount, remaining);
    const before = row.source.value;
    const thresholdLike = isThresholdLikeSource(row.source);
    const limit = thresholdLimitForSource(row.source);
    const beforeOverBy = thresholdLike ? thresholdOverByForValues(row.source, before) : 0;

    // Normal pools are spent downward.  Threshold/Tally resources accumulate upward.
    const targetValue = thresholdLike ? before + requested : before - requested;
    const after = await updateSource(row.source, targetValue);
    const actual = thresholdLike ? Math.max(after - before, 0) : Math.max(before - after, 0);
    const afterOverBy = thresholdLike ? thresholdOverByForValues(row.source, after) : 0;

    spent.push({
      name: row.source.name,
      path: row.source.path,
      before,
      amount: actual,
      requested,
      after,
      thresholdLike,
      thresholdLimit: limit,
      thresholdBeforeOverBy: beforeOverBy,
      thresholdAfterOverBy: afterOverBy,
      thresholdNewOverBy: Math.max(afterOverBy - beforeOverBy, 0)
    });

    remaining -= actual;
  }

  return { spent, unspentCost: remaining };
}

function outcomeFromRoll(lastRoll) {
  if (!lastRoll) return "unknown";
  if (lastRoll.isCritSuccess) return "criticalSuccess";
  if (lastRoll.isCritFailure) return "criticalFailure";
  if (lastRoll.failure) return "failure";
  return "success";
}

function costForOutcome({ outcome, calculatedCost, values }) {
  if (outcome === "criticalSuccess" && values.critFree) return 0;

  if (outcome === "criticalFailure") {
    if (values.criticalFailurePolicy === "none") return 0;
    if (values.criticalFailurePolicy === "one") return Math.min(1, calculatedCost.final);
    return calculatedCost.final;
  }

  if (outcome === "failure") {
    if (values.failurePolicy === "none") return 0;
    if (values.failurePolicy === "one") return Math.min(1, calculatedCost.final);
    return calculatedCost.final;
  }

  return calculatedCost.final;
}

async function rollConfiguredTable(tableId, { modifier = 0, note = "" } = {}) {
  const table = findTableById(tableId);
  if (!table) return null;

  const rollMode = game.settings.get("core", "rollMode");
  const mod = Number(modifier) || 0;

  if (note) {
    await ChatMessage.create({
      speaker: ChatMessage.getSpeaker({ actor, token }),
      content: `<p><strong>${escapeHtml(table.name)}:</strong> ${escapeHtml(note)}</p>`,
      whisper: []
    });
  }

  if (mod) {
    const baseFormula = String(table.formula || "3d6").trim();
    const formula = `${baseFormula} ${mod >= 0 ? "+" : "-"} ${Math.abs(mod)}`;
    const roll = await new Roll(formula).evaluate();
    return table.draw({ roll, rollMode });
  }

  return table.draw({ rollMode });
}


function resolveDialogChoice(value) {
  return new Promise(resolve => resolve(value));
}

async function chooseCostRangeAction({ enteredCost, bounds, spellName }) {
  const content = `
    <div>
      <h3 style="margin-top: 0; color: #9a5b00;">Cost outside detected range</h3>
      <p>
        <strong>Spell:</strong> ${escapeHtml(spellName)}<br>
        <strong>Entered base cost / energy:</strong> ${enteredCost}<br>
        <strong>Detected range:</strong> ${bounds.min} to ${bounds.max}<br>
        <strong>Cost field:</strong> ${escapeHtml(bounds.text)}
      </p>
      <p>The spell's data suggests a bounded cost.  Choose how to proceed before rolling.</p>
    </div>
  `;

  return await new Promise(resolve => {
    let resolved = false;
    const done = value => {
      if (resolved) return;
      resolved = true;
      resolve(value);
    };

    const label = Number(enteredCost) > bounds.max
      ? `Adjust to maximum (${bounds.max})`
      : `Adjust to minimum (${bounds.min})`;

    new Dialog({
      title: "Cost Range Warning",
      content,
      buttons: {
        adjust: {
          icon: '<i class="fas fa-arrows-left-right-to-line"></i>',
          label,
          callback: () => done("adjust")
        },
        proceed: {
          icon: '<i class="fas fa-exclamation-triangle"></i>',
          label: "Cast anyway",
          callback: () => done("proceed")
        },
        cancel: {
          icon: '<i class="fas fa-times"></i>',
          label: "Cancel cast",
          callback: () => done("cancel")
        }
      },
      default: "adjust",
      close: () => done("cancel")
    }, { width: 560 }).render(true);
  });
}

async function chooseResourceSplitAction({ calculatedCost, assigned }) {
  const missing = Math.max(calculatedCost - assigned, 0);

  const content = `
    <div>
      <h3 style="margin-top: 0; color: #9a5b00;">Resource split is short</h3>
      <p>
        <strong>Calculated cost:</strong> ${calculatedCost}<br>
        <strong>Assigned to resources:</strong> ${assigned}<br>
        <strong>Missing:</strong> ${missing}
      </p>
      <p>Choose how to proceed before rolling.</p>
    </div>
  `;

  return await new Promise(resolve => {
    let resolved = false;
    const done = value => {
      if (resolved) return;
      resolved = true;
      resolve(value);
    };

    new Dialog({
      title: "Resource Split Warning",
      content,
      buttons: {
        assign: {
          icon: '<i class="fas fa-wand-magic-sparkles"></i>',
          label: "Auto-assign missing cost to first resource",
          callback: () => done("assign")
        },
        partial: {
          icon: '<i class="fas fa-exclamation-triangle"></i>',
          label: "Cast with assigned resources only",
          callback: () => done("partial")
        },
        cancel: {
          icon: '<i class="fas fa-times"></i>',
          label: "Cancel cast",
          callback: () => done("cancel")
        }
      },
      default: "assign",
      close: () => done("cancel")
    }, { width: 560 }).render(true);
  });
}

async function chooseResourceOverAssignAction({ calculatedCost, assigned }) {
  const excess = Math.max(assigned - calculatedCost, 0);

  const content = `
    <div>
      <h3 style="margin-top: 0; color: #9a5b00;">Resource split exceeds cost</h3>
      <p>
        <strong>Calculated cost:</strong> ${calculatedCost}<br>
        <strong>Assigned to resources:</strong> ${assigned}<br>
        <strong>Excess assigned:</strong> ${excess}
      </p>
      <p>
        The macro will never spend more than the calculated cost, but this split is confusing.
        Choose how to proceed before rolling.
      </p>
    </div>
  `;

  return await new Promise(resolve => {
    let resolved = false;
    const done = value => {
      if (resolved) return;
      resolved = true;
      resolve(value);
    };

    new Dialog({
      title: "Resource Split Warning",
      content,
      buttons: {
        trim: {
          icon: '<i class="fas fa-scissors"></i>',
          label: "Trim split to calculated cost",
          callback: () => done("trim")
        },
        proceed: {
          icon: '<i class="fas fa-exclamation-triangle"></i>',
          label: "Cast anyway, spend calculated cost only",
          callback: () => done("proceed")
        },
        cancel: {
          icon: '<i class="fas fa-times"></i>',
          label: "Cancel cast",
          callback: () => done("cancel")
        }
      },
      default: "trim",
      close: () => done("cancel")
    }, { width: 590 }).render(true);
  });
}

function trimResourceSplitToCost(values, calculatedCost) {
  let remaining = Math.max(Number(calculatedCost) || 0, 0);

  for (const n of [1, 2, 3, 4]) {
    const sourceKey = `source${n}`;
    const amountKey = `amount${n}`;

    if (values[sourceKey] === "") {
      values[amountKey] = "0";
      continue;
    }

    const current = Math.max(toNumber(values[amountKey], 0), 0);
    const keep = Math.min(current, remaining);
    values[amountKey] = String(keep);
    remaining -= keep;
  }
}

function firstResourceIndex(preferredName = "FP") {
  const preferred = sources.findIndex(s => normalise(s.name) === normalise(preferredName));
  if (preferred >= 0) return String(preferred);
  return sources.length ? "0" : "";
}

function autoAssignMissingCost(values, calculatedCost, assigned) {
  const missing = Math.max(calculatedCost - assigned, 0);
  if (missing <= 0) return;

  if (values.source1 === "") values.source1 = firstResourceIndex("FP");
  values.amount1 = String(toNumber(values.amount1, 0) + missing);
}

function isThresholdLikeSource(source) {
  const text = normalise(`${source?.name ?? ""} ${source?.path ?? ""}`);
  return text.includes("threshold") || text.includes("tally") || text.includes("calamity");
}

function thresholdOverrunFromSpend(spendResult) {
  const rows = spendResult?.spent ?? [];
  const overruns = [];

  for (const row of rows) {
    if (!row.thresholdLike || row.amount <= 0) continue;
    const source = sources.find(s => s.path === row.path || s.name === row.name);
    const limit = row.thresholdLimit ?? thresholdLimitForSource(source);
    const afterOverBy = row.thresholdAfterOverBy ?? thresholdOverByForValues(source, row.after);

    if (afterOverBy > 0) {
      overruns.push({
        name: row.name,
        limit,
        before: row.before,
        after: row.after,
        overBy: afterOverBy,
        newOverBy: row.thresholdNewOverBy ?? Math.max(afterOverBy - (row.thresholdBeforeOverBy ?? 0), 0)
      });
    }
  }

  if (!overruns.length) return null;

  const totalOverBy = overruns.reduce((sum, row) => sum + row.overBy, 0);
  const maxOverBy = Math.max(...overruns.map(row => row.overBy));

  return { rows: overruns, totalOverBy, maxOverBy, modifier: maxOverBy };
}

function thresholdWillOverrun(plan, costToSpend) {
  let remaining = Math.max(costToSpend, 0);
  let maxOverBy = 0;

  for (const row of plan) {
    if (remaining <= 0) break;
    const requested = Math.min(row.amount, remaining);
    if (isThresholdLikeSource(row.source)) {
      const projected = row.source.value + requested;
      maxOverBy = Math.max(maxOverBy, thresholdOverByForValues(row.source, projected));
    }
    remaining -= requested;
  }

  return maxOverBy > 0 ? { maxOverBy, modifier: maxOverBy } : null;
}

function inferEffectType(spell) {
  const name = normalise(spell?.name);
  const college = normalise(getSpellCollege(spell));

  if (name.includes("lend energy")) return "restore-fp";
  if (name.includes("recover energy")) return "restore-fp";

  if (name.includes("healing") || name.includes("lend vitality") || college.includes("healing")) {
    return "heal-hp";
  }

  return "none";
}

function inferEffectMultiplier(spell) {
  const name = normalise(spell?.name);

  if (name.includes("major healing")) return 2;
  if (name.includes("minor healing")) return 1;
  if (name.includes("lend energy")) return 1;
  if (name.includes("lend vitality")) return 1;

  return 1;
}

function inferEffectAmount(spell, baseCost) {
  const amount = Math.max(Math.floor(toNumber(baseCost, 0) * inferEffectMultiplier(spell)), 0);
  return amount;
}

function recoveryTypeFromResource(resource) {
  const key = normalise(resource);
  if (key === "hp") return "heal-hp";
  if (key === "fp") return "restore-fp";
  return "none";
}

function normaliseRecoveryCommand(text) {
  const raw = String(text ?? "").replace(/[–—−]/g, "-").trim();
  if (!raw) return "";

  const match = raw.match(/\/(hp|fp)\s+([+]?\d+d\d*(?:[+-]\d+)?!?|[+]?\d+!?)/i);
  if (!match) return "";

  return `/${match[1].toLowerCase()} ${match[2].replace(/\s+/g, "")}`;
}

function stringsFromRecoveryField(value, depth = 0, seen = new WeakSet()) {
  if (value === null || typeof value === "undefined") return [];
  if (typeof value === "string" || typeof value === "number") return [String(value)];
  if (typeof value !== "object" || depth > 3) return [];
  if (seen.has(value)) return [];
  seen.add(value);

  if (Array.isArray(value)) {
    return value.flatMap(item => stringsFromRecoveryField(item, depth + 1, seen));
  }

  return Object.values(value).flatMap(item => stringsFromRecoveryField(item, depth + 1, seen));
}

function recoveryCommandFromSpell(spell) {
  const obj = spell?.object;
  if (!obj || typeof obj !== "object") return "";

  const likelyFields = [
    "vtt_notes", "vttNotes", "notes", "note", "otf", "formula",
    "effect", "effects", "description", "text", "usage", "usage_notes"
  ];

  for (const key of likelyFields) {
    if (!Object.prototype.hasOwnProperty.call(obj, key)) continue;
    for (const text of stringsFromRecoveryField(obj[key])) {
      const command = normaliseRecoveryCommand(text);
      if (command) return command;
    }
  }

  return "";
}

function parseRecoveryExpression(rawValue, fallbackType = "none") {
  const original = String(rawValue ?? "").replace(/[–—−]/g, "-").trim();
  if (!original) return { valid: false, error: "No healing/recovery amount was entered." };

  let text = original;
  let effectType = fallbackType;

  const commandMatch = text.match(/^\/(hp|fp)\b\s*(.*)$/i);
  if (commandMatch) {
    effectType = recoveryTypeFromResource(commandMatch[1]);
    text = commandMatch[2].trim();
  }

  const minimumOne = /!\s*$/.test(text);
  text = text.replace(/!\s*$/, "").replace(/\s+/g, "");

  if (/^[+]?\d+$/.test(text)) {
    const amount = Math.max(Number(text.replace(/^\+/, "")), minimumOne ? 1 : 0);
    return {
      valid: true,
      kind: "fixed",
      effectType,
      amount,
      minimumOne,
      display: original
    };
  }

  const diceMatch = text.match(/^\+?(\d+)d(\d*)([+-]\d+)?$/i);
  if (diceMatch) {
    const dice = Number(diceMatch[1]);
    const faces = diceMatch[2] ? Number(diceMatch[2]) : 6;
    const modifier = diceMatch[3] ? Number(diceMatch[3]) : 0;

    if (!Number.isFinite(dice) || dice <= 0 || !Number.isFinite(faces) || faces <= 0) {
      return { valid: false, error: `Invalid healing/recovery dice expression: ${original}` };
    }

    const formula = `${dice}d${faces}${modifier > 0 ? `+${modifier}` : modifier < 0 ? modifier : ""}`;
    return {
      valid: true,
      kind: "roll",
      effectType,
      formula,
      minimumOne,
      display: original
    };
  }

  return {
    valid: false,
    error: `Unrecognised healing/recovery amount: ${original}. Use a number, dice formula such as 1d-3!, or /hp /fp command.`
  };
}

function effectDefaultsForSpell(spell, baseCost) {
  const configuredRaw = PRECONFIG.enabled ? String(PRECONFIG.effectAmount ?? "auto").trim() : "auto";
  const configuredExplicit = PRECONFIG.enabled && configuredRaw !== "" && normalise(configuredRaw) !== "auto";
  const sheetCommand = recoveryCommandFromSpell(spell);

  let type = PRECONFIG.enabled && PRECONFIG.effectType && PRECONFIG.effectType !== "auto"
    ? PRECONFIG.effectType
    : inferEffectType(spell);

  if (configuredExplicit) {
    const parsed = parseRecoveryExpression(configuredRaw, type);
    if (parsed.valid && parsed.effectType !== "none") type = parsed.effectType;
    return { type, amount: configuredRaw, auto: false, source: "preconfig" };
  }

  if (sheetCommand) {
    const parsed = parseRecoveryExpression(sheetCommand, type);
    if (parsed.valid && parsed.effectType !== "none") type = parsed.effectType;
    return { type, amount: sheetCommand, auto: false, source: "sheet" };
  }

  return {
    type,
    amount: String(inferEffectAmount(spell, baseCost)),
    auto: CONFIG.defaultAutoEffectAmount,
    source: "inferred"
  };
}

async function resolveRecoveryOutput({ rawAmount, autoAmount, selectedType, spell, baseCost }) {
  if (autoAmount) {
    const amount = inferEffectAmount(spell, baseCost);
    return {
      valid: amount > 0 && selectedType !== "none",
      type: selectedType,
      amount,
      expression: "auto from spell/base cost",
      rolled: false,
      minimumOne: false
    };
  }

  const parsed = parseRecoveryExpression(rawAmount, selectedType);
  if (!parsed.valid) return parsed;
  if (parsed.effectType === "none") {
    return { valid: false, error: "Choose Heal HP or Restore FP, or enter a full /hp or /fp command." };
  }

  if (parsed.kind === "fixed") {
    return {
      valid: parsed.amount > 0,
      type: parsed.effectType,
      amount: parsed.amount,
      expression: parsed.display,
      rolled: false,
      minimumOne: parsed.minimumOne
    };
  }

  const roll = await new Roll(parsed.formula).evaluate();
  let amount = Math.floor(Number(roll.total ?? 0));
  if (parsed.minimumOne) amount = Math.max(amount, 1);
  amount = Math.max(amount, 0);

  await roll.toMessage({
    speaker: ChatMessage.getSpeaker({ actor, token }),
    flavor: `${effectTypeLabel(parsed.effectType)}: ${escapeHtml(parsed.display)}${parsed.minimumOne ? " (minimum 1)" : ""}`
  });

  return {
    valid: amount > 0,
    type: parsed.effectType,
    amount,
    expression: parsed.display,
    rolled: true,
    rollTotal: Number(roll.total ?? 0),
    minimumOne: parsed.minimumOne
  };
}

function effectTypeLabel(effectType) {
  if (effectType === "heal-hp") return "Heal HP";
  if (effectType === "restore-fp") return "Restore FP";
  return "None";
}

function effectTargetKey(effectType) {
  if (effectType === "heal-hp") return "HP";
  if (effectType === "restore-fp") return "FP";
  return "";
}

function collectEffectTargetTokens(allowSelf = false) {
  const targeted = Array.from(game.user?.targets ?? []);
  const candidates = targeted.length
    ? targeted
    : Array.from(canvas.tokens?.controlled ?? []);

  return candidates.filter(t => {
    if (!t?.actor) return false;
    if (allowSelf) return true;
    return t.actor.id !== actor.id;
  });
}

async function applyRecoveryToActor(targetActor, key, amount) {
  if (!targetActor || !key || amount <= 0) return null;

  const resource = targetActor.system?.[key];
  if (!resource || typeof resource !== "object") return null;

  const before = Number(resource.value ?? 0);
  const max = Number(resource.max ?? before);

  if (!Number.isFinite(before)) return null;

  if (Number.isFinite(max) && before >= max) {
    return {
      actorName: targetActor.name,
      key,
      before,
      after: before,
      max,
      amountApplied: 0,
      requested: amount,
      alreadyFull: true
    };
  }

  const after = Number.isFinite(max)
    ? Math.min(before + amount, max)
    : before + amount;

  if (after !== before) {
    if (targetActor.internalUpdate) {
      await targetActor.internalUpdate({ [`system.${key}.value`]: after });
    } else {
      await targetActor.update({ [`system.${key}.value`]: after });
    }
  }

  return {
    actorName: targetActor.name,
    key,
    before,
    after,
    max,
    amountApplied: after - before,
    requested: amount,
    alreadyFull: false
  };
}

async function applyEffectOutput(effectType, amount, options = {}) {
  const key = effectTargetKey(effectType);
  const allowSelf = !!options.allowSelf;
  const n = Math.max(Math.floor(Number(amount) || 0), 0);

  if (!key || n <= 0) {
    ui.notifications.warn("No healing/recovery effect is available to apply.");
    return;
  }

  const targets = collectEffectTargetTokens(allowSelf);

  if (!targets.length) {
    ui.notifications.warn(allowSelf
      ? "Target or select one or more recipient tokens before applying the effect."
      : "Target one or more recipient tokens, or enable self/caster recipients for effects that can affect the caster.");
    return;
  }

  const results = [];

  for (const token of targets) {
    const result = await applyRecoveryToActor(token.actor, key, n);
    if (result) results.push(result);
  }

  if (!results.length) {
    ui.notifications.warn(`No valid ${key} resources found on the selected/targeted recipients.`);
    return;
  }

  const changedCount = results.filter(r => r.amountApplied !== 0).length;
  const fullCount = results.filter(r => r.alreadyFull).length;

  await ChatMessage.create({
    user: game.user.id,
    speaker: ChatMessage.getSpeaker({ actor }),
    content: `
      <h3>${changedCount ? "Healing / Recovery Applied" : "Healing / Recovery – No Change"}</h3>
      <p><strong>Effect:</strong> ${escapeHtml(effectTypeLabel(effectType))} ${n}</p>
      ${!changedCount && fullCount ? `<p><strong>No change:</strong> selected/targeted recipient${results.length === 1 ? " was" : "s were"} already at maximum ${escapeHtml(key)}.</p>` : ""}
      <ul>
        ${results.map(r => `<li>${escapeHtml(r.actorName)}: ${r.key} ${r.before} → ${r.after} (${r.amountApplied >= 0 ? "+" : ""}${r.amountApplied})${r.alreadyFull ? " – already at maximum" : ""}</li>`).join("")}
      </ul>
    `
  });

  if (changedCount) {
    ui.notifications.info(`${effectTypeLabel(effectType)} applied to ${changedCount} recipient(s).`);
  } else {
    ui.notifications.info(`${effectTypeLabel(effectType)} made no change; recipient already at maximum.`);
  }
}

function attachSummaryButtonHandlers(messageId) {
  window.setTimeout(() => {
    const element = document.querySelector(`[data-message-id="${messageId}"]`) ??
      document.querySelector(`[data-message-id='${messageId}']`);

    if (!element) return;

    element.querySelectorAll(".gga-spell-table-button").forEach(button => {
      if (button.dataset.bound === "true") return;
      button.dataset.bound = "true";
      button.addEventListener("click", async event => {
        event.preventDefault();
        event.stopPropagation();
        const tableId = event.currentTarget.dataset.tableId;
        const modifier = Number(event.currentTarget.dataset.tableModifier ?? 0);
        const note = event.currentTarget.dataset.tableNote ?? "";
        await rollConfiguredTable(tableId, { modifier, note });
      });
    });

    element.querySelectorAll(".gga-spell-ref-link").forEach(button => {
      if (button.dataset.bound === "true") return;
      button.dataset.bound = "true";
      button.addEventListener("click", async event => {
        event.preventDefault();
        event.stopPropagation();
        await openPageReference(event.currentTarget.dataset.refType, event.currentTarget.dataset.ref);
      });
      button.addEventListener("keydown", async event => {
        if (event.key !== "Enter" && event.key !== " ") return;
        event.preventDefault();
        event.stopPropagation();
        await openPageReference(event.currentTarget.dataset.refType, event.currentTarget.dataset.ref);
      });
    });

    element.querySelectorAll(".gga-spell-effect-button").forEach(button => {
      if (button.dataset.bound === "true") return;
      button.dataset.bound = "true";
      button.addEventListener("click", async event => {
        const effectType = event.currentTarget.dataset.effectType;
        const amount = Number(event.currentTarget.dataset.effectAmount ?? 0);
        await applyEffectOutput(effectType, amount, { allowSelf: event.currentTarget.dataset.allowSelf === "true" });
      });
    });
  }, 250);
}

async function postSummary({
  spell,
  attack,
  calculatedCost,
  costSpent,
  spendResult,
  spellRoll,
  attackRoll,
  damageRoll,
  damageOtfUsed,
  effectOutput,
  values
}) {
  const spellLast = spellRoll?.afterRoll;
  const attackLast = attackRoll?.afterRoll;
  const outcome = outcomeFromRoll(spellLast);

  const spentHtml = spendResult?.spent?.length
    ? `<ul>${spendResult.spent.map(s => {
        const thresholdInfo = s.thresholdLike
          ? `; threshold limit ${s.thresholdLimit ?? "?"}${s.thresholdAfterOverBy > 0 ? `, over by ${s.thresholdAfterOverBy}` : ", within limit"}`
          : "";
        return `<li>${escapeHtml(s.name)}: ${s.before} → ${s.after} (${s.amount})${escapeHtml(thresholdInfo)}</li>`;
      }).join("")}</ul>`
    : `<p><em>No resource cost spent.</em></p>`;

  const attackHtml = attack
    ? `<p><strong>Linked attack:</strong> ${escapeHtml(attack.kind)} – ${escapeHtml(attack.name)}<br>
        <strong>Damage:</strong> ${escapeHtml(damageCapability(attack))}</p>`
    : `<p><strong>Linked attack:</strong> None</p>`;

  const tableButtons = [];
  const attackOutcome = outcomeFromRoll(attackRoll?.afterRoll);

  if (outcome === "criticalSuccess" && values.criticalSuccessTable) {
    tableButtons.push(`<button type="button" class="gga-spell-table-button" data-table-id="${escapeHtml(values.criticalSuccessTable)}">Roll spell critical success table</button>`);
  }
  if (outcome === "criticalFailure" && values.criticalFailureTable) {
    tableButtons.push(`<button type="button" class="gga-spell-table-button" data-table-id="${escapeHtml(values.criticalFailureTable)}">Roll spell critical failure table</button>`);
  }
  if (attackOutcome === "criticalSuccess" && values.attackCriticalSuccessTable) {
    tableButtons.push(`<button type="button" class="gga-spell-table-button" data-table-id="${escapeHtml(values.attackCriticalSuccessTable)}">Roll attack critical success table</button>`);
  }
  if (attackOutcome === "criticalFailure" && values.attackCriticalFailureTable) {
    tableButtons.push(`<button type="button" class="gga-spell-table-button" data-table-id="${escapeHtml(values.attackCriticalFailureTable)}">Roll attack critical failure table</button>`);
  }
  const thresholdOverrun = thresholdOverrunFromSpend(spendResult);
  if (values.thresholdTable && thresholdOverrun) {
    const note = `Threshold exceeded by ${thresholdOverrun.maxOverBy}; add +${thresholdOverrun.modifier} to the threshold/calamity roll.`;
    tableButtons.push(`<button type="button" class="gga-spell-table-button" data-table-id="${escapeHtml(values.thresholdTable)}" data-table-modifier="${thresholdOverrun.modifier}" data-table-note="${escapeHtml(note)}">Roll threshold table (${escapeHtml(note)})</button>`);
  }

  const effectHtml = effectOutput?.enabled
    ? `<p>
         <strong>Healing / recovery output:</strong> ${escapeHtml(effectTypeLabel(effectOutput.type))} ${effectOutput.amount}<br>
         <strong>Expression:</strong> <code>${escapeHtml(effectOutput.expression ?? String(effectOutput.amount))}</code>${effectOutput.rolled ? ` → ${effectOutput.amount}${effectOutput.minimumOne ? " (minimum 1)" : ""}` : ""}<br>
         <button type="button" class="gga-spell-effect-button" data-effect-type="${escapeHtml(effectOutput.type)}" data-effect-amount="${effectOutput.amount}" data-allow-self="${values.allowSelfEffectRecipient ? "true" : "false"}">Apply ${escapeHtml(effectTypeLabel(effectOutput.type))} ${effectOutput.amount} to selected/targeted recipient(s)</button><br>
         <em>Target recipient token(s), or select recipient token(s). ${values.allowSelfEffectRecipient ? "Caster/self is allowed for this effect." : "Caster/self is excluded unless enabled in the casting dialogue."}</em>
       </p>`
    : `<p><strong>Healing / recovery output:</strong> None</p>`;

  const followon = attackRoll?.afterRoll?.followon;
  const followonText = followon && followon !== "[undefined]" ? followon : "";

  const content = `
    <h3>${escapeHtml(CONFIG.title)}</h3>
    <p>
      <strong>Actor:</strong> ${escapeHtml(actor.name)}<br>
      <strong>Spell / Power:</strong> ${escapeHtml(spell.name)}<br>
      <strong>Reference:</strong> ${referenceLinksHtml(spell.object?.pageref)}<br>
      <strong>Outcome:</strong> ${escapeHtml(outcome)}<br>
      <strong>Roll:</strong> ${spellLast ? `${spellLast.rtotal} vs ${spellLast.finaltarget}, margin ${spellLast.margin}` : "Unknown"}
    </p>
    <p>
      <strong>Base cost:</strong> ${calculatedCost.base}<br>
      <strong>Skill reduction:</strong> ${calculatedCost.reduction}<br>
      <strong>Calculated cost:</strong> ${calculatedCost.final}<br>
      <strong>Cost spent:</strong> ${costSpent}
    </p>
    ${spentHtml}
    ${attackHtml}
    <p>
      <strong>Attack roll:</strong> ${attackRoll ? (attackLast ? `${attackRoll.reusedActivationRoll ? "same as activation roll; " : ""}${attackLast.rtotal} vs ${attackLast.finaltarget}, margin ${attackLast.margin}` : "Attempted") : "Not rolled"}<br>
      <strong>Damage follow-on:</strong> ${followonText ? `<code>${escapeHtml(followonText)}</code>` : "None detected"}<br>
      <strong>Damage OtF used:</strong> ${damageOtfUsed ? `<code>${escapeHtml(damageOtfUsed)}</code>` : "None"}<br>
      <strong>Damage rolled:</strong> ${damageRoll ? "Yes" : "No"}
    </p>
    ${effectHtml}
    ${tableButtons.length ? `<hr><p>${tableButtons.join(" ")}</p>` : ""}
  `;

  const message = await ChatMessage.create({
    user: game.user.id,
    speaker: ChatMessage.getSpeaker({ actor }),
    content
  });

  attachSummaryButtonHandlers(message.id);
}

// ==================================================
// DATA
// ==================================================

const sheetSpells = collectNamedObjects(actor.system?.spells, "system.spells").map(a => ({ ...a, sourceKind: "spell" }));
const skillEntries = collectNamedObjects(actor.system?.skills, "system.skills");
const powerSkillEntries = skillEntries.filter(isLikelyPowerBrowserSkill).map(asPowerSkillEntry);
const spells = [...sheetSpells, ...powerSkillEntries].sort((a, b) => a.name.localeCompare(b.name));
const meleeAttacks = collectNamedObjects(actor.system?.melee, "system.melee").map(a => ({ ...a, kind: "melee" }));
const rangedAttacks = collectNamedObjects(actor.system?.ranged, "system.ranged").map(a => ({ ...a, kind: "ranged" }));
const skillAttacks = CONFIG.includeSkillAttackRolls
  ? skillEntries.filter(isLikelyAttackSkill).map(a => ({ ...a, kind: "skill" }))
  : [];
const attacks = [...rangedAttacks, ...meleeAttacks, ...skillAttacks].sort((a, b) => a.name.localeCompare(b.name));
const sources = collectResourceSources(actor);
const tables = game.tables.contents.sort((a, b) => a.name.localeCompare(b.name));

function defaultTableName(configuredName, patterns = []) {
  if (configuredName && tables.some(t => t.name === configuredName)) return configuredName;

  for (const pattern of patterns) {
    const match = tables.find(t => pattern.test(t.name));
    if (match) return match.name;
  }

  return "";
}

const defaultSpellCriticalSuccessTable = defaultTableName(resolveConfiguredTableName(PRECONFIG.criticalSuccessTable, CONFIG.defaultCriticalSuccessTable), [/critical.*spell.*success/i]);
const defaultSpellCriticalFailureTable = defaultTableName(resolveConfiguredTableName(PRECONFIG.criticalFailureTable, CONFIG.defaultCriticalFailureTable), [/critical.*spell.*failure/i, /spell.*critical.*failure/i]);
const defaultAttackCriticalSuccessTable = defaultTableName(resolveConfiguredTableName(PRECONFIG.attackCriticalSuccessTable, CONFIG.defaultAttackCriticalSuccessTable), [/critical.*hit/i, /critical.*success/i]);
const defaultAttackCriticalFailureTable = defaultTableName(resolveConfiguredTableName(PRECONFIG.attackCriticalFailureTable, CONFIG.defaultAttackCriticalFailureTable), [/critical.*miss/i, /critical.*failure/i]);
const defaultThresholdTable = defaultTableName(resolveConfiguredTableName(PRECONFIG.thresholdTable, CONFIG.defaultThresholdTable), [/threshold.*calamity/i, /calamity/i]);

if (!spells.length) {
  ui.notifications.warn("No spells or power-relevant skills were found on the selected actor.");
}

if (!sources.length) {
  ui.notifications.warn("No FP/HP/resource sources were found. You can still roll spells, but not spend cost automatically.");
}

log("Spells", spells);
log("Attacks", attacks);
log("Sources", sources);


// ==================================================
// RPM / POWER PROFILE PARSER
// ==================================================

function sentenceCaseDamageType(text) {
  const raw = normalise(text);
  if (!raw) return "";

  const map = [
    [/burn|burning|fire|flame|heat|electric|lightning/, "burn"],
    [/crush|crushing|impact|force|concussion/, "cr"],
    [/cut|cutting|slash/, "cut"],
    [/imp|impaling|pierc/, "imp"],
    [/cor|corrosion|acid/, "cor"],
    [/tox|toxic|poison/, "tox"],
    [/fat|fatigue|fp/, "fat"],
    [/affliction/, "aff"],
    [/pi\+\+|huge piercing/, "pi++"],
    [/pi\+|large piercing/, "pi+"],
    [/pi-|small piercing/, "pi-"],
    [/pi|piercing/, "pi"]
  ];

  for (const [rx, value] of map) {
    if (rx.test(raw)) return value;
  }

  return "";
}

function normaliseDamageFormula(formula, context = "") {
  const cleaned = String(formula ?? "").replace(/[–—−]/g, "-").replace(/\s+/g, " ").trim();
  if (!cleaned) return "";

  const diceMatch = cleaned.match(/([+]?\d+d(?:[+-]\d+)?)/i);
  if (!diceMatch) return "";

  let dice = diceMatch[1].replace(/^\+/, "");
  let after = cleaned.slice(diceMatch.index + diceMatch[0].length).trim();

  let typeMatch = after.match(/\b(burn|cr|cut|imp|pi\+\+|pi\+|pi-|pi|cor|tox|fat|aff)\b/i);
  let type = typeMatch ? typeMatch[1].toLowerCase() : sentenceCaseDamageType(`${after} ${context}`);

  const extras = [];
  if (/\bex\b|explosive/i.test(`${after} ${context}`)) extras.push("ex");
  if (/surge/i.test(`${after} ${context}`)) extras.push("surge");

  return [dice, type, ...extras].filter(Boolean).join(" ").trim();
}

function extractFirstNumber(patterns, text) {
  for (const pattern of patterns) {
    const match = text.match(pattern);
    if (match) return Number(match[1]);
  }
  return null;
}

function parseProfileText(rawText) {
  const raw = String(rawText ?? "").trim();
  const text = raw.replace(/[–—−]/g, "-");
  const lines = text.split(/\r?\n/).map(line => line.trim()).filter(Boolean);

  const firstPlainLine = lines.find(line => !/^\s*(spell effects|inherent modifiers|typical casting|cost|energy|damage|effect|name|title)\s*:/i.test(line));
  const nameMatch = text.match(/^\s*(?:name|title|spell|power)\s*:\s*(.+)$/im);
  const title = (nameMatch?.[1] ?? firstPlainLine ?? "Parsed Power").replace(/[.;:]+$/, "").trim();

  const energy = extractFirstNumber([
    /(?:^|\b)(\d+)\s*energy\b/i,
    /\benergy\s*[:=]\s*(\d+)\b/i,
    /\bcost\s*[:=]\s*(\d+)\b/i,
    /\bfp\s*cost\s*[:=]\s*(\d+)\b/i,
    /\bbase\s*(?:cost|energy)\s*[:=]\s*(\d+)\b/i
  ], text);

  const spellEffects = (text.match(/spell effects\s*:\s*([^\n]+)/i)?.[1] ?? "").replace(/[.;]+$/, "").trim();
  const inherentModifiers = (text.match(/inherent modifiers\s*:\s*([^\n]+)/i)?.[1] ?? "").replace(/[.;]+$/, "").trim();
  const typicalCasting = (text.match(/typical casting\s*:\s*([\s\S]+)/i)?.[1] ?? "").trim();

  let damageFormula = "";
  const existingDamage = text.match(/\b(\+?\d+d(?:[+-]\d+)?\s*(?:burn|cr|cut|imp|pi\+\+|pi\+|pi-|pi|cor|tox|fat)(?:\s+ex|\s+surge)?)\b/i);
  if (existingDamage) {
    damageFormula = normaliseDamageFormula(existingDamage[1], text);
  }

  if (!damageFormula) {
    const damageLine = text.match(/damage[^\n.]*?([+]?\d+d(?:[+-]\d+)?)([^\n.]*)/i);
    if (damageLine) {
      damageFormula = normaliseDamageFormula(`${damageLine[1]} ${damageLine[2] ?? ""}`, `${spellEffects} ${inherentModifiers} ${typicalCasting}`);
    }
  }

  let effectType = "none";
  let effectAmount = "auto";
  const lowered = normalise(text);

  const explicitRecoveryCommand = normaliseRecoveryCommand(text);
  if (explicitRecoveryCommand) {
    const commandResource = explicitRecoveryCommand.match(/^\/(hp|fp)\b/i)?.[1] ?? "";
    effectType = recoveryTypeFromResource(commandResource);
    effectAmount = explicitRecoveryCommand;
  } else {
    if (/\b(heal|healing|restore hp|cure|lend vitality)\b/.test(lowered)) {
      effectType = "heal-hp";
    }
    if (/\b(restore fp|recover fp|recover fatigue|restore fatigue|lend energy|fatigue recovery)\b/.test(lowered)) {
      effectType = "restore-fp";
    }

    const recoveryLine = lines.find(line => /\b(heal|healing|restore hp|restore fp|recover fp|recover fatigue|lend energy|lend vitality|fatigue recovery)\b/i.test(line));
    const formulaMatch = recoveryLine?.match(/([+]?\d+d\d*(?:[+-]\d+)?!?)/i);

    if (formulaMatch) {
      effectAmount = formulaMatch[1];
    } else {
      const explicitEffectAmount = extractFirstNumber([
        /(?:heal|healing|restore hp|restore fp|recover fp|lend energy)[^\d]{0,20}(\d+)\b/i,
        /\beffect\s*amount\s*[:=]\s*(\d+)\b/i
      ], text);
      if (explicitEffectAmount !== null) effectAmount = explicitEffectAmount;
    }
  }

  const greaterMatches = [...text.matchAll(/\bGreater\s+[A-Za-z]+\s+[A-Za-z]+/gi)].map(m => m[0]);
  const lesserMatches = [...text.matchAll(/\bLesser\s+[A-Za-z]+\s+[A-Za-z]+/gi)].map(m => m[0]);
  const multiplierMatch = text.match(/[x×]\s*(\d+)\b|\bmultiplier\s*[:=]\s*(\d+)\b/i);
  const multiplier = multiplierMatch ? Number(multiplierMatch[1] ?? multiplierMatch[2]) : null;

  const notes = [];
  if (spellEffects) notes.push(`Spell Effects: ${spellEffects}`);
  if (inherentModifiers) notes.push(`Inherent Modifiers: ${inherentModifiers}`);
  if (greaterMatches.length) notes.push(`Greater effects detected: ${greaterMatches.length}`);
  if (lesserMatches.length) notes.push(`Lesser effects detected: ${lesserMatches.length}`);
  if (multiplier) notes.push(`Multiplier detected: ×${multiplier}`);

  return {
    title,
    energy,
    damageFormula,
    effectType,
    effectAmount,
    spellEffects,
    inherentModifiers,
    typicalCasting,
    greaterEffects: greaterMatches,
    lesserEffects: lesserMatches,
    multiplier,
    notes,
    raw
  };
}

function profilePreviewHtml(parsed) {
  if (!parsed || !parsed.raw) return "Paste an RPM or power profile, then parse it.";

  const rows = [
    ["Title", parsed.title || "-"],
    ["Energy / cost", parsed.energy ?? "not detected"],
    ["Damage", parsed.damageFormula || "not detected"],
    ["Effect", parsed.effectType === "none" ? "none" : `${effectTypeLabel(parsed.effectType)} ${parsed.effectAmount}`],
    ["Greater effects", parsed.greaterEffects?.length ?? 0],
    ["Lesser effects", parsed.lesserEffects?.length ?? 0],
    ["Multiplier", parsed.multiplier ? `×${parsed.multiplier}` : "not detected"]
  ];

  return `
    <strong>Parsed profile preview</strong>
    <table style="width:100%; margin-top:4px; border-collapse: collapse;">
      ${rows.map(([k, v]) => `<tr><td style="padding:2px 6px 2px 0; width:130px;"><strong>${escapeHtml(k)}</strong></td><td>${escapeHtml(v)}</td></tr>`).join("")}
    </table>
    ${parsed.notes?.length ? `<div style="margin-top:4px; font-size:0.92em; opacity:0.86;">${parsed.notes.map(n => escapeHtml(n)).join("<br>")}</div>` : ""}
  `;
}

function setSelectByText(select, wantedText) {
  if (!select || !wantedText) return false;
  const wanted = normalise(wantedText);
  const options = Array.from(select.options);
  const exact = options.find(option => normalise(option.textContent).includes(wanted) || normalise(option.value) === wanted);
  if (exact) {
    select.value = exact.value;
    return true;
  }
  return false;
}

function applyParsedProfileToDialog(root, parsed) {
  if (!parsed || !parsed.raw) return;

  const search = root.querySelector("#spell-search");
  const filter = root.querySelector("#spell-filter");
  const spellSelect = root.querySelector("#spell-index");
  const exactSpellIndex = findIndexByName(spells, parsed.title);

  if (exactSpellIndex !== "") {
    if (search && parsed.title) search.value = parsed.title;
    if (filter) filter.value = "all";
    refreshSpellList(root);
    spellSelect.value = String(exactSpellIndex);
    refreshSpellDetails(root);
  } else {
    // Keep the current selected actor spell/power if the pasted profile title is not on the sheet.
    // The parser still applies cost, damage, and effect fields for use with the current selection.
    refreshSpellDetails(root);
  }

  const cost = root.querySelector("#entered-cost");
  const parsedHasEnergy = parsed.energy !== null && typeof parsed.energy !== "undefined";
  if (cost && parsedHasEnergy) {
    cost.value = parsed.energy;
    cost.dataset.lastAuto = "false";
  }

  const looksLikeRpmProfile = !!(parsed.greaterEffects?.length || parsed.lesserEffects?.length || parsed.typicalCasting || /\brpm\b|ritual|threshold|tally|calamity/i.test(parsed.raw ?? ""));
  const applyReduction = root.querySelector("#apply-reduction");
  if (applyReduction && looksLikeRpmProfile) {
    applyReduction.checked = false;
  }

  preferParsedResourceSource(root, parsed);

  const customDamage = root.querySelector("#custom-damage-formula");
  if (customDamage) customDamage.value = parsed.damageFormula || "";

  const autoDamage = root.querySelector("#auto-roll-damage");
  if (autoDamage && parsed.damageFormula) autoDamage.checked = true;

  const scaleDamage = root.querySelector("#scale-damage");
  if (scaleDamage && parsed.damageFormula) scaleDamage.checked = false;

  const attackSelect = root.querySelector("#attack-index");
  if (attackSelect && parsed.title) {
    let attackIndex = findIndexByName(attacks, parsed.title);

    // If the pasted profile has damage but no matching actor attack, prefer an Innate Attack skill as the linked attack roll.
    if (attackIndex === "" && parsed.damageFormula) {
      const innateIndex = attacks.findIndex(a => a.kind === "skill" && /innate\s+attack/i.test(a.name));
      if (innateIndex >= 0) attackIndex = innateIndex;
    }

    if (attackIndex !== "") {
      attackSelect.value = String(attackIndex);
      const autoAttack = root.querySelector("#auto-roll-attack");
      if (autoAttack) autoAttack.checked = true;
    }
  }

  const effectType = root.querySelector("#effect-type");
  const effectAmount = root.querySelector("#effect-amount");
  const createEffect = root.querySelector("#create-effect-output");
  const autoEffect = root.querySelector("#auto-effect-amount");

  if (parsed.effectType && parsed.effectType !== "none") {
    if (createEffect) createEffect.checked = true;
    if (effectType) {
      effectType.value = parsed.effectType;
      effectType.dataset.userSet = "true";
    }
    if (effectAmount) {
      if (parsed.effectAmount === "auto") {
        if (autoEffect) autoEffect.checked = true;
        effectAmount.dataset.autoSync = "true";
        refreshEffectDefaults(root, false);
      } else {
        effectAmount.value = parsed.effectAmount;
        effectAmount.dataset.autoSync = "false";
        if (autoEffect) autoEffect.checked = false;
      }
    }
  }

  forceFirstResourceToCalculatedCost(root);
  refreshCostPreview(root);
  const preview = root.querySelector("#parser-preview");
  if (preview) preview.innerHTML = profilePreviewHtml(parsed);
}

function parsedProfileFromDialog(root) {
  return parseProfileText(root.querySelector("#profile-parser-text")?.value ?? "");
}

// ==================================================
// CORE WORKFLOW
// ==================================================

async function runCastWorkflow(values) {
  const spell = spells[Number(values.spellIndex)];
  if (!spell) {
    ui.notifications.warn("Choose a spell first.");
    return;
  }

  const attack = values.attackIndex === "" ? null : attacks[Number(values.attackIndex)];
  const customDamageFormula = String(values.customDamageFormula ?? "").trim();
  let enteredCost = Math.max(toNumber(values.enteredCost, 0), 0);

  if (CONFIG.warnWhenCostOutsideDetectedRange) {
    const bounds = parseCostBounds(spell.object?.cost);
    if (bounds && (enteredCost < bounds.min || enteredCost > bounds.max)) {
      const action = await chooseCostRangeAction({
        enteredCost,
        bounds,
        spellName: spell.name
      });

      if (action === "cancel") return;

      if (action === "adjust") {
        enteredCost = enteredCost > bounds.max ? bounds.max : bounds.min;
        values.enteredCost = String(enteredCost);
      }
    }
  }

  const calculatedCost = calculateBaseCost({
    enteredCost,
    applyReduction: values.applyReduction,
    spell
  });

  let plan = collectSpendPlan(values, sources);
  let plannedTotal = planTotal(plan);

  if (calculatedCost.final > 0 && plannedTotal < calculatedCost.final) {
    const action = await chooseResourceSplitAction({
      calculatedCost: calculatedCost.final,
      assigned: plannedTotal
    });

    if (action === "cancel") return;

    if (action === "assign") {
      autoAssignMissingCost(values, calculatedCost.final, plannedTotal);
      plan = collectSpendPlan(values, sources);
      plannedTotal = planTotal(plan);
    }
  }

  if (
    CONFIG.warnWhenResourceSplitExceedsCost &&
    calculatedCost.final > 0 &&
    plannedTotal > calculatedCost.final
  ) {
    const action = await chooseResourceOverAssignAction({
      calculatedCost: calculatedCost.final,
      assigned: plannedTotal
    });

    if (action === "cancel") return;

    if (action === "trim") {
      trimResourceSplitToCost(values, calculatedCost.final);
      plan = collectSpendPlan(values, sources);
      plannedTotal = planTotal(plan);
    }
  }

  const spellOtf = buildSpellOtf(spell);
  const spellRoll = await executeOtfAndCapture(spellOtf, spell.name);

  if (!spellRoll.happened || !spellRoll.afterRoll) {
    ui.notifications.warn("Spell roll was not detected. No resources were spent.");
    return;
  }

  const outcome = outcomeFromRoll(spellRoll.afterRoll);
  const costSpent = costForOutcome({ outcome, calculatedCost, values });

  let spendResult = { spent: [], unspentCost: 0 };

  if (costSpent > 0) {
    spendResult = await spendResources(plan, costSpent);

    if (spendResult.unspentCost > 0) {
      ui.notifications.warn(`Could not spend ${spendResult.unspentCost} point(s) because the resource split was short.`);
    }
  }

  let attackRoll = null;
  let damageRoll = null;
  let damageOtfUsed = "";
  let effectOutput = null;

  const castingSucceeded = outcome === "success" || outcome === "criticalSuccess";

  if (castingSucceeded && attack && values.autoRollAttack) {
    const reuseActivationRoll = activationRollCanServeAsLinkedAttack(spell, attack);

    if (reuseActivationRoll) {
      attackRoll = {
        ...spellRoll,
        reusedActivationRoll: true,
        otf: buildAttackOtf(attack)
      };
    } else {
      attackRoll = await executeOtfAndCapture(buildAttackOtf(attack), attack.name);
    }

    const attackOutcome = outcomeFromRoll(attackRoll.afterRoll);
    const attackSucceeded = attackOutcome === "success" || attackOutcome === "criticalSuccess";
    const followon = attackRoll.afterRoll?.followon;

    if (attackSucceeded && values.autoRollDamage) {
      const custom = customDamageFormula ? `[${customDamageFormula}]` : "";
      const scaled = values.scaleDamageFromEnergy
        ? buildScaledDamageOtf(attack, spell, calculatedCost.base)
        : null;

      damageOtfUsed = custom || scaled || (followon && followon !== "[undefined]" ? followon : "");

      if (damageOtfUsed) {
        damageRoll = await executeOtfAndCapture(damageOtfUsed, attack.name);
      }
    }
  } else if (castingSucceeded && !attack && values.autoRollDamage && customDamageFormula) {
    damageOtfUsed = `[${customDamageFormula}]`;
    damageRoll = await executeOtfAndCapture(damageOtfUsed, spell.name);
  }

  if (castingSucceeded && values.createEffectOutput) {
    const resolvedEffect = await resolveRecoveryOutput({
      rawAmount: values.effectAmount,
      autoAmount: !!values.autoEffectAmount,
      selectedType: values.effectType,
      spell,
      baseCost: calculatedCost.base
    });

    if (!resolvedEffect.valid) {
      if (resolvedEffect.error) ui.notifications.warn(resolvedEffect.error);
    } else {
      effectOutput = {
        enabled: true,
        type: resolvedEffect.type,
        amount: resolvedEffect.amount,
        expression: resolvedEffect.expression,
        rolled: resolvedEffect.rolled,
        rollTotal: resolvedEffect.rollTotal,
        minimumOne: resolvedEffect.minimumOne
      };

      if (values.autoApplyEffectOutput) {
        await applyEffectOutput(resolvedEffect.type, resolvedEffect.amount, { allowSelf: values.allowSelfEffectRecipient });
      }
    }
  }

  await postSummary({
    spell,
    attack,
    calculatedCost,
    costSpent,
    spendResult,
    spellRoll,
    attackRoll,
    damageRoll,
    damageOtfUsed,
    effectOutput,
    values
  });

  ui.notifications.info(`${CONFIG.title} complete.`);
}

// ==================================================
// DIALOGUE
// ==================================================

const defaultSpellIndex = resolveConfiguredSpellIndex();
const initialSpell = defaultSpellIndex === "" ? null : spells[Number(defaultSpellIndex)] ?? null;
const suggestedAttackIndex = resolveConfiguredAttackIndex(initialSpell);
const defaultCost = initialSpell ? resolveConfiguredBaseCost(initialSpell) : CONFIG.defaultCost;
const defaultApplyReduction = configuredBool(PRECONFIG.applySkillReduction, CONFIG.defaultApplySkillCostReduction);
const defaultCritFree = configuredBool(PRECONFIG.criticalSuccessMakesCostFree, CONFIG.criticalSuccessMakesCostFree);
const defaultFailurePolicy = configuredValue(PRECONFIG.failureCostPolicy, CONFIG.defaultFailureCostPolicy);
const defaultCriticalFailurePolicy = configuredValue(PRECONFIG.criticalFailureCostPolicy, CONFIG.defaultCriticalFailureCostPolicy);
const defaultAutoRollAttack = configuredBool(PRECONFIG.rollLinkedAttack, CONFIG.defaultAutoRollLinkedAttack);
const defaultAutoRollDamage = configuredBool(PRECONFIG.rollDamageFollowOn, CONFIG.defaultAutoRollDamageFollowOn);
const defaultScaleDamage = configuredBool(PRECONFIG.scaleDamageFromEnergy, CONFIG.defaultScaleDamageFromEnergy);
const defaultCustomDamageFormula = PRECONFIG.enabled ? String(PRECONFIG.customDamageFormula ?? "") : "";
const defaultParserText = PRECONFIG.enabled ? String(PRECONFIG.parserText ?? "") : "";
const defaultCreateEffect = configuredBool(PRECONFIG.createEffectOutput, CONFIG.defaultCreateEffectOutput);
const defaultAutoApplyEffect = configuredBool(PRECONFIG.autoApplyEffectOutput, CONFIG.defaultAutoApplyEffectOutput);
const defaultAllowSelfEffect = configuredBool(PRECONFIG.allowSelfEffectRecipient, CONFIG.defaultAllowSelfEffectRecipient);
const initialEffectDefaults = effectDefaultsForSpell(initialSpell, defaultCost);
const defaultEffectType = initialEffectDefaults.type;
const defaultEffectAmount = initialEffectDefaults.amount;
const defaultAutoEffectAmount = initialEffectDefaults.auto;
const defaultCalculatedCost = initialSpell
  ? calculateBaseCost({
      enteredCost: defaultCost,
      applyReduction: defaultApplyReduction,
      spell: initialSpell
    }).final
  : defaultCost;
const initialSearch = PRECONFIG.enabled ? PRECONFIG.initialSearch : "";
const initialFilter = PRECONFIG.enabled && PRECONFIG.initialFilter ? PRECONFIG.initialFilter : "all";
const configuredResourceRows = PRECONFIG.enabled ? PRECONFIG.resourceDefaults ?? [] : [];
const row1Config = configuredResourceRows[0] ?? { name: "FP", amount: "auto" };
const row2Config = configuredResourceRows[1] ?? { name: "", amount: 0 };
const row3Config = configuredResourceRows[2] ?? { name: "", amount: 0 };
const row4Config = configuredResourceRows[3] ?? { name: "", amount: 0 };
const source1Index = PRECONFIG.enabled ? resolveConfiguredSourceIndex(row1Config, "FP") : sources.findIndex(s => s.name === "FP");
const source2Index = PRECONFIG.enabled ? resolveConfiguredSourceIndex(row2Config) : "";
const source3Index = PRECONFIG.enabled ? resolveConfiguredSourceIndex(row3Config) : "";
const source4Index = PRECONFIG.enabled ? resolveConfiguredSourceIndex(row4Config) : "";
const amount1Default = PRECONFIG.enabled ? resolveConfiguredAmount(row1Config, defaultCalculatedCost, true) : defaultCalculatedCost;
const amount2Default = PRECONFIG.enabled ? resolveConfiguredAmount(row2Config, defaultCalculatedCost, false) : 0;
const amount3Default = PRECONFIG.enabled ? resolveConfiguredAmount(row3Config, defaultCalculatedCost, false) : 0;
const amount4Default = PRECONFIG.enabled ? resolveConfiguredAmount(row4Config, defaultCalculatedCost, false) : 0;

const content = `
<form>
  <div class="gga-spell-assistant" style="display: grid; grid-template-columns: 1.22fr 1.38fr; gap: 14px; min-height: 760px; font-size: 1.03em;">
    <section style="border-right: 1px solid #888; padding-right: 10px;">
      <h3 style="margin-top: 0;">Spells / Powers</h3>

      <div style="display: grid; grid-template-columns: 80px 1fr; gap: 6px; align-items: center;">
        <label for="spell-search">Search</label>
        <input id="spell-search" type="text" placeholder="Spell name, class, college..." value="${escapeHtml(initialSearch)}" />

        <label for="spell-filter">Filter</label>
        <select id="spell-filter">
          <option value="all" ${initialFilter === "all" ? "selected" : ""}>All spells / powers</option>
          <option value="linked" ${initialFilter === "linked" ? "selected" : ""}>Has linked attack</option>
          <option value="missile" ${initialFilter === "missile" ? "selected" : ""}>Class: Missile</option>
          <option value="melee" ${initialFilter === "melee" ? "selected" : ""}>Class: Melee</option>
          <option value="blocking" ${initialFilter === "blocking" ? "selected" : ""}>Class: Blocking</option>
          <option value="healing" ${initialFilter === "healing" ? "selected" : ""}>College: Healing</option>
          <option value="skills" ${initialFilter === "skills" ? "selected" : ""}>Power/RPM skills</option>
        </select>
      </div>

      <select id="spell-index" size="32" style="width: 100%; margin-top: 8px; font-size: 1.06em; min-height: 620px;"></select>
    </section>

    <section>
      <h3 style="margin-top: 0;">Casting Workflow</h3>

      <div id="spell-details" style="border: 1px solid #999; border-radius: 6px; padding: 6px; margin-bottom: 8px; min-height: 92px;">
        Select a spell.
      </div>

      <div style="display: grid; grid-template-columns: 170px 1fr; gap: 6px; align-items: center;">
        <label for="entered-cost">Base cost / energy</label>
        <input id="entered-cost" type="number" min="0" value="${defaultCost}" />

        <label for="apply-reduction">Apply standard skill cost reduction</label>
        <input id="apply-reduction" type="checkbox" ${defaultApplyReduction ? "checked" : ""} />

        <label for="crit-free">Critical success makes cost free</label>
        <input id="crit-free" type="checkbox" ${defaultCritFree ? "checked" : ""} />

        <label for="failure-policy">Failure cost policy</label>
        <select id="failure-policy">
          <option value="none" ${defaultFailurePolicy === "none" ? "selected" : ""}>Spend nothing</option>
          <option value="one" ${defaultFailurePolicy === "one" ? "selected" : ""}>Spend 1 point</option>
          <option value="full" ${defaultFailurePolicy === "full" ? "selected" : ""}>Spend calculated cost</option>
        </select>

        <label for="critical-failure-policy">Critical failure cost policy</label>
        <select id="critical-failure-policy">
          <option value="none" ${defaultCriticalFailurePolicy === "none" ? "selected" : ""}>Spend nothing</option>
          <option value="one" ${defaultCriticalFailurePolicy === "one" ? "selected" : ""}>Spend 1 point</option>
          <option value="full" ${defaultCriticalFailurePolicy === "full" ? "selected" : ""}>Spend calculated cost</option>
        </select>

        <label for="attack-index">Linked attack</label>
        <select id="attack-index">${attackOptionList(attacks, suggestedAttackIndex)}</select>

        <label for="auto-roll-attack">Roll linked attack on cast success</label>
        <input id="auto-roll-attack" type="checkbox" ${defaultAutoRollAttack ? "checked" : ""} />

        <label for="auto-roll-damage">Roll damage follow-on on attack success</label>
        <input id="auto-roll-damage" type="checkbox" ${defaultAutoRollDamage ? "checked" : ""} />

        <label for="scale-damage">Scale damage from base energy when possible</label>
        <input id="scale-damage" type="checkbox" ${defaultScaleDamage ? "checked" : ""} />

        <label for="custom-damage-formula">Parsed/custom damage formula</label>
        <input id="custom-damage-formula" type="text" placeholder="e.g. 4d+2 burn, 3d cr ex" value="${escapeHtml(defaultCustomDamageFormula)}" />
      </div>

      <h4>Healing / recovery output</h4>
      <div style="display: grid; grid-template-columns: 170px 1fr; gap: 6px; align-items: center;">
        <label for="create-effect-output">Create effect output on cast success</label>
        <input id="create-effect-output" type="checkbox" ${defaultCreateEffect ? "checked" : ""} />

        <label for="effect-type">Effect type</label>
        <select id="effect-type">
          <option value="none" ${defaultEffectType === "none" ? "selected" : ""}>None</option>
          <option value="heal-hp" ${defaultEffectType === "heal-hp" ? "selected" : ""}>Heal HP</option>
          <option value="restore-fp" ${defaultEffectType === "restore-fp" ? "selected" : ""}>Restore FP</option>
        </select>

        <label for="effect-amount">Effect amount / formula</label>
        <input id="effect-amount" type="text" value="${escapeHtml(defaultEffectAmount)}" data-auto-sync="${defaultAutoEffectAmount ? "true" : "false"}" placeholder="e.g. 4, 1d-3!, /hp +1d-3!, /fp +1d!" />

        <label for="auto-effect-amount">Auto amount from spell/base cost</label>
        <input id="auto-effect-amount" type="checkbox" ${defaultAutoEffectAmount ? "checked" : ""} />

        <label for="auto-apply-effect">Auto-apply to selected/targeted recipients</label>
        <input id="auto-apply-effect" type="checkbox" ${defaultAutoApplyEffect ? "checked" : ""} />

        <label for="allow-self-effect">Allow caster/self as recipient</label>
        <input id="allow-self-effect" type="checkbox" ${defaultAllowSelfEffect ? "checked" : ""} />
      </div>

      <h4>Resource split</h4>
      <div style="display: grid; grid-template-columns: 1fr 80px; gap: 6px; align-items: center;">
        <select id="source-1">${sourceOptionList(sources, source1Index)}</select>
        <input id="amount-1" type="number" min="0" value="${amount1Default}" data-auto-sync="true" />

        <select id="source-2">${sourceOptionList(sources, source2Index)}</select>
        <input id="amount-2" type="number" min="0" value="${amount2Default}" />

        <select id="source-3">${sourceOptionList(sources, source3Index)}</select>
        <input id="amount-3" type="number" min="0" value="${amount3Default}" />

        <select id="source-4">${sourceOptionList(sources, source4Index)}</select>
        <input id="amount-4" type="number" min="0" value="${amount4Default}" />
      </div>

      <h4>Optional roll tables</h4>
      <div style="display: grid; grid-template-columns: 170px 1fr; gap: 6px; align-items: center;">
        <label for="critical-success-table">Spell critical success</label>
        <select id="critical-success-table">${tableOptionList(tables, defaultSpellCriticalSuccessTable)}</select>

        <label for="critical-failure-table">Spell critical failure</label>
        <select id="critical-failure-table">${tableOptionList(tables, defaultSpellCriticalFailureTable)}</select>

        <label for="attack-critical-success-table">Attack critical success</label>
        <select id="attack-critical-success-table">${tableOptionList(tables, defaultAttackCriticalSuccessTable)}</select>

        <label for="attack-critical-failure-table">Attack critical failure</label>
        <select id="attack-critical-failure-table">${tableOptionList(tables, defaultAttackCriticalFailureTable)}</select>

        <label for="threshold-table">Threshold / calamity</label>
        <select id="threshold-table">${tableOptionList(tables, defaultThresholdTable)}</select>
      </div>

      <h4>RPM / Power profile parser</h4>
      <div style="display: grid; grid-template-columns: 1fr; gap: 6px; align-items: stretch;">
        <textarea id="profile-parser-text" placeholder="Paste RPM or power text here, e.g. Typical Casting: ... 33 energy ... Damage, External Burning 4d+2 ..." style="width: 100%; min-height: 108px; font-family: monospace; font-size: 0.92em;">${escapeHtml(defaultParserText)}</textarea>
        <div>
          <button type="button" id="parse-profile" style="padding: 4px 8px;">Parse and apply profile</button>
          <button type="button" id="copy-parsed-preconfig" style="padding: 4px 8px; margin-left: 6px;">Copy parsed PRECONFIG</button>
          <button type="button" id="clear-parser" style="padding: 4px 8px; margin-left: 6px;">Clear parser</button>
        </div>
        <div id="parser-preview" style="border: 1px solid #aaa; border-radius: 6px; padding: 6px; min-height: 44px; font-size: 0.94em;">Paste an RPM or power profile, then parse it.</div>
      </div>

      <h4>Profile / favourite helper</h4>
      <p style="margin: 4px 0 8px 0;">
        <button type="button" id="copy-preconfig" style="padding: 4px 8px;">Copy current PRECONFIG block</button>
        <span style="font-size: 0.92em; opacity: 0.8; margin-left: 6px;">Paste this over the macro's PRECONFIG block to make a favourite copy.</span>
      </p>

      <p id="cost-preview" style="margin-top: 8px; padding: 6px; border: 1px solid #aaa; border-radius: 6px;"></p>
    </section>
  </div>
</form>
`;

function spellMatchesFilter(spell, filter) {
  if (filter === "all") return true;

  const cls = normalise(getSpellClass(spell));
  const college = normalise(getSpellCollege(spell));
  const linked = bestLinkedAttackIndex(spell, attacks) !== "";

  if (filter === "linked") return linked;
  if (filter === "missile") return cls.includes("missile");
  if (filter === "melee") return cls.includes("melee");
  if (filter === "blocking") return cls.includes("blocking");
  if (filter === "healing") return college.includes("healing");
  if (filter === "skills") return spell.sourceKind === "skill";

  return true;
}

function spellSearchText(spell) {
  return normalise([
    spell.name,
    getSpellClass(spell),
    getSpellCollege(spell),
    spell.object?.cost,
    spell.object?.pageref,
    spell.path,
    spell.sourceKind
  ].join(" "));
}

function renderSpellOption(spell, index) {
  const level = getSpellLevel(spell);
  const cls = getSpellClass(spell);
  const college = getSpellCollege(spell);
  const linked = bestLinkedAttackIndex(spell, attacks) !== "" ? "⚔ " : "";
  const kindLabel = spell.sourceKind === "skill" ? "[Skill] " : "";
  const path = CONFIG.showPaths ? ` [${spell.path}]` : "";
  return `<option value="${index}">${escapeHtml(`${linked}${kindLabel}${spell.name} — ${level}${cls ? ` — ${cls}` : ""}${college ? ` — ${college}` : ""}${path}`)}</option>`;
}

function refreshSpellList(root) {
  const q = normalise(root.querySelector("#spell-search")?.value ?? "");
  const filter = root.querySelector("#spell-filter")?.value ?? "all";
  const spellSelect = root.querySelector("#spell-index");

  const current = spellSelect.value;

  const options = spells
    .map((spell, index) => ({ spell, index }))
    .filter(row => !q || spellSearchText(row.spell).includes(q))
    .filter(row => spellMatchesFilter(row.spell, filter))
    .map(row => renderSpellOption(row.spell, row.index))
    .join("");

  spellSelect.innerHTML = options || `<option value="">No matching spells</option>`;

  const preferred = current || (defaultSpellIndex === "" ? "" : String(defaultSpellIndex));

  if (preferred && Array.from(spellSelect.options).some(o => o.value === preferred)) {
    spellSelect.value = preferred;
  } else if (spellSelect.options.length) {
    spellSelect.selectedIndex = 0;
  }

  refreshSpellDetails(root);
}

function resourceSplitIsAuto(root) {
  const amount1 = root.querySelector("#amount-1");
  return amount1?.dataset.autoSync !== "false";
}

function markResourceSplitManual(root) {
  const amount1 = root.querySelector("#amount-1");
  if (amount1) amount1.dataset.autoSync = "false";
}

function selectedSpellFromRoot(root) {
  return spells[Number(root.querySelector("#spell-index")?.value)];
}

function calculatedCostFromRoot(root, spell = selectedSpellFromRoot(root)) {
  if (!spell) return { base: 0, reduction: 0, final: 0 };

  return calculateBaseCost({
    enteredCost: root.querySelector("#entered-cost")?.value,
    applyReduction: !!root.querySelector("#apply-reduction")?.checked,
    spell
  });
}

function effectAmountIsAuto(root) {
  const amount = root.querySelector("#effect-amount");
  const checkbox = root.querySelector("#auto-effect-amount");
  return !!checkbox?.checked && amount?.dataset.autoSync !== "false";
}

function refreshEffectDefaults(root, force = false) {
  const spell = selectedSpellFromRoot(root);
  if (!spell) return;

  const typeSelect = root.querySelector("#effect-type");
  const amountInput = root.querySelector("#effect-amount");
  const autoCheckbox = root.querySelector("#auto-effect-amount");
  const createEffect = root.querySelector("#create-effect-output");
  const calculated = calculatedCostFromRoot(root, spell);
  const defaults = effectDefaultsForSpell(spell, calculated.base);

  if (typeSelect && (force || typeSelect.dataset.userSet !== "true")) {
    typeSelect.value = defaults.type;
    typeSelect.dataset.userSet = defaults.source === "preconfig" ? "true" : "false";
  }

  if (createEffect && defaults.type !== "none" && force) {
    createEffect.checked = CONFIG.defaultCreateEffectOutput;
  }

  if (force) {
    if (autoCheckbox) autoCheckbox.checked = defaults.auto;
    if (amountInput) {
      amountInput.value = defaults.amount;
      amountInput.dataset.autoSync = defaults.auto ? "true" : "false";
    }
    return;
  }

  if (amountInput && effectAmountIsAuto(root)) {
    amountInput.value = inferEffectAmount(spell, calculated.base);
    amountInput.dataset.autoSync = "true";
  }
}

function syncFirstResourceToCalculatedCost(root, force = false) {
  if (!force && !resourceSplitIsAuto(root)) return;

  const amount1 = root.querySelector("#amount-1");
  if (!amount1) return;

  const calculated = calculatedCostFromRoot(root);
  amount1.value = calculated.final;
  amount1.dataset.autoSync = "true";
}

function refreshSpellDetails(root) {
  const spellIndex = root.querySelector("#spell-index")?.value;
  const spell = spells[Number(spellIndex)];
  const details = root.querySelector("#spell-details");
  const costInput = root.querySelector("#entered-cost");
  const attackSelect = root.querySelector("#attack-index");

  if (!spell) {
    details.innerHTML = "Select a spell.";
    return;
  }

  const suggested = bestLinkedAttackIndex(spell, attacks);

  if (attackSelect && suggested !== "") attackSelect.value = String(suggested);

  const costHint = parseCostHint(spell.object?.cost);
  if (costInput) {
    costInput.value = costHint;
    costInput.dataset.lastAuto = "true";
  }

  syncFirstResourceToCalculatedCost(root, true);
  refreshEffectDefaults(root, true);

  const attack = suggested === "" ? null : attacks[Number(suggested)];
  const bounds = parseCostBounds(spell.object?.cost);
  const boundsText = bounds ? ` | <strong>Detected range:</strong> ${bounds.min}–${bounds.max}` : "";

  details.innerHTML = `
    <strong>${escapeHtml(spell.name)}</strong>${spell.sourceKind === "skill" ? " <em>[Skill / Power]</em>" : ""}<br>
    <strong>Level:</strong> ${getSpellLevel(spell)} |
    <strong>Class:</strong> ${escapeHtml(getSpellClass(spell) || "-")} |
    <strong>College:</strong> ${escapeHtml(getSpellCollege(spell) || "-")}<br>
    <strong>Cost:</strong> ${escapeHtml(spell.object?.cost ?? "-")}${boundsText} |
    <strong>Maintain:</strong> ${escapeHtml(spell.object?.maintain ?? "-")} |
    <strong>Cast:</strong> ${escapeHtml(spell.object?.casttime ?? "-")} |
    <strong>Duration:</strong> ${escapeHtml(spell.object?.duration ?? "-")}<br>
    <strong>Reference:</strong> ${referenceLinksHtml(spell.object?.pageref)}<br>
    <strong>Suggested attack:</strong> ${attack ? escapeHtml(`${attack.kind} – ${attack.name} – ${damageCapability(attack)}`) : "None detected"}
  `;

  refreshCostPreview(root);
}

function refreshCostPreview(root) {
  const spell = spells[Number(root.querySelector("#spell-index")?.value)];
  const preview = root.querySelector("#cost-preview");
  if (!spell || !preview) return;

  const calculated = calculateBaseCost({
    enteredCost: root.querySelector("#entered-cost")?.value,
    applyReduction: !!root.querySelector("#apply-reduction")?.checked,
    spell
  });

  const plan = collectSpendPlan({
    source1: root.querySelector("#source-1")?.value ?? "",
    amount1: root.querySelector("#amount-1")?.value ?? 0,
    source2: root.querySelector("#source-2")?.value ?? "",
    amount2: root.querySelector("#amount-2")?.value ?? 0,
    source3: root.querySelector("#source-3")?.value ?? "",
    amount3: root.querySelector("#amount-3")?.value ?? 0,
    source4: root.querySelector("#source-4")?.value ?? "",
    amount4: root.querySelector("#amount-4")?.value ?? 0
  }, sources);

  const total = planTotal(plan);
  const bounds = parseCostBounds(spell.object?.cost);
  const rangeWarning = bounds && (calculated.base < bounds.min || calculated.base > bounds.max)
    ? ` <span style="color: #9a5b00;"><strong>Base cost outside detected range ${bounds.min}–${bounds.max}.</strong></span>`
    : "";

  let status = "ready";
  let statusStyle = "";

  if (total < calculated.final) {
    status = `short by ${calculated.final - total}`;
    statusStyle = "color: #b00020;";
  } else if (total > calculated.final) {
    status = `over-assigned by ${total - calculated.final}; only ${calculated.final} will be spent`;
    statusStyle = "color: #9a5b00;";
  }

  const projectedThreshold = thresholdWillOverrun(plan, calculated.final);
  const thresholdWarning = projectedThreshold
    ? ` <span style="color: #9a5b00;"><strong>Threshold would be exceeded by ${projectedThreshold.maxOverBy}; table roll at +${projectedThreshold.modifier} if cast.</strong></span>`
    : "";

  preview.innerHTML = `
    <strong>Cost preview:</strong>
    base ${calculated.base}, reduction ${calculated.reduction}, final ${calculated.final}.
    Resource split: ${total} assigned – <strong style="${statusStyle}">${status}</strong>.${rangeWarning}${thresholdWarning}
  `;
}


function tableIdByName(name) {
  if (!name) return "";
  return tables.find(table => table.name === name)?.id ?? "";
}

function buildPreconfiguredValues() {
  const spell = initialSpell;
  const calculated = spell
    ? calculateBaseCost({ enteredCost: defaultCost, applyReduction: defaultApplyReduction, spell })
    : { base: 0, reduction: 0, final: 0 };

  const effectDefaults = effectDefaultsForSpell(spell, calculated.base);
  const effectType = effectDefaults.type;
  const effectAmount = effectDefaults.amount;

  return {
    spellIndex: defaultSpellIndex === "" ? "" : String(defaultSpellIndex),
    enteredCost: String(defaultCost),
    applyReduction: defaultApplyReduction,
    critFree: defaultCritFree,
    failurePolicy: defaultFailurePolicy,
    criticalFailurePolicy: defaultCriticalFailurePolicy,
    attackIndex: suggestedAttackIndex === "" ? "" : String(suggestedAttackIndex),
    autoRollAttack: defaultAutoRollAttack,
    autoRollDamage: defaultAutoRollDamage,
    scaleDamageFromEnergy: defaultScaleDamage,
    customDamageFormula: defaultCustomDamageFormula,
    parserText: defaultParserText,
    createEffectOutput: defaultCreateEffect,
    effectType,
    effectAmount: String(effectAmount),
    autoEffectAmount: effectDefaults.auto,
    autoApplyEffectOutput: defaultAutoApplyEffect,
    allowSelfEffectRecipient: defaultAllowSelfEffect,
    source1: source1Index === "" || source1Index < 0 ? "" : String(source1Index),
    amount1: String(amount1Default),
    source2: source2Index === "" || source2Index < 0 ? "" : String(source2Index),
    amount2: String(amount2Default),
    source3: source3Index === "" || source3Index < 0 ? "" : String(source3Index),
    amount3: String(amount3Default),
    source4: source4Index === "" || source4Index < 0 ? "" : String(source4Index),
    amount4: String(amount4Default),
    criticalSuccessTable: tableIdByName(defaultSpellCriticalSuccessTable),
    criticalFailureTable: tableIdByName(defaultSpellCriticalFailureTable),
    attackCriticalSuccessTable: tableIdByName(defaultAttackCriticalSuccessTable),
    attackCriticalFailureTable: tableIdByName(defaultAttackCriticalFailureTable),
    thresholdTable: tableIdByName(defaultThresholdTable)
  };
}


function sourceNameFromIndex(index) {
  if (index === "" || index === null || typeof index === "undefined") return "";
  return sources[Number(index)]?.name ?? "";
}

function tableNameFromId(id) {
  if (!id) return "";
  return tables.find(table => table.id === id)?.name ?? "";
}

function numberOrStringAmount(amount, preferAuto = false) {
  if (preferAuto) return "auto";
  const n = Number(amount);
  return Number.isFinite(n) ? n : 0;
}

function effectAmountForPreconfig(amount, preferAuto = false) {
  if (preferAuto) return "auto";
  const raw = String(amount ?? "").trim();
  const n = Number(raw);
  return raw !== "" && Number.isFinite(n) ? n : raw;
}

function valuesFromDialogRoot(root) {
  return {
    spellIndex: root.querySelector("#spell-index")?.value ?? "",
    enteredCost: root.querySelector("#entered-cost")?.value ?? "0",
    applyReduction: !!root.querySelector("#apply-reduction")?.checked,
    critFree: !!root.querySelector("#crit-free")?.checked,
    failurePolicy: root.querySelector("#failure-policy")?.value ?? "none",
    criticalFailurePolicy: root.querySelector("#critical-failure-policy")?.value ?? "full",
    attackIndex: root.querySelector("#attack-index")?.value ?? "",
    autoRollAttack: !!root.querySelector("#auto-roll-attack")?.checked,
    autoRollDamage: !!root.querySelector("#auto-roll-damage")?.checked,
    scaleDamageFromEnergy: !!root.querySelector("#scale-damage")?.checked,
    customDamageFormula: root.querySelector("#custom-damage-formula")?.value ?? "",
    parserText: root.querySelector("#profile-parser-text")?.value ?? "",
    createEffectOutput: !!root.querySelector("#create-effect-output")?.checked,
    effectType: root.querySelector("#effect-type")?.value ?? "none",
    effectAmount: root.querySelector("#effect-amount")?.value ?? "0",
    autoEffectAmount: !!root.querySelector("#auto-effect-amount")?.checked && root.querySelector("#effect-amount")?.dataset.autoSync !== "false",
    autoApplyEffectOutput: !!root.querySelector("#auto-apply-effect")?.checked,
    allowSelfEffectRecipient: !!root.querySelector("#allow-self-effect")?.checked,
    source1: root.querySelector("#source-1")?.value ?? "",
    amount1: root.querySelector("#amount-1")?.value ?? "0",
    source1Auto: root.querySelector("#amount-1")?.dataset.autoSync !== "false",
    source2: root.querySelector("#source-2")?.value ?? "",
    amount2: root.querySelector("#amount-2")?.value ?? "0",
    source3: root.querySelector("#source-3")?.value ?? "",
    amount3: root.querySelector("#amount-3")?.value ?? "0",
    source4: root.querySelector("#source-4")?.value ?? "",
    amount4: root.querySelector("#amount-4")?.value ?? "0",
    criticalSuccessTable: root.querySelector("#critical-success-table")?.value ?? "",
    criticalFailureTable: root.querySelector("#critical-failure-table")?.value ?? "",
    attackCriticalSuccessTable: root.querySelector("#attack-critical-success-table")?.value ?? "",
    attackCriticalFailureTable: root.querySelector("#attack-critical-failure-table")?.value ?? "",
    thresholdTable: root.querySelector("#threshold-table")?.value ?? ""
  };
}

function valuesForWorkflow(values) {
  const copy = { ...values };
  delete copy.source1Auto;
  return copy;
}

function buildPreconfigBlockFromDialog(root) {
  const values = valuesFromDialogRoot(root);
  const spell = spells[Number(values.spellIndex)];
  const attack = values.attackIndex === "" ? null : attacks[Number(values.attackIndex)];

  const resourceDefaults = [
    { name: sourceNameFromIndex(values.source1), amount: numberOrStringAmount(values.amount1, values.source1Auto) },
    { name: sourceNameFromIndex(values.source2), amount: numberOrStringAmount(values.amount2) },
    { name: sourceNameFromIndex(values.source3), amount: numberOrStringAmount(values.amount3) },
    { name: sourceNameFromIndex(values.source4), amount: numberOrStringAmount(values.amount4) }
  ];

  const block = {
    enabled: true,
    title: spell ? `${spell.name} - Cast` : CONFIG.title,
    showDialog: true,

    spellName: spell?.name ?? "",
    initialSearch: spell?.name ?? "",
    initialFilter: "all",

    baseCost: Number.isFinite(Number(values.enteredCost)) ? Number(values.enteredCost) : values.enteredCost,
    applySkillReduction: values.applyReduction,
    criticalSuccessMakesCostFree: values.critFree,
    failureCostPolicy: values.failurePolicy,
    criticalFailureCostPolicy: values.criticalFailurePolicy,

    linkedAttackName: attack?.name ?? "",
    rollLinkedAttack: values.autoRollAttack,
    rollDamageFollowOn: values.autoRollDamage,
    scaleDamageFromEnergy: values.scaleDamageFromEnergy,
    customDamageFormula: values.customDamageFormula || "",
    parserText: values.parserText || "",

    createEffectOutput: values.createEffectOutput,
    effectType: values.effectType,
    effectAmount: effectAmountForPreconfig(values.effectAmount, values.autoEffectAmount),
    autoApplyEffectOutput: values.autoApplyEffectOutput,
    allowSelfEffectRecipient: values.allowSelfEffectRecipient,

    resourceDefaults,

    criticalSuccessTable: tableNameFromId(values.criticalSuccessTable),
    criticalFailureTable: tableNameFromId(values.criticalFailureTable),
    attackCriticalSuccessTable: tableNameFromId(values.attackCriticalSuccessTable),
    attackCriticalFailureTable: tableNameFromId(values.attackCriticalFailureTable),
    thresholdTable: tableNameFromId(values.thresholdTable)
  };

  return `const PRECONFIG = ${JSON.stringify(block, null, 2)};`;
}

async function copyTextToClipboard(text, title = "Copied") {
  try {
    await navigator.clipboard.writeText(text);
    ui.notifications.info(title);
  } catch (err) {
    console.warn(`${CONFIG.title} clipboard copy failed, showing manual copy dialogue.`, err);
    new Dialog({
      title,
      content: `<p>Clipboard access was blocked. Copy this manually:</p><textarea style="width:100%; min-height: 360px; font-family: monospace;">${escapeHtml(text)}</textarea>`,
      buttons: { close: { label: "Close" } },
      default: "close"
    }, { width: 760, height: 540, resizable: true }).render(true);
  }
}

async function copyCurrentPreconfig(root) {
  const block = buildPreconfigBlockFromDialog(root);
  await copyTextToClipboard(block, "PRECONFIG block copied.");
}

function preconfiguredSetupLooksValid() {
  if (!PRECONFIG.enabled) return true;

  if (PRECONFIG.spellName && findIndexByName(spells, PRECONFIG.spellName) === "") {
    ui.notifications.warn(`Configured spell/power "${PRECONFIG.spellName}" was not found. Opening dialogue instead.`);
    return false;
  }

  if (PRECONFIG.linkedAttackName && findIndexByName(attacks, PRECONFIG.linkedAttackName) === "") {
    ui.notifications.warn(`Configured linked attack "${PRECONFIG.linkedAttackName}" was not found. Opening dialogue instead.`);
    return false;
  }

  const rows = PRECONFIG.resourceDefaults ?? [];
  for (const row of rows) {
    if (!row?.name) continue;
    if (resolveConfiguredSourceIndex(row) === "") {
      ui.notifications.warn(`Configured resource source "${row.name}" was not found. Opening dialogue instead.`);
      return false;
    }
  }

  return true;
}

function renderCastingDialog() {
new Dialog({
  title: CONFIG.title,
  content,
  buttons: {
    cast: {
      icon: '<i class="fas fa-wand-magic-sparkles"></i>',
      label: "Cast / Resolve",
      callback: html => {
        const values = valuesForWorkflow(valuesFromDialogRoot(getFormElement(html)));
        runCastWorkflow(values);
      }
    },
    cancel: {
      icon: '<i class="fas fa-times"></i>',
      label: "Cancel"
    }
  },
  default: "cast",
  render: html => {
    const root = html[0] ?? html;

    refreshSpellList(root);

    root.addEventListener("click", async event => {
      const refButton = event.target.closest?.(".gga-spell-ref-link");
      if (refButton) {
        event.preventDefault();
        event.stopPropagation();
        await openPageReference(refButton.dataset.refType, refButton.dataset.ref);
        return;
      }

      const copyButton = event.target.closest?.("#copy-preconfig");
      if (copyButton) {
        event.preventDefault();
        await copyCurrentPreconfig(root);
        return;
      }

      const parseButton = event.target.closest?.("#parse-profile");
      if (parseButton) {
        event.preventDefault();
        const parsed = parsedProfileFromDialog(root);
        applyParsedProfileToDialog(root, parsed);
        return;
      }

      const copyParsedButton = event.target.closest?.("#copy-parsed-preconfig");
      if (copyParsedButton) {
        event.preventDefault();
        const parsed = parsedProfileFromDialog(root);
        applyParsedProfileToDialog(root, parsed);
        await copyCurrentPreconfig(root);
        return;
      }

      const clearParserButton = event.target.closest?.("#clear-parser");
      if (clearParserButton) {
        event.preventDefault();
        const parserText = root.querySelector("#profile-parser-text");
        const customDamage = root.querySelector("#custom-damage-formula");
        if (parserText) parserText.value = "";
        if (customDamage) customDamage.value = "";
        const preview = root.querySelector("#parser-preview");
        if (preview) preview.innerHTML = profilePreviewHtml(null);
        return;
      }
    });

    root.addEventListener("keydown", async event => {
      const refButton = event.target.closest?.(".gga-spell-ref-link");
      if (!refButton || (event.key !== "Enter" && event.key !== " ")) return;
      event.preventDefault();
      event.stopPropagation();
      await openPageReference(refButton.dataset.refType, refButton.dataset.ref);
    });


    root.querySelector("#spell-search")?.addEventListener("input", () => refreshSpellList(root));
    root.querySelector("#spell-filter")?.addEventListener("change", () => refreshSpellList(root));
    root.querySelector("#spell-index")?.addEventListener("change", () => refreshSpellDetails(root));

    root.querySelector("#entered-cost")?.addEventListener("input", event => {
      event.currentTarget.dataset.lastAuto = "false";
      syncFirstResourceToCalculatedCost(root, false);
      refreshEffectDefaults(root, false);
      refreshCostPreview(root);
    });

    root.querySelector("#apply-reduction")?.addEventListener("change", () => {
      syncFirstResourceToCalculatedCost(root, false);
      refreshCostPreview(root);
    });

    root.querySelector("#amount-1")?.addEventListener("input", () => {
      markResourceSplitManual(root);
      refreshCostPreview(root);
    });

    ["#amount-2", "#amount-3", "#amount-4"].forEach(selector => {
      root.querySelector(selector)?.addEventListener("input", () => {
        markResourceSplitManual(root);
        refreshCostPreview(root);
      });
    });

    ["#source-1", "#source-2", "#source-3", "#source-4"].forEach(selector => {
      root.querySelector(selector)?.addEventListener("change", () => refreshCostPreview(root));
    });

    root.querySelector("#effect-type")?.addEventListener("change", event => {
      event.currentTarget.dataset.userSet = "true";
    });

    root.querySelector("#effect-amount")?.addEventListener("input", event => {
      event.currentTarget.dataset.autoSync = "false";
    });

    root.querySelector("#auto-effect-amount")?.addEventListener("change", event => {
      const amount = root.querySelector("#effect-amount");
      if (amount && event.currentTarget.checked) amount.dataset.autoSync = "true";
      refreshEffectDefaults(root, false);
    });

    root.querySelector("#profile-parser-text")?.addEventListener("input", event => {
      const preview = root.querySelector("#parser-preview");
      if (!preview) return;
      const parsed = parseProfileText(event.currentTarget.value);
      preview.innerHTML = parsed.raw ? profilePreviewHtml(parsed) : profilePreviewHtml(null);
    });
  }
}, {
  width: 1380,
  height: 1040,
  resizable: true
}).render(true);
}

if (PRECONFIG.enabled && !PRECONFIG.showDialog && preconfiguredSetupLooksValid()) {
  await runCastWorkflow(buildPreconfiguredValues());
} else {
  renderCastingDialog();
}

```

### Profile Examples

 GGA Spell / Power Casting Assistant v1.2.5 Profile Examples

 Browser mode

```js
const PRECONFIG = {
  enabled: false,
  title: "",
  showDialog: true
};
```

 RPM threshold profile with Innate Attack skill

```js
const PRECONFIG = {
  enabled: true,
  title: "RPM Burning Strike",
  showDialog: true,

  spellName: "Thaumatology",
  initialSearch: "Thaumatology",
  initialFilter: "skills",

  baseCost: 33,
  applySkillReduction: false,
  criticalSuccessMakesCostFree: true,
  failureCostPolicy: "none",
  criticalFailureCostPolicy: "full",

  linkedAttackName: "Innate Attack",
  rollLinkedAttack: true,
  rollDamageFollowOn: true,
  scaleDamageFromEnergy: false,
  customDamageFormula: "4d+2 burn",
  parserText: "Power of Auri\nSpell Effects: Greater Destroy Matter.\nInherent Modifiers: Damage, External Burning.\nTypical Casting: Greater Destroy Matter (5) + Damage, External Burning 4d+2 (2). 33 energy (11×3).",

  createEffectOutput: false,
  effectType: "none",
  effectAmount: "auto",
  autoApplyEffectOutput: false,
  allowSelfEffectRecipient: false,

  resourceDefaults: [
    { name: "Threshold", amount: "auto" },
    { name: "", amount: 0 },
    { name: "", amount: 0 },
    { name: "", amount: 0 }
  ],

  criticalSuccessTable: "",
  criticalFailureTable: "Critical Spell Failure Table",
  attackCriticalSuccessTable: "Critical Hit Table",
  attackCriticalFailureTable: "Critical Miss Table",
  thresholdTable: "Threshold Calamity Table"
};
```

 Native Lightning attack

```js
const PRECONFIG = {
  enabled: true,
  title: "Lightning",
  showDialog: true,

  spellName: "Lightning",
  baseCost: 4,

  applySkillReduction: true,
  criticalSuccessMakesCostFree: true,
  failureCostPolicy: "none",
  criticalFailureCostPolicy: "full",

  linkedAttackName: "Lightning",
  rollLinkedAttack: true,
  rollDamageFollowOn: true,
  scaleDamageFromEnergy: true,
  customDamageFormula: "",

  createEffectOutput: false,
  effectType: "none",
  effectAmount: "auto",
  autoApplyEffectOutput: false,
  allowSelfEffectRecipient: false,

  resourceDefaults: [
    { name: "FP", amount: "auto" },
    { name: "", amount: 0 },
    { name: "", amount: 0 },
    { name: "", amount: 0 }
  ],

  criticalFailureTable: "Critical Spell Failure Table",
  attackCriticalSuccessTable: "Critical Hit Table",
  attackCriticalFailureTable: "Critical Miss Table",
  thresholdTable: "Threshold Calamity Table"
};
```

 Major Healing

```js
const PRECONFIG = {
  enabled: true,
  title: "Major Healing",
  showDialog: true,

  spellName: "Major Healing",
  baseCost: 4,

  applySkillReduction: true,
  criticalSuccessMakesCostFree: true,
  failureCostPolicy: "none",
  criticalFailureCostPolicy: "full",

  linkedAttackName: "",
  rollLinkedAttack: false,
  rollDamageFollowOn: false,
  scaleDamageFromEnergy: false,
  customDamageFormula: "",

  createEffectOutput: true,
  effectType: "heal-hp",
  effectAmount: "auto",
  autoApplyEffectOutput: false,
  allowSelfEffectRecipient: false,

  resourceDefaults: [
    { name: "FP", amount: "auto" },
    { name: "", amount: 0 },
    { name: "", amount: 0 },
    { name: "", amount: 0 }
  ],

  criticalFailureTable: "Critical Spell Failure Table",
  thresholdTable: "Threshold Calamity Table"
};
```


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