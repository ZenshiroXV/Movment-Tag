# Player movement — revision 2

## Latest tuning
Walking retains the existing 600 cm/s speed. Hold Left Shift to sprint at 1.75 times the cached walking speed (1050 cm/s at the current baseline); releasing Shift restores walking. Crouching/sliding suppress sprint speed and releasing crouch restores it if Shift remains held.

Both native jumps now use JumpZVelocity 700 cm/s, increased from 420 cm/s, with gravity unchanged. This increases height and airtime rather than adding an artificial horizontal launch; WASD air control and sprint determine horizontal travel.

The slide camera drops an additional 24 cm below the normal crouched camera. Camera updates share the native crouch height adjustment and the slide state, so entering/exiting a slide or crouch cannot leave the extra slide offset applied.

These changes compiled and were statically inspected; runtime movement feel and camera clearance are not yet tested.

## Implemented assets
- Player: @/Game/FirstPerson/Blueprints/BP_FirstPersonCharacter.BP_FirstPersonCharacter
- Double jump UI: @/Game/FirstPerson/UI/WBP_DoubleJumpPrompt.WBP_DoubleJumpPrompt

## Controls and scenario
This is an original gameplay extension using the user's explicit scenario, not a footage recreation. World units are centimeters; time is seconds. Existing locomotion animation, WASD air control and E zipline interaction are retained.

### Crouch and slide
Hold Left Ctrl on the ground to crouch. At horizontal speed of at least 350 cm/s, pressing it also starts a slide along the horizontal velocity direction. The native crouch capsule half-height is 48 cm versus the standing half-height of 96 cm. Crouch callbacks lower and restore the first-person camera by the native capsule height adjustment.

Slide construction values: initial speed 900 cm/s, maximum duration 1.0 s, end-speed threshold 200 cm/s, ground friction 0.5, walking braking deceleration 350 cm/s². These player variables remain editable. The slide ends on release, timeout, low speed, leaving the ground, or a Platformer action becoming active. Ending restores the walking friction, braking and crouched-speed values cached at BeginPlay. Ordinary WASD acceleration is skipped only during the slide, not after it. Hold Ctrl after the timed slide to remain crouched; release requests standing, subject to native standing clearance.

### Double jump
BeginPlay sets native JumpMaxCount to 2. Space uses the existing Enhanced Input jump action, including release-to-stop-jumping. The first actual OnJumped callback shows 'SPACE to double jump'; the second hides it. Landing and explicit zipline entry also hide it. Native jump counting is responsible for limiting jumps and resetting the count when grounded. Touch jump uses the same request path. A jump request from crouch queues until native uncrouch succeeds. Jumping while attached to an active zipline is blocked.

The prompt is white text on a translucent dark border, centered at normalized screen (0.5, 0.8), below the existing zipline prompt at (0.5, 0.72). No UI animation is added.

## Imported packs detected
- @/Game/FreeAnimationLibrary: includes directional crouch loops, crouch idle, slide, jump and fall clips.
- @/Game/DynamicFalling: includes directional rolling clips; not assigned for this request.
- Existing @/Game/3DPlatformerGameBundle supplies the current traversal system.

Relevant imported slide: @/Game/FreeAnimationLibrary/Animations/Slide/anim_Slide_L.anim_Slide_L (47 frames at 30 fps, about 1.57 seconds). Crouch idle: @/Game/FreeAnimationLibrary/Animations/Crouch/anim_Crouch_Idle.anim_Crouch_Idle.

## Deferred animation integration

The source slide was subsequently reviewed in motion and confirmed to be a genuine low left-hip floor slide, not crouched walking. A copy is prepared at @/Game/FirstPerson/Anims/AS_Slide.AS_Slide, duration 1.5666667223 seconds, with Force Root Lock enabled and root-motion extraction disabled. The original clip is unchanged. The required CompatibleSkeletons edit was refused by VFS because the Skeleton family has no editable reverse lane. No compatibility change or player animation wiring landed in this pass; the prepared clip is not assigned to the player.
The imported clips reference @/Game/FreeAnimationLibrary/Demo/Characters/Mannequins/Meshes/SK_Mannequin.SK_Mannequin; the player's body uses @/Game/Characters/Mannequins/Meshes/SK_Mannequin.SK_Mannequin. Neither available skeleton render declares cross-compatibility. Read-only bone hierarchy/reference-pose/root-track inspection was refused, so compatibility and root displacement remain unknown. No imported clips were assigned and neither skeleton nor animation Blueprint was modified. Crouch/slide currently have collision, movement and camera behavior, not the imported full-body animation poses.

## Verification
The modified player Blueprint and new UI widget compiled cleanly. The designer preview shows the exact prompt without clipping. A read-only player default-object check confirmed capsule collision is Query and Physics with the Pawn profile. An independent static review passed the implemented controls, slide restoration, two-jump limit, prompt lifetime and preserved traversal handlers. Movement behavior and UI timing have not been observed in a running game; multiplayer prediction/replication is not implemented or verified for the custom slide. Imported animation compatibility and motion remain unverified.
