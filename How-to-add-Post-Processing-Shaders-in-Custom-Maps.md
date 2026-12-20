# Adding Post Processing to an Atlyss Map (Unity BRP)

## Requirements

- The current unity version of atlyss `2022.3.62f2`
- Post Processing package (PPv2) installed in the project.
- [AtlyssPostProcessing](https://thunderstore.io/c/atlyss/p/Marioalexsan/AtlyssPostProcessing/) by Marioalexsan for Post Processing to work in Atlyss

## 1. Install the Post Processing package

1. Open **Window > Package Manager**.
2. Set the dropdown to **Unity Registry**.
3. Search for **Post Processing** and click **Install**.

If it doesn't appear, click the **+** button, choose **Add package by name**, and enter `com.unity.postprocessing`.

## 2. Create a Post Processing layer

1. Open **Edit > Project Settings > Tags and Layers**.
2. Add a new layer named `PostProcessing` in Layer 31.

The layer is what links your Volume to the camera, so keep the name consistent.

## 3. Add a Post Process Volume

1. In your scene, create an empty GameObject (**GameObject > Create Empty**) and name it `PostProcessVolume` or whatever name you want it to be.
2. Set its layer to `PostProcessing`.
3. Click **Add Component** and add **Post-process Volume**.
4. Disable `Is Global` so the effects apply only in your map. If enabled, it leaks towards other maps to the host.
5. Click **New** next to the Profile field to create a profile asset. Save it somewhere in your project, for example `Assets/PostProcessing`.

## 4. Add effects to the profile

With the volume selected, click **Add effect...** in the profile. Common choices:

- **Bloom**: soft glow around bright areas. Keep Intensity low to avoid washing out the scene.
- **Color Grading**: tone, contrast, saturation, and overall mood.
- **Ambient Occlusion**: adds contact shadows in corners and crevices. It can look off on characters, I recommend leaving this off if you don't like see through ambient occlusions on your character for some reason.
- **Depth of Field**: blurs distant or near objects.
- **Auto Exposure**: adjusts brightness automatically.
- **Vignette**, **Chromatic Aberration**, **Grain**: stylistic extras, best used lightly.

Tick the checkbox next to each parameter to override it, otherwise the default value is used.

## 5. Set up the camera layer

This is already setup for you in AtlyssPostProcessing mod. However, if you wish to see effects, I'd recommend creating a camera or using the skybox camera in the scene.
For effects to render, the camera needs a **Post-process Layer** component:

1. Select your scene camera (or the camera used for testing).
2. Add the **Post-process Layer** component.
3. Set **Layer** to `PostProcessing`.
(You do not need Anti-Aliasing.)

Certain effects wont show on Skybox camera, so it is recommended to make your own and going into the game view instead of scene view.
(Do not publish your map with a custom camera you made for post processing or **Post-process Layer** in the skybox camera

## 6. Test it

1. Preview in the Scene or Game view with the test camera.
2. Build your map.
3. Load the map in Atlyss and compare it to the editor preview.

Lighting, exposure, and AO often look different in-game, so expect to tweak values after the first build.

## Troubleshooting

| Problem | Likely cause | Fix |
|---|---|---|
| No effects in editor | Camera missing Post-process Layer, or layer mismatch | Check the layer on both the camera and the volume |
| Scene too bright or dark | Auto Exposure or HDR color grading | Narrow the EV range, or lower Post-exposure |
| Characters look dirty or dark | Ambient Occlusion too strong | Lower Intensity or disable AO or just disable it completely |
| Everything looks blurry | Depth of Field focus distance wrong | Adjust Focus Distance and/or Aperture or lower the effect |
| Bloom blows out highlights | Intensity or Threshold too aggressive | Lower Intensity, raise Threshold |

## Tips

- Change one effect at a time so you can see what each one does.
- Keep Bloom and DOF subtle to avoid weird bright game objects and blurry maps.
- Duplicate your profile before experimenting so you can revert easily.
- Test with a player character in the scene, since some effects react differently to character models than to the environment (you can use the poon.fbx provided in the Atlyss asset rip.)

## More Information

For more information, Check out the official documentation for Post Processing Stack v2 by Unity.
- [Post Processing Stack v2 Documentation](https://docs.unity3d.com/Packages/com.unity.postprocessing@3.4/manual/index.html)
- [Getting Started](https://docs.unity3d.com/Packages/com.unity.postprocessing@3.4/manual/Quick-start.html)