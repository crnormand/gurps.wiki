Use this page to share any cool macros you've created for NaN's GURPS 4th Ed. Game Aid for Foundry.

## Clear all Active Effects
Type: Script

Description: Clears all effects on the selected token.

```js
let effect = async function() {
  const effect = _token.actor.effects.contents;
  for (let i = 0; i < effect.length; i++) {
    let condition = effect[i].data.label;
    let status = effect[i].data.disabled;
    let effect_id = effect[i].data._id;
    console.log(`condition: [${condition}] status: [${status}] effect_id: [${effect_id}]`)
    if (status === false) {
        await _token.actor.deleteEmbeddedDocuments("ActiveEffect", [effect_id]);
    }
  }
}

effect();
```

## Last Targeted Roll demo (and Margin of Success)
Type: Script

Description: Shows the use of the `GURPS.lastTargetedRoll` variable and how to get information such as margin of success from it.

```js
let actor = game.actors.getName("Arne Arneson");
let data = GURPS.lastTargetedRoll[actor.id];
console.log(`check: [${data.thing}], modified target: [${data.finaltarget}], roll total: [${data.rtotal}], margin of success: [${data.margin}]`)
```

## Mass Fright Check
Type: script

Description: Make a Fright Check for every selected token, using the current Modifier Bucket modifier. If there is a failure, set the token to have the "Stunned" status effect.

```js
async function check() {
 // Add Rule of 14 modifier
 await GURPS.executeOTF("[+0 Rule of 14 *Max:13]")

 // save the list of modifiers (including Rule of 14)
 let modifiers = GURPS.ModifierBucket.modifierStack.modifierList

 // get a list of all selected tokens
 let selected = canvas.tokens.controlled
 
 // save the original actor
 const originalActor = GURPS.LastActor

 // for each token
 for (let token of selected) {
  // select the current token
  GURPS.SetLastActor(token.actor)

  // execute the Fright Check
  await GURPS.executeOTF(`[/if ![Fright Check] [/st + stun]]`)

  // reset the modifiers 
  for (let mod of modifiers) {
   GURPS.ModifierBucket.addModifier(mod.modint, mod.desc)
  }
 }

 // clear the modifier bucket
 GURPS.ModifierBucket.clear()
 
 //restore last actor
 GURPS.SetLastActor(originalActor)
}

check()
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

## Scale Lighting
Type: Script

Contributor: Iconat20 (Discord)

Description: It scales all the lights' dim and bright values by dividing them by three. Which is the factor needed when you change the grid size from 140 to 84 and grid units from 5ft to 1yd. Specific I know but it's useful when downloading pre-made foundry scenes from someone who made it for D&D.

```js
canvas.lighting.updateAll(light => ({bright: light.data.bright / 3, dim: light.data.dim / 3 }))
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

## Roll an Attack and Automatically Roll on Critical Hit Table
Type: Script

Contributor: Nick Coffin, PI (for Nose)

Description: Just what the title says.

```js
// Attack with Rapier
GURPS.executeOTF('A:Rapier')

// if the attack roll was a Critical Success...
if (GURPS.lastTargetedRoll.isCritSuccess) {

  // Find a roll table with name 'Critical Hit'
  let tname = 'Critical Hit'
  let tables = game.tables.contents.filter(t => t.name.match(tname))

  // if found, roll on the table and display to the chat
  if (tables.length == 1) {
    let table = tables[0]
    let r = await table.roll()
    table.draw(r)
  }
}
```

## Create and Toggle an Active Effect
Type: Script

Contributor: Nick Coffin, PI (for Nose)

Description: Demonstrates creating a new Active Effect and applying it to selected tokens. This example only adds effect modifiers. Toggling turns the effect on if it is currently off, or turning it off if currently on.

```js
// get selected tokens
let tokens = canvas.tokens.controlled

if (tokens && tokens.length > 0) {
 // create a new effect
 let effect = {
  icon: 'systems/gurps/icons/statuses/number-3.webp',
  id: 'distraction',
  label: 'Distraction',
  changes: [{
    key: 'data.conditions.target.modifiers',
    value: '-3 for Distraction',
    mode: 2 // ADD
   }]
 }

 // toggle the effect for all selected tokens
 for (let token of tokens) {
  token.toggleEffect(effect)
 }
}```
