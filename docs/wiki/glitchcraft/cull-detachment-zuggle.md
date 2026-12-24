---
title: "Cull Detachment Zuggle"
uid: "R14"
draft: true
label: "CDTZ"
versions: ["1.0.0", "1.1.0", "1.1.1", "1.1.2", "1.2.0", "1.2.1", "1.3.0/1.4.0", "1.4.1", "1.4.2", "1.4.3", "Switch 2"]
credits: ["mulberry"]
date: "2026-07-11"
description: "Cull Detachment allows precise control of unculling Link in the menu, enabling load zuggle methods with lenient timing."
aliases: []
tags: ["culling", "zuggling"]
---

# Cull Detachment Zuggle

## Summary

By giving us a way to uncull Link at a precise time in the pause screen, Cull Detachment and Swap Resync allow easy zuggling of any equipment. The pause buffer timing windows range from lenient to infinite, at the cost of some setup. This method is a convenient way to [zuggle Master Swords](uid:5RG), zuggle equipment and fusable items exclusive to minigames, and zuggle any weapon on version `1.1.2`. The zuggle can also degrade into an SLD on some pause buffer timings.

!!!note "Zuggling without loading?"
	The methods listed here complete the zuggle by loading a different file. While it's theoretically possible to complete it with a fail drop instead, as with most zuggle setups, this has not been fully explored yet.

_Discovered by mulberry - July 11th, 2026_

## General Method

The exact steps will vary depending on the setup used, and SLD may limit which save files you can reload into, but the gist of every variant is this:

- Set up Cull Detachment, with the cull source SDC fully fused to some equipment (a shield is easier to work with)
- Equip the item to zuggle, and the FE parent of the Trigger item
- Cull Link using the glued SDC equipment
- If aiming to zuggle an undroppable weapon (Decayed or regular Master Sword), swap to some other droppable weapon, unpause, pause again
- Drop unrelated equipment to create buffer timing
	- For most players, 7 will be enough to create a lenient timing window
	- Players on the Switch 2 Edition should consider doubling that, since equipment drops twice as fast
	- You can drop up to 18 buffers without hitting the drop limit of 21, which should give you plenty of time
	- If your cull detachment setup doesn't depend on any unprotected dropped equipment, you don't even need to stop there
- Drop the zuggle target (or desynced weapon) and swap to something else of the same kind
- Pause buffer
	- Hitting the timing window guarantees zuggle; missing it **may** still guarantee SLD
- Unequip Trigger parent to uncull the SDC and Link
- Re-equip the Trigger parent to resync
- Drop the swapped-to equipment
- Reload another file without unpausing
- The target equipment will either be on Link's back/hand (load zuggle), or will have dropped in the new file at the same co-ordinates (SLD)

## Zuggle or SLD?

Getting the zuggle is ideal, but the SLD transfer method exists as a backup approach. Which transfer method you end up using will mainly depend on how you time your final pause, relative to the target's **zuggle drop frame**. This is the frame where the game has decided that the drop-queued target is allowed to drop off Link, but before the drop actually starts.

The above guide mentions to use an SDC stick full-fused to some equipment, which is often required, and never gives worse results. Other cull types are included below for completeness, but are usually not worth bothering with, especially on newer versions.

## Transfer results

<div class="opt-explicit-blocks">
<table>
	<thead>
		<tr>
			<th rowspan="2">Cull source</th>
			<th rowspan="2">Target equipment</th>
			<th rowspan="2">Game version</th>
			<th colspan="3">Timing of final <kbd>+</kbd> press vs zuggle drop frame</th>
			<th rowspan="2">Notes</th>
		</tr>
		<tr>
			<th>Before</th>
			<th>Exactly on</th>
			<th>1+ frame after</th>
		</tr>
	</thead>
	<tbody>
		<tr><th rowspan="2">Full-fused SDC equipment<br/>(anchor culling)</th>
			<th>Regular/Decayed Master Sword</th>
			<td>All</td>
			<td class="result-success" rowspan="2">✅ Load Zuggle</td>
			<td class="result-failure" colspan="2">❌ Deleted</td>
			<td>It's never possible to SLD an undroppable Master Sword</td>
		</tr>
		<tr>
			<th>All other equipment</th>
			<td>All</td>
			<!-- Load Zuggle -->
			<td class="result-proceed" colspan="2">⚠️ SLD</td>
			<td>If nothing else unculls Link, the SLD window lasts forever</td>
		</tr>
		<tr><th rowspan="4">SDC only<br/>(physical culling)</th>
			<th>Regular/Decayed Master Sword</th>
			<td rowspan="2"><code>1.2.0</code>+</td>
			<td class="result-failure">❌ Always invizuggles</td>
			<td class="result-failure" colspan="2">❌ Deleted</td>
			<td/>
		</tr>
		<tr>
			<th>All other equipment</th>
			<!-- version -->
			<td class="result-failure">❌ Always invizuggles</td>
			<td class="result-proceed">⚠️ SLD</td>
			<td class="result-failure">❌ Deleted</td>
			<td>This is just Portacull SLD, but with more effort</td>
		</tr>
		<tr><th>Regular/Decayed Master Sword</th>
			<td rowspan="2"><code>1.0.0</code>–<code>1.1.2</td>
			<td class="result-success" rowspan="2">✅ Load Zuggle</td>
			<td class="result-failure" colspan="2">❌ Deleted</td>
			<td/>
		</tr>
		<tr><th>All other equipment</th>
			<!-- old world ver -->
			<td class="result-proceed" colspan="2">⚠️ SLD</td>
			<td/>
		</tr>
		<tr><th rowspan="3">SDC parent only<br/>(intangible culling)</p></th>
			<th>Regular/Decayed Master Sword</th>
			<td>All</td>
			<td class="result-success" rowspan="3">✅ Load Zuggle</td>
			<td class="result-failure" colspan="2">❌ Deleted</td>
			<td rowspan="3">Intangible-only culling is unusable from the Prologue, minigames, boss fights, and anywhere else that prevents you leaving</td>
		</tr>
		<tr><th rowspan="2">All other equipment</th>
			<td><code>1.2.0</code>+</td>
			<!-- Load Zuggle -->
			<td class="result-proceed">⚠️ SLD</td>
			<td class="result-failure">❌ Deleted</td>
		</tr>
		<tr><!-- other -->
			<td><code>1.0.0</code>–<code>1.1.2</code></td>
			<!-- Load Zuggle -->
			<td class="result-proceed" colspan="2">⚠️ SLD</td>
		</tr>
	</tbody>
</table>
</div>

The additional steps needed to successfully unzuggle a regular/Decayed Master Sword are documented in Master Sword Liberation.

### Post-SLD Retrieval

If you transfer with SLD, you will have to retrieve it before going through another loading screen, so you will need to load directly into a file where the target's drop point:

- is inbounds in the new map
- is close by, if in the overworld

Load Zuggle is guaranteed to transfer no matter what you select, so any file will work. You can even return to the title screen (e.g. to switch between files on Switch 2 Edition) and still zuggle successfully.

