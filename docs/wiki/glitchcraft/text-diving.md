---
title: "Text Diving"
uid: "EJR"
description: "Any object with a transitive dependency on Link will move during dialog."
credits: ["Aergyl"]
draft: true
---

# Text Diving

Link's equipment needs to be able to move during text dialogs, even if that just means going along with his idling animation. To make this work, the game allows anything with a dependency on Link (as well as Link himself) to do its normal physics updates during dialog scenes. It makes no further restrictions on what those physics updates can _do_, and a lot of other normal positional triggers are disabled during these cutscenes, opening up new movement possibilities.

The simplest way to enable text diving on an object is to either cold fuse or fuse entangle it to a piece of equipment, and equip that fuse parent during a dialog scene. Text diving properties will also pass transitively through these partial fuse connections, as well as through Ultrahand glue.

The term 'text diving' is often used as a transitive verb for the object being granted mid-cutscene movement. For example, an instruction to 'text dive a wing off the cliff' would mean:

- create a transitive dependency on the wing to Link, so that it can move during dialog;
- set up the motion on the object that allows it to fall off the cliff;
- enter some text dialog, so that the wing keeps moving;
- stay in the dialog until enough movement has passed, as advised by the wider setup.

_Discovered by Aergyl – date unknown_

# Possibilities

Some normal game behaviours do _not_ happen during text dialogs, which allows equipment to move in ways or to places that wouldn't be otherwise possible. This includes:

## Suspended Actor Destruction

Some object actor deletion methods don't occur during dialogs:

- Master Swords (regular and Decayed) can drop off Link during a text dialog [without being deleted](uid:IK1).
- _TODO: confirm whether FarDelete is suspended for text dived objects, even if just temporarily_

## Text Diving Link Into The Depths

By text diving an object that Link is standing on while over a chasm (or out of bounds under the Surface), Link can enter the depths during a dialog scene:

- Any objects preserved on the Surface (or text dived into the Depths with Link) will continue to exist, and will likely lose their usual restrictions on using abilities with them.
	- This is used in some setups to steal the Infinity Balloon (normally prevents Ultrahand/Fuse) and Infinity Board (usually prevents Fuse) from Lookout Landing. The stolen object can be fused to a weapon or shield, and taken to Pelison for de-attaching later.
	- The Infinity Wing from the Eventide Island minigame is stolen in a similar way, by text diving it into the Depths through the island's chasm while Branli scolds you for not playing by the rules.
- Text Diving Link down to the Army platform to trigger the final boss rush was used in the first ever successful Great Sky Island skip.
	This is the only known event trigger of a high enough priority to override the voidout for leaving an imcomplete GSI.

## Zonai Devices

Zonai Devices are the exception here; they do not move at all during dialog. The same dependency connection that enables text diving on other objects will allow these devices to stay _active_ during dialog, but they won't move from their current position.

That said, this exception has some exceptions of its own. A small handful of Zonai Devices _are_ able to move during a text dive:

- The '03 Stick' (`SpObj_ControlStick_A_03`), a Steering Stick that spawns as part of some enemy vehicles in Yiga camps throughout the Depths
- The Infinity Wing from the Eventide Island minigame
- The motor and fan combo from inside Gemimik Shrine, including autobuilt counterparts

Note
