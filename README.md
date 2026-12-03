# Classic Light Visuals 0.4.0

Restores a classic light-bulb marker for Ambient Lights in Foundry VTT V14. The overlay is white while a light is active and red while Foundry considers the light switched off. It is drawn over the V14 light-origin handle, rather than changing the light's data or replacing Foundry's interaction object.

## Install

1. Stop Foundry VTT.
2. Copy the complete `classic-light-visuals` folder into `Data/modules/`.
3. Start Foundry and open **Game Settings → Manage Modules**.
4. Enable **Classic Light Visuals**.
5. Open **Game Settings → Configure Settings → Module Settings** and adjust **Classic Light Visuals: Glühbirnen-Größe**.
6. Switch to the Lighting layer or reload the scene to see the bulb markers.

## Settings

- Default size: 40 screen pixels.
- Range: 20–96 screen pixels.
- Scope: client. Each user can choose their own size.

## Technical notes

- Uses the V14 `AmbientLight.controls.handles` accessor and the `drawAmbientLight`, `refreshAmbientLight`, `updateAmbientLight`, `canvasReady`, and `canvasPan` hooks.
- The overlay sprite is non-interactive. Foundry's original light handle remains responsible for selecting and moving lights.
- The overlay uses Foundry's native `_isLightSourceDisabled()` state check and switches between the white and red SVG textures when the light is updated.
- The module does not update Scene documents, light radii, intensities, visibility, or permissions.
- It is independent of `token-light-controls` and does not modify Scene Controls.

<img width="3440" height="1440" alt="grafik" src="https://github.com/user-attachments/assets/bac6f37e-fc0b-4ba7-97af-f0d1db2d3c4d" />

