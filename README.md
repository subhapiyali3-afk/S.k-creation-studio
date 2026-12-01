# S.K Creation Studio 0.6.2 — Articulated Cardboard Animation Fix

Android app for turning a supplied story and its original narration into a vertical 9:16 layered-paper 2D story video. This update focuses on the issue where characters shared nearly identical bodies and only their colours/clothes changed.

## What changed in 0.6.2

- Replaced the single generic character body with separate role silhouettes and cutout layers for Markandeya, Shiva, Yamraj, Hanuman, Ganesha, multi-armed goddesses and other roles.
- Added jointed upper/lower arms and legs, visible elbow/knee pivots, walking/running cycles, and action-specific hand targets.
- Added distinct costume/body shapes and signature identity features (for example Shiva's jata/trident, Yamraj's armour/staff, Hanuman's muzzle/tail/gada, Ganesha's elephant head/trunk, and Markandeya's child-sage silhouette).
- Added action expressions and poses for fear, prayer, embrace, noose, emergence, protection, blessing, bowing, walking, running, fighting, talking, eating and sleep.
- Fixed the Markandeya sequence so Yamraj's arrival reads as a threatening entrance, Markandeya reacts with fear, the embrace reaches toward the Shivling, and the noose is visibly cast from Yamraj toward the devotee.
- Updated the internal HTML renderer and native MP4 exporter to use the revised character rig. The app no longer shows a still-image preview during analysis or rendering; it reveals the completed MP4 in an in-app player only after the file is saved.
- Version incremented to 0.6.2 (versionCode 8).

## Workflow

1. Paste the complete story and select the original narration audio. No photo upload is required.
2. Run full story analysis and review/edit the scene cards.
3. Prepare the scene directions; no still-image or timeline preview is shown in the interface.
4. Export a 720x1280, 24-fps H.264 MP4 with the supplied narration track. The final video player appears only after encoding and saving complete.

## Audio and timing limitations

The supplied narration remains the master narration and is transcoded to an AAC track for MP4 muxing (the encoded bytes are therefore not bit-identical to the uploaded file). Scene durations are estimated from the text length against total audio duration. This offline version does not include speech recognition with word-level timestamps or phoneme-based lip-sync, so it cannot guarantee exact mouth/gesture alignment to every spoken word or pause. No separate background-music or sound-effects track is added in 0.6.2. The app does not rewrite the narration and does not require paid AI credits.

## Rendering limitations

The app renders illustrated, articulated 2D vector/cardboard cutout animation using deterministic scene rules. It is not a neural video-generation model or a hand-animated film studio. The updated puppet rig gives different body silhouettes and more meaningful motion, but unusual or ambiguous story lines may still need scene-card editing. The completed MP4 is shown in the app only after rendering and saving finish; review that final video before publishing.

## Build requirements

- Java 17
- Android SDK 35 / Build Tools 35.0.0
- Android Gradle Plugin 8.7.3
- Kotlin 2.0.21
- Gradle 8.9

The included GitHub Actions workflow first syntax-checks the preview JavaScript and tests role/action rendering plus Markandeya scene mapping, then compiles the debug APK and uploads it as an artifact. The source bundle itself is not a compiled APK. A successful local renderer check is not a substitute for a successful Android CI build and device-install test.


## Additional 0.6.2 scene QA fixes

- Added a distinct `markandeya_parents` scene for the narration beat about the parents' grief. It stages the child sage, father-sage and mother separately in a home environment instead of reusing the temple prayer shot.
- The Markandeya noose beat now animates the rope from Yamraj's raised hand toward the devotee and closes a visible loop over the beat, rather than showing a static rope oval detached from the actor.
- Yamraj's arrival now has a leg gait, not just a horizontal slide. Fear, sadness, embrace, protection and blessing have separate torso/head/arm movement targets.
- Matched these additions in both the HTML preview renderer and Kotlin MP4 renderer, including a temple interior and home environment in the native export path.
- Extended renderer verification to cover the additional role/action matrix, parent reaction and noose-scene wiring.

### What was actually verified here

- JavaScript parser and renderer test script passes in Node.
- 340 role/action draw calls (17 character roles × 20 actions) pass through the renderer test harness, plus mounted-rider pose checks.
- Markandeya scene classifier tests cover arrival, noose, embrace, emergence, protection, blessing and family grief.
- Source ZIP integrity is checked after packaging.

### Not verified here

- Android APK compilation and on-device playback are not run in this environment. GitHub Actions still needs to build the APK; a successful source test is not an APK/device test.
- This is a procedural illustrated 2D cutout rig, not AI-generated frame-by-frame animation. Narration timing is still estimated from text length, not speech-to-text word timestamps.


## 0.6.2 scene and output-flow corrections

- Added a dedicated Markandeya temple-entry shot with an approach/walking action; it no longer falls back to a generic explanation pose.
- The parents' grief beat now uses separate sage-father and sari/veil mother silhouettes, plus the child Markandeya.
- Yamraj's arrival is staged riding the buffalo, with the buffalo and rider entering together from the right and the legs/arms animated.
- Added the buffalo to the noose beat so the visual continuity carries across Yama's arrival and threat.
- Removed the visible canvas/still preview and preview-play controls from the interface. The completed MP4 player stays hidden until the native renderer has finished encoding and saving the file, then it is revealed and playback is attempted automatically.
- Fixed the Android Gradle Kotlin DSL `defaultConfig` syntax and incremented versionCode to 8 / versionName to 0.6.2.

### Verification

- Node renderer test covers 17 character roles x 20 actions, the Markandeya story mapping, distinct mother scene, temple-entry shot, and final-only video reveal.
- JavaScript syntax and renderer behavior were checked in this workspace. Android SDK/device playback has not been run here; the included GitHub workflow compiles the APK after upload.


## Additional 0.6.2 mounted-character and motion checks

- Yamraj now stays aligned to the moving buffalo during the arrival shot instead of sliding separately from the mount.
- Added a seated/straddling leg rig for the mounted Yamraj pose; he remains mounted while casting the noose.
- Buffalo movement now shows four alternating leg motions and a moving tail in both renderers.
- The grieving father sage has a distinct older face/beard treatment, separate from young Markandeya; the mother remains a separate sari/veil character.
- Fixed the native approach-walk translation so it has a single, deterministic action branch.

QA note: source-level renderer checks exercise these character/action branches. The environment still cannot run a full Android SDK build or a device playback test.
