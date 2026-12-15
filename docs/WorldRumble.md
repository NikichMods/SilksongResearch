# World rumble • static evidence

Windows Steam 1030300 build 27374781, PlayerSettings 1.1.33404, BuildMetadata revision 33404, Unity 6000.0.61f1. Assembly-CSharp.dll SHA256 FA5ED2CDBA017D457C745A4181EAF6573165EAF6A2B1D4BA2C80F6F9318A13D4, MVID 0f04ab70-e438-45ea-a360-a5dc129ea0d7. Inspected managed IL with Mono.Cecil and serialized references with UnityPy 1.25.4. No live playback evidence. Consumer [Distant Echoes](https://github.com/NikichMods/DistantEchoes).

## Ownership and selection

Resolve the WorldRumbleManager script in monoscripts and follow the component in coremanagers_assets__gamecameras (path ID 5713012722385551257). This persistent manager has isInScene false. OnSceneStarted selects a group by player tests and scene rules, can resume an active sound through a crossfade, cancel or restart the wait. The first five groups test blackThreadWorld true, send BLACK THREAD WORLD SHAKING and have one rumble each with wind multiplier 1 and ABYSS ROAR START/STOP thresholds. A sixth unconditioned group has different timing and no such register. Do not equate every world rumble with Act III.

DoRumbles iterator MoveNext requests GetWaitTime(0) initially and after prevention, then DoNewRumble() returning the next WaitForSeconds input. GetWaitTime draws the group gap (45–280 s for those five), adds clip time, commits WaitStartTime and WaitEndTime, records SoundEndTime separately. Scene-local managers have a different first draw. Room changes can restart waits. ForceRumble and DoRumbleNow also call DoNewRumble, with serialized EventResponders and a PlayMaker TriggerWorldRumble route. A universal skip or attenuation at that method also affects forced calls.

## Presentation

### Map zones and local overrides

Steam 1.1.33404, same IL and UnityPy evidence as above. Read CustomSceneManager.mapZone and WorldRumble on the scene components in scenes_scenes_scenes. GameManager.GetCurrentMapZoneEnum caches the map zone by manager version and can return NONE. GetSceneRumbleGroup and CanRumbleInScene use the scene policy (MapZone 0, Enabled 1, Disabled 2), group order, explicit inclusions and 64-bit zone masks. In MapZone mode mask matches also require the map lookup flag. Zone membership alone does not establish a live event.

| Zone | Sampled scene bindings | Native Act III routing in MapZone mode |
|---|---|---|
| ABYSS 37 | All fourteen abyss_* bundles, plus room_diving_bell_abyss and its fixed variant. abyss_09 and abyss_cocoon are Disabled, the other fourteen use MapZone. | Base group, no unique Abyss audio group |
| PHARLOOM_BAY 14 | Bay_01, 02, 03, 05, 06 and others | First four explicitly included in UNDERSEA. Bay_06 can fall through to base. |
| KELP_FOREST 42 | Bay_Cave rooms | KELP |
| BAY_FORT 43 | Bay_Fort rooms | UNDERSEA |
| UNDERSEA 44 | Bay_Island interiors and Bay_Mansion | UNDERSEA, except Bay_Submersible is explicitly selected by KELP first |
| PEAK 24 | Peak rooms | PEAK group also explicitly includes Slab_22 and Peak_Mask_Maker |

Bay_04 is SWAMP 36. Bay_Open_Sea is Disabled. Two examined Bay boss bundles had no matching direct CustomSceneManager component. Do not classify all content by file prefix or infer DLC ownership from these zones. These are serialized inputs, not a census of reachable areas.

Serialized TransitionPoint destinations on this build link Bay_03 → Bay_04 → Shadow_23 and Bay_02 → Bay_05 → Aqueduct_05. These give two candidate routes for checking changes in map zone and audio. The links alone do not establish which gates are traversable in a particular save.

Native camera magnitudes are 0.02 for KELP, 0.0325 for UNDERSEA, PEAK and CRADLE CHALLENGE and 0.05 for base. All five groups have identical random gap bounds. OnSceneStarted can switch audio source mid-event without starting a new rumble. Treat room selection and event lifetime separately.

### Sound and image

Each of the five selects one of the same four abyss_quake_2d_combined_01 through _04 clips in blackthread_assets_all (9.4–15.52 s). Single non-looping source into Atmos in audioobjects_assets_all. KELP, UNDERSEA, PEAK, CRADLE CHALLENGE and base gains respectively 0.2, 0.4, 0.65, 0.65, 1. Bay_Submersible is explicitly included in the first group. RumbleSoundSource.UpdateVolume combines initial, fade and self gains. GetVolumeMultiplier supplies the transition factor at onset and on curve updates. No separate cry and rumble stems there.

CameraShake.GetOffsetAndRotation emits CurveEvaluated before GetTargetOffset consumes OnProcessMagnitude (including VentRegion multipliers). The callback OnRumbleCurveEvaluated drives event thresholds, active objects, wind, volume and alpha. The base variant's FadeWithRumble points to Proxies with Contrast and Desaturate retargets (0.50–0.55 and 0–1). Other four references are null. AlphaSelf triggers RefreshAlpha in TeamCherry.NestedFadeGroup. No dedicated music attenuation input established here. Preserve event broadcasts and shared mixer state. Do not extrapolate to other scene assets, perceived intensity or other revisions.

## Duration and controller feedback

Same build, static evidence. All five blackThreadWorld entries have zero length bounds. WorldRumble.GetLength therefore uses the chosen clip duration. DoNewRumble starts AudioSource.Play separately, then uses GetLength for CameraShake.Setup, particles when enabled and GetWaitTime. Shortening that value alone would not trim the audio and could change event thresholds in time and scheduling.

CameraShake.GetVibrationStrength evaluates Curve at elapsed time divided by length and multiplies by vibrationStrength. CameraShakeTracker.UpdateShake passes that value to the active VibrationEmission.SetStrength. Camera offset modifiers do not participate. For these five entries the curve reaches full strength at 20% and holds until about 65%, then falls to zero. Serialized strengths in group order are 0.14, 0.2275, 0.2275, 0.2275 and 0.35. These are inputs, not measured motor outputs. No assumption about other controller paths.
