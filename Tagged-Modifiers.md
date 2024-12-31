## How do tags work?
Tags are identifications that allow you to cross-reference the roll with their existing "modifiers":
* In the _effect modifier_, you add the tags that identify that bonus or penalty. Ex. `+1 to camouflage #hide`
* In the skill, spell, attack, defense or damage (the _source of the roll_), you tell the system which tags it should look for before making the roll. Ex. `hide, scout`

Using the example above, using an Actor which have the **Camouflage** skill and the _Cloth Armor_ equipment:

On Actor Component or Item editor for the `Camouflage` skill, add on the `Modifier Tags` field the tag `hide`:

![image](https://github.com/user-attachments/assets/600c0089-dfe2-4245-8a13-8cf8bfca7fba)

On Actor Component or Item editor for the `Cloth Armor` equipment, inside `Modifiers` tab, add the following modifier: `+1 to camouflage #hide`

![image](https://github.com/user-attachments/assets/19bce9e4-5b1a-4511-964f-c5efbd2c1a51)

Click on the Actor, you will see on the Effect Modifiers Popout:

![image](https://github.com/user-attachments/assets/4b2b40e1-d110-478e-9356-1ba6393b33cb)

Click to roll `Camouflage`. On the Modifier Bucket you will see the modifier automatically selected:

![image](https://github.com/user-attachments/assets/28bc4cc7-937f-445d-90ef-72e2f53becc5)

## Where modifiers can be saved?

Usually a third party is the reason for the existence of this modifier, or in other words, the _modifier's origin_. For example, it can be an advantage, a piece of equipment, a spell, etc. This is where you can optionally save the modifier.

You don't need to find the modifier's origin - it's just a way to organize them. In fact, you can add all your modifiers in Character Sheet's Conditional and/or Reactions sections or inside the Effect Modifiers Popout.

With this in mind, the options for saving modifiers are:
* In the trait that originated the modifier, within the Actor Sheet.
* In the `Conditional Modifiers` section of the Actor's Sheet
* In the `Reaction Modifiers` section of the Actor's Sheet
* In the `Effect Modifiers` popup of the system.

For example, you can create a custom modifier, directly on the Effect Modifiers Popout, clicking on button (+):
![image](https://github.com/user-attachments/assets/045b4d43-6bb7-4d79-b010-2b23efa6518f)

For example, you can use the reserved `#skill` tag to create modifiers to all skills (more on that later). On the previous example, add the `+1 divine guidance #skill` on the popout:

![image](https://github.com/user-attachments/assets/d2a3d2e0-d03d-4a7e-b750-f28c0431035a)

Clicking on **Camouflage** skill again and you will see now the two modifiers:

![image](https://github.com/user-attachments/assets/4b55460a-4292-4f84-90b4-a06599abe0a8)

## Modifier with tags format
The format is `<modifier> <description> <#tag1> <#tag2>...` 
* You can add as many tags as you want. 
* Tags accept only letters, numbers and underscores. `#foo` is good, `#b@r` is bad. 

Some examples:
* `+1 from first aid kit #heal`
* `+2 to elemental spells #fire #water #earth #air`
* `-1 broken aim #combat #ranged`

## The `Effect Modifiers` popup
Use this window to create custom modifiers and to see the list of Actor modifiers. **Only the modifiers listed here** will be searched for the roll and be added automatically if they have the correct tags.

![image](https://github.com/user-attachments/assets/9d6b0ff1-d910-42fc-b45d-0998bf7775cb)

This window shows the following information:
* The modifier's description.
* The modifier's origin or the source of the roll (calculated by the system).
* The modifier's tag list.

Modifiers with a "**custom**" origin are those created by the user. 
* To create a new custom modifier, use the (+) button.
* To update the list, use the **refresh** button.

### Deleting modifiers
* To delete a custom modifier, simply right-click on it in the popup.
* To delete a saved modifier, on right-click, system will open the Item or the Sheet (for actor components)
* To delete all modifiers, use the delete button. Note that if you click the `refresh` button, all modifiers saved on the player's sheet will be added again.

## Reserved Tags 
Reserved tags are special tags destined for rolls that do not have an item or actor component to represent, such as attribute tests (ST, Will, etc.), character checks (vision, fright check, etc.), or skill/spell groups.

You can define (or delete) these tags in the Foundry settings:

![image](https://github.com/user-attachments/assets/78e12732-7873-4c1f-be4c-c4d7904bfb36)

* You can change or remove default reserved tags.
* On this screen you can also disable auto add tagged modifiers

