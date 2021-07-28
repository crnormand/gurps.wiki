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