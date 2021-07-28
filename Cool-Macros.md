Use this page to share any cool macros you've created for NaN's GURPS 4th Ed. Game Aid for Foundry.

## Clear all Active Effects:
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
let doIt = async function() {
 // Add Rule of 14 modifier
 await GURPS.executeOTF("[+0 Rule of 14 *Max:13]")

 // save the list of modifiers (including Rule of 14)
 let modifiers = GURPS.ModifierBucket.modifierStack.modifierList

 // get a list of all selected tokens
 let selected = canvas.tokens.controlled

 // for each token
 for (let token of selected) {
  // select the current token
  await GURPS.executeOTF(`[/sel ${token.id}]`)

  // execute the Fright Check
  await GURPS.executeOTF(`[!Fright Check]`)

  // get the margin of success
  let actor = token.actor.id
  let mos = GURPS.lastTargetedRoll[actor].margin
  console.log(`Margin of Success = ${mos}`)

  // if failed, set to mentally stunned
  if (mos < 0) {
    console.log('failed')
    await GURPS.executeOTF(`[/st + stun]`)
  }

  // reset the modifiers 
  for (let mod of modifiers) {
   GURPS.ModifierBucket.addModifier(mod.modint, mod.desc)
  }
 }

 // clear the modifier bucket
 GURPS.ModifierBucket.clear()
}

doIt()
```