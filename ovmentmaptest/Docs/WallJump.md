# Wall jump — revision 1

## Intent and motion contract
User-defined gameplay scenario, not footage reconstruction. Existing first-person player; no animation or camera changes. World units cm; +Z up. No specific scene positions or object labels are required.

Ordered beats: native jump -> contact any blocking wall face while airborne -> press Space -> launch away and upward -> press Space for the still-unused native double jump. Jump -> double jump -> wall contact -> wall jump is also allowed. Wall jumps are independent of, and must not reset or consume, the two native jump counts. Walking/running into a wall or merely walking off a ledge cannot grant a wall jump. After any actual native jump in that airborne period, airborne wall contacts can qualify.

## Proposed construction values
- Upward wall-jump velocity: 700 cm/s, matching current normal jumps.
- Away-from-wall horizontal velocity: 600 cm/s; preserve horizontal velocity tangent to the wall, remove its into-wall component.
- Qualifying wall normal: absolute world Z at most 0.3; floors, ceilings and shallow slopes excluded. Horizontal normal magnitude must exceed 0.5 before normalization.
- Contact grace: 0.18 seconds after a qualifying blocking capsule hit.
- Retrigger cooldown: 0.20 seconds after a wall jump; prevent duplicate launches from one input/contact burst. Further valid contacts can grant additional wall jumps.
- Space is an intentional jump request, not an automatic collision bounce.

## Implementation contract
Only /Game/FirstPerson/Blueprints/BP_FirstPersonCharacter.BP_FirstPersonCharacter changes. Native capsule-hit events feed wall-contact state; no per-object tags, object-class filters, level edits or collision changes. Existing Platformer hit handler remains connected. Wall jumps require IsFalling, an actual jump since last landing, recent wall contact, no active Platformer traversal and expired cooldown. Consume the contact allowance before calling LaunchCharacter; do not call native Jump or change JumpCurrentCount for wall jumps. Keep WASD air control.

Landing and zipline entry clear wall-jump eligibility/contact/cooldown. Existing sprint, slide, jump prompts and native double-jump paths survive. Nonblocking/decorative objects do not qualify unless they already have collision that blocks the player capsule.

## Verification
Implemented on the existing player Blueprint and compiled cleanly. Independent read-only static review passed: actual-jump eligibility, blocking capsule/wall filtering, Space wall-jump priority, native jump-count preservation, timer consumption/expiry, landing and zipline resets, and existing Platformer callbacks. Committed values match the construction values above.

Static paths checked: jump -> wall jump -> remaining native double jump; jump -> double jump -> wall jump; grounded wall contact rejected; walking off without a jump rejected; floor/ceiling hits rejected. These paths were inspected, not executed.

Runtime jump sequences, collision event delivery for individual props, contact timing, launch feel and multiplayer behavior remain untested. Nonblocking meshes are not made collidable by this feature.
