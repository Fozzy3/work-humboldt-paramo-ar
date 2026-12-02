<p align="center"><img src="docs/assets/banner.svg" width="100%" alt="Páramo AR: Android AR app that brings páramo fauna to your room"></p>

Colombian Páramo Experience AR, an augmented reality demo for Android built in November 2021 for the Instituto Humboldt, whose name, logo and package id (`com.InstitutoHumboldt.ColombianParamoExperienceAR`) the project carries. It shows animals and plants of the Colombian páramo on surfaces the phone camera detects.

> **Status:** finished in 2021. Kept as an archive; not maintained.

## What it does

- Plays an intro video, then opens a menu with the Humboldt branding and a carousel of three scenes.
- Detects planes with AR Foundation and ARCore and places a prefab where the user taps (`PlaceOnPlane.cs`).
- Brings 3D models of páramo fauna: spectacled bear, baby tapir, hummingbird, hare and deer, plus three sizes of frailejón, bushes and rocks.
- Hides an object when something collides with it (`ManagerCollisions.cs`).
- The last commit reads "Demo primera escena fauna funcional": the first fauna scene works as a demo.

## Stack

Unity 2020.3.21f1 · C# · AR Foundation 4.1.7 · ARCore (Android 7.0+, API 24) · DOTween · DoozyUI · TextMeshPro

## Run it

Untested since 2021. Open the folder with Unity 2020.3.21f1, add `Assets/Scenes/MyScenes/MainScenes.unity` and `Assets/Scenes/SampleScene.unity` to the build (they already are in `EditorBuildSettings`), switch the platform to Android and build to an ARCore-capable phone.

## Structure

```
Assets/
  Scenes/         MainScenes (menu) and SampleScene (AR)
  Scripts/        intro, scene carousel, plane placement, collisions, camera
  Art/            3D models, textures, terrains, menu UI, intro video
  Prefads/        prefabs for animals, plants, rocks and AR planes
  Imagens/        páramo photos for the scene carousel
  Packages/       DOTween and DoozyUI
  XR/             AR Foundation and ARCore settings
Packages/         Unity package manifest
ProjectSettings/  Unity project settings
```

## Credits

Carlos Mora and Brayan Elian Jaimes (darkelian).
