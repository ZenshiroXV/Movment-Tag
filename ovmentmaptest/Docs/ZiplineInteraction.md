# Zipline interaction

The first-person character stores a nearby zipline while overlapping its grab zone. A local-player widget displays “E to interact”. Pressing E while still overlapping requests a ride, then clears the prompt. Leaving range also clears it.

Zipline_BP uses “Interactable Zipline” at actor tag index 0 so the existing Platformer component's automatic discovery cannot use it. RequestInteraction temporarily sets that entry to “Platformer Actor”, calls the existing component overlap handler, then restores the manual-interaction entry. Other indexed tag data is preserved. Other Platformer actors keep their existing behavior.

The pulley drop and post-launch air control settings are unchanged. The existing Platformer component was not modified; an attempted edit was reverted after an existing unresolved graph link prevented conversion.

Verification: zipline and player Blueprints compiled; the prompt widget compiled and its designer preview was inspected. Gameplay interaction and multiplayer behavior have not been runtime-tested.
