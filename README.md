# Free HappyWan: Prompts, Video Examples & API Guide

Explore 10 HappyWan video examples across short stories, action, product ads, UGC, fashion, and comedy. Each case includes reference images, a supplied prompt, an embedded video, and its creator’s original post.

Use the examples to plan a scene, understand how references guide the result, and try your first API request through SeeGen AI.

Get 200 free credits by **[signing up for SeeGen AI](https://seegen.ai/)** and joining the official Discord. Follow the community’s instructions to claim them.

<img src="./assets/seegen-ai-homepage.jpg" width="750" alt="SeeGen AI">

## HappyWan at a glance

| Feature | Details |
| --- | --- |
| Output duration | 2–45 seconds for fixed-length generation |
| Output resolutions | 480p, 720p, 1080p |
| Workflows | Text to video, first frame, last frame, first and last frames, multi-reference, video extension, video editing |
| References | Up to 70 references advertised in the Playground; check the selected mode for media-specific limits |
| Output | MP4 with optional generated audio |

Video editing follows the uploaded source’s duration. Check the current model settings and limits in the official resources. 
- [HappyWan Playground](https://seegen.ai/api-playground/happy-wan)
- [API documentation](https://seegen.ai/api-docs#happywan)
- [HappyWan API Youtube Guide](https://youtu.be/h5RsFpzJMfw)

## Start with a free test

A short first test makes it easier to check your prompt and API setup.

| HappyWan test | Output rate | Generation cost |
| --- | --- | --- |
| 5 seconds at 480p | 14 credits/second | 70 credits |
| 7 seconds at 720p | 28 credits/second | 196 credits |

These examples use text or image input with no input video. Video references incur additional charges. Rates were checked on December 11, 2026. [Current pricing](https://seegen.ai/api-docs#happywan)

## Contents

- [How to read and reproduce the cases](#how-to-read-and-reproduce-the-cases)
- [Short Drama / Narrative](#short-drama--narrative) — Cases 1–2
- [Cinematic Action & Fantasy](#cinematic-action--fantasy) — Cases 3–4
- [Ads & Product](#ads--product) — Cases 5–6
- [UGC & AI Influencers](#ugc--ai-influencers) — Cases 7–8
- [Fashion Editorial](#fashion-editorial) — Case 9
- [Comedy Gag](#comedy-gag) — Case 10
- [How to Use the HappyWan API](#how-to-use-the-happywan-api)
- [Prompting tips](#prompting-tips)
- [Troubleshooting](#troubleshooting)
- [Sources and attribution](#sources-and-attribution)

## How to read and reproduce the cases

Each example places an expandable prompt, its reference images, and a video player side by side. Use the player controls to watch the result and expand “View Full Prompt” to read the text. An open/download link is provided below each table.

Case setup notes describe the supplied source material. File dimensions and durations are measured from the included videos. Original API parameters, seeds, and resolution settings are only known where explicitly supplied.

Choose the workflow according to the role of your image. First Frame to Video anchors the opening composition. Multi-Reference lets you supply images that guide characters, products, or environments. A character sheet requires a prompt explaining that its views describe one character.

The prompts retain the supplied reference notation, including `@image1`, `{image1}`, and plain-language image labels. Match their intended roles to the selected provider’s controls and API schema. Reference notation and workflow settings can differ between platforms.

---

## Short Drama / Narrative

### Case 1: Cloud Laundry Shop

| Prompt | Reference Image | Final Result |
| :--- | :--- | :--- |
| <details><summary>View Full Prompt</summary><br>1950s retro American shop interior, dark wooden counter, vintage wall lamps, old washing machine, warm yellow light, film grain, rich details.<br>0-2s: Medium shot. A man in a gray suit stands in front of the counter. A fist-sized dark gray cloud above his head keeps dripping water. Rain runs down his hair and suit shoulders. He holds a soaked, collapsed newspaper with both hands, frowning, looking down at the blurry text. @image1<br>2-4s: The clerk (young blonde, light blue short-sleeve uniform dress, red lips) steps out from behind the counter. She skillfully pushes a metal bucket to his feet with her foot so the water drops into it with a clear sound.<br>4-6s: The clerk puts on thick black rubber gloves and carefully lifts the dripping cloud from the man’s head.<br>6-8s: As the cloud is fully removed, a small blue-white spark flashes and hits a strand of the clerk’s blonde hair, making it stand up. She pauses, then puts the cloud into the washing machine.<br>8-10s: Close-up of the cloud tumbling inside the drum. She closes the door.<br>10-12s: She pours golden sunshine granules into the detergent drawer.<br>12-14s: She turns the knob. Cloud tumbles violently, lightning flashes, foam turns pale gold.<br>14-16s: Machine shakes hard. Bright lightning. Man hides behind a chair.<br>16-18s: Clerk picks up brass tweezers.<br>18-20s: She stops the machine and opens the door. Cloud is now white.<br>20-22s: She pulls out a small zigzag lightning bolt.<br>22-24s: She drops it into a glass jar.<br>24-26s: She brushes the white cloud until fluffy.<br>26-28s: She pats it. Cloud puffs up and floats back above the man’s head.<br>28-30s: No more rain. Warm sunlight. Man smiles.<br>30-32s: Doorbell rings. Little girl in yellow raincoat holds red leash. @image2<br>32-34s: Camera pulls back along the leash to a huge dark storm cloud filling the street.<br>34-35s: Clerk looks at tweezers, then at the giant cloud. Tweezers drop.<br>Overall style: 1950s-60s retro American shop, warm cinematic, whimsical surreal. Clerk stays calm and professional.</details> | <img src="./assets/case1-ref1.png" width="220" alt="Ref 1"><br><img src="./assets/case1-ref2.png" width="220" alt="Ref 2"> | <video src="https://github.com/user-attachments/assets/7eb17f85-a8c8-4e77-9853-74afa90afd5d" width="480" controls></video> |

[Open or download video](assets/case1-video.mp4)

**Provided file** — 35.04 seconds · 1280 × 720 · audio track included.

**A miniature story with a visual payoff** — Timed beats establish a problem, build the cloud-cleaning routine, and end with a larger problem at the door.

- **Author**: [@SeeGen_Official](https://x.com/SeeGen_Official/status/2130608025019044112)


### Case 2: Giant Worm Collapse

| Prompt | Reference Image | Final Result |
| :--- | :--- | :--- |
| <details><summary>View Full Prompt</summary><br>Use the sheet for the doubles and a video frame for the actor, pink worm and set. Create a 5-second vertical handheld AI clip.<br><br>0–1s: He steps onto the inflated worm.<br>1–2s: He raises his fist.<br>2–4s: The body folds and the circular mouth flattens.<br>4–5s: He sinks into a seated position. The doubles lean forward.<br><br>Keep his boots and the worm&#x27;s face in frame throughout the collapse. The hose stays visible.</details> | <img src="./assets/case2-ref.jpg" width="220" alt="Character Sheet"> | <video src="https://github.com/user-attachments/assets/1994e4a3-ecca-4e9a-bffa-c0ba8c27f51e" width="480" controls></video> |

[Open or download video](assets/case2-video.mp4)

**Provided file** — 5.04 seconds · 720 × 1280 · audio track included.

**A short physical-comedy sequence** — A simple setup, collapse, and reaction give this five-second prompt a clear progression.

- **Author**: [@0xZenad](https://x.com/0xZenad/status/2131294114972909888)
**Input note** — The supplied prompt mentions a video frame as well as a character sheet. This package contains one reference image. Confirm whether an additional source frame is needed when reproducing the case.


---

## Cinematic Action & Fantasy

### Case 3: Zombie City Escape (45 seconds)

| Prompt | Reference Image | Final Result |
| :--- | :--- | :--- |
| <details><summary>View Full Prompt</summary><br>Reference &amp; Style: Use the woman from the reference image as the lead character throughout, maintaining her weathered olive-drab tactical armor, dark mesh sleeves, shotgun shells on her belt, combat boots, and short brown bob hair. Photorealistic live-action action film, 16:9, 45 seconds total, gritty overcast daylight across a ruined, overgrown deserted city with crumbling concrete facades, rubble, abandoned cars, and aggressive zombies. Keep her face, armor, and gear consistent across every beat.<br><br>00:00–00:10 — Rooftop / Ruin Parkour &amp; Gunfire: Low-angle tracking shot sprinting alongside the character as she vaults over collapsed concrete barriers and leaps across a gap between ruined buildings while firing controlled bursts from her black assault rifle at pursuing zombies below. Sound: heavy boots on concrete, sharp rifle gunfire, shell casings clinking, distant groans, and wind through ruins.<br><br>00:10–00:21 — Street Drop &amp; Mid-Range Shooting: Dynamic whip-pan into a medium-wide push-in as she drops off a rubble pile into a debris-strewn street, slides behind a rusted wreck, and fires aimed shots at fast-approaching zombies lunging through smoke and dust. Sound: thud of landing, gritty slide on gravel, rapid gunfire, ricochets off metal, and snarling infected.<br><br>00:21–00:33 — Close-Quarters Knife &amp; Melee Takedown: Tighter handheld medium close-up as a zombie grabs her shoulder; she shoves it off with her armored forearm, draws her combat knife, ducks a wild swipe, and executes a fast, decisive close-quarters strike before spinning to cover her flank. Sound: heavy breathing, fabric and armor rustle, sharp blade slash, blunt impact, and guttural zombie rasps.<br><br>00:33–00:45 — Last Magazine &amp; Final Escape: Fast over-the-shoulder and wide crane-pullback as more zombies surge from an alley; she snaps her rifle up, fires a final burst that drops the lead threat, sprints through a narrow archway, and vaults over a low wall out of sight as dust settles. Sound: final rifle cracks, metallic click or bolt shift, footsteps echoing down empty streets, and fading ambient wind.</details> | <img src="./assets/case3-ref1.jpg" width="220" alt="Character sheet"> | <video src="https://github.com/user-attachments/assets/2bf50eb8-409d-4ea5-a142-7f7314e35205" width="480" controls></video> |

[Open or download video](assets/case3-video.mp4)

**Provided file** — 45.04 seconds · 1280 × 720 · audio track included.

**A longer action sequence** — The prompt repeats character details and pairs each action beat with concrete sound cues.

- **Author**: [@TheRogueA1](https://x.com/TheRogueA1/status/2130014399729475981)
- **Setup**: 1 reference image, reported as one 45-second generation with no editing, made on Topview.


### Case 4: Frost Warden vs the Glacier (8 shots)

| Prompt | Reference Image | Final Result |
| :--- | :--- | :--- |
| <details><summary>View Full Prompt</summary><br>Image 1 is the character sheet of the Frost Warden. Image 2 is the opening frame. Keep the knight&#x27;s face, short dark hair, armor, ash grey cape, white fur collar and longsword exactly as in Image 1 in every shot. He wears no helmet. Keep the setting, light and color of Image 2.<br><br>30-second cinematic sequence, 8 shots, photorealistic, natural muted color, subtle film grain. Use hard cuts only between shots, no morphing or dissolves. The action starts on the very first frame. Every shot has strong motion; nothing stays still. Screen direction stays the same in every shot: the glacier collapses from the far side toward the knight, and the wind keeps the same direction as in Image 2, streaming his cape to his left. The knight never looks at the camera.<br><br>Shot 1 [0-3s]: Matches Image 2. Low wide angle behind the knight. The colossal glacier wall is already collapsing toward him, house-sized ice blocks tumbling through the air, plumes of ice dust bursting outward. Fast push-in toward his back, heavy camera shake from the rumble.<br><br>Shot 2 [3-6s]: Extreme wide aerial shot from high above and to the side. The glacier collapses along the whole horizon like a falling mountain range, the knight a tiny dark figure alone on the frozen sea in its path. The camera drifts sideways fast through streaming snow.<br><br>Shot 3 [6-9s]: Ground-level close-up at the knight&#x27;s boots. A crack races across the sea ice straight at the camera and stops right at his boots. Behind him, a huge ice block slams into the ice and shards bounce past the lens.<br><br>Shot 4 [9-13s]: Handheld close-up of the knight&#x27;s side profile. Frost spreads across his beard and eyelashes, his breath steams in the wind, his eyes narrow on the glacier. He lifts the longsword he already holds in his right hand and grips it with both hands. Pale blue frost light runs up the blade.<br><br>Shot 5 [13-16s]: Medium side shot in slow motion. He drops to one knee and drives the sword point-down into the sea ice. On impact a ring of white frost bursts outward and kicks up a wall of snow around him.<br><br>Shot 6 [16-20s]: Fast FPV shot skimming just above the ice, racing forward along a glowing blue line of frost spreading from the sword toward the glacier, ice spray flying past the lens. As it reaches the glacier, the camera swoops up the face of the collapsing wall.<br><br>Shot 7 [20-25s]: High reverse angle from the top of the falling glacier looking down. Branching white frost veins climb the ice and the entire collapsing glacier freezes mid-fall, giant blocks locked in the air, mist still swirling around them. The kneeling knight is a tiny figure far below. The camera slowly orbits.<br><br>Shot 8 [25-30s]: Wide low angle from behind and to the side of the knight. He rises and stands tall. The frozen glacier cracks from top to bottom and shatters into millions of glittering ice shards raining down in slow motion, cold sunlight bursting through and refracting into sparkles. His cape blows, shards drift around him, and the camera slowly pulls back while the shards keep falling.<br><br>Sound: sound effects only. Deep rumbling roar of collapsing ice, sharp cracking, howling wind, the metallic ring of the blade, steaming breath. Just before the sword hits the ice the sound drops to only wind for a beat, then a heavy impact and a ringing frost burst. A rising crackle as the glacier freezes, and a massive crystalline shatter at the end. No dialogue. No background music. No humming, no choir, no musical tones.</details> | <img src="./assets/case4-ref1.jpg" width="220" alt="Image 1: character sheet"><br><img src="./assets/case4-ref2.jpg" width="220" alt="Image 2: opening frame"> | <video src="https://github.com/user-attachments/assets/088c97f3-582d-4bcc-b6e1-7ff99d80367a" width="480" controls></video> |

[Open or download video](assets/case4-video.mp4)

**Provided file** — 30.04 seconds · 1280 × 720 · audio track included.

**A character reference paired with an opening composition** — The prompt assigns a different purpose to each image, then defines eight shots and a sound progression.

- **Author**: [@blackbear_room](https://x.com/blackbear_room/status/2130164336702439745)
- **Setup**: Image 1 = character sheet, Image 2 = opening frame. 30s, 16:9, 8 shots in one generation.


---

## Ads & Product

### Case 5: NOCTYRA Perfume Reel Ad

| Prompt | Reference Image | Final Result |
| :--- | :--- | :--- |
| <details><summary>View Full Prompt</summary><br>Vertical social media ad (like an Instagram Reel). The woman from reference image 1 (character sheet: use it ONLY to keep her face, hair, skin tone and outfit identical; never show the sheet or a grid in the video) is the influencer. She stands in a bright, modern minimalist room with soft natural window light, holding the perfume bottle from reference image 2 (brand NOCTYRA, keep the bottle, gold cap and label exactly as in the reference) in her hand at chest height. Smartphone-style handheld framing, medium shot, slight push-in. She looks into the camera, smiles and says in neutral Spanish: &quot;Descubre Noctyra: un aroma suave, elegante y que dura todo el día.&quot; Then she lifts the bottle next to her face, gives one gentle spritz in the air, and smiles. Natural lip-synced speech, soft ambient room tone, light upbeat background music. Realistic, polished commercial look, consistent face and bottle throughout.</details> | <img src="./assets/case5-ref1.jpg" width="220" alt="Reference 1: character sheet"><br><img src="./assets/case5-ref2.jpg" width="220" alt="Reference 2: product shot"> | <video src="https://github.com/user-attachments/assets/4b07d8b2-867f-474f-9155-16054b2310ee" width="480" controls></video> |

[Open or download video](assets/case5-video.mp4)

**Provided file** — 10.04 seconds · 480 × 854 · audio track included.

**A product and spokesperson in one scene** — Separate references describe the person and bottle. The prompt specifies the spoken Spanish line and product handling.

- **Author**: [@dantedelao89](https://x.com/dantedelao89/status/2130719863500927411)
- **Setup**: Reference image 1 = influencer character sheet (face/outfit only), reference image 2 = perfume bottle. 480p, 9:16, 10s, with audio. The spoken line is in Spanish.


### Case 6: Gym Beaver Mascot Ad

| Prompt | Reference Image | Final Result |
| :--- | :--- | :--- |
| <details><summary>View Full Prompt</summary><br>Create a hyper-realistic 10-second vertical 9:16 fitness video featuring the anthropomorphic beaver mascot from {image1}.<br><br>Use {image1} as the exclusive reference for his identity, facial features, body proportions, fur color, fur texture, clothing, and overall character design.<br><br>The character is a slightly chubby anthropomorphic brown beaver with realistic whiskers, expressive dark eyes, two prominent front teeth, and a large, flat, textured beaver tail. He wears his original bright magenta baseball cap with the white lowercase &quot;picsart&quot; logo, a beige short-sleeved button-up shirt, and loose charcoal-gray trousers.<br><br>Setting: a real commercial gym with dark walls, black rubber flooring, silver exercise machines, dumbbell racks, large mirrors, and slightly harsh overhead fluorescent lighting.<br><br>0:00–0:03.7: Medium shot. The beaver stands sideways in front of a gym mirror, gradually rotates his torso toward the camera, slightly lifts his beige shirt, revealing his round, furry belly, and proudly points toward his obliques as if demonstrating perfectly sculpted abs. His expression stays completely serious and confident, like a professional fitness influencer.<br><br>0:03.7–0:08.2: Hard cut. The beaver holds a heavy black dumbbell in one paw, raises his opposite arm above his head, and performs controlled lateral bends. His belly moves naturally with each rep, his fur reacts realistically to movement, and his tail subtly adjusts to keep balance. Realistic weight distribution, physical resistance, natural breathing, slight signs of effort.<br><br>0:08.2–0:10: Hard cut to a wider full-body shot. He places his free paw behind his head and performs another lateral bend. He briefly looks straight at the camera with an overly confident expression while continuing the exercise. End naturally mid-movement.<br><br>Visuals: authentic handheld iPhone footage, realistic individual fur strands, natural whisker movement, subtle body fat movement, physically accurate clothing deformation, realistic contact shadows, imperfect smartphone framing, slight camera shake, natural autofocus adjustments, authentic gym lighting.<br><br>Character consistency: keep the exact same beaver identity, facial structure, body proportions, fur texture, clothing, cap color, and original logo in every shot. Preserve his slightly chubby physique. Do not turn him into a muscular bodybuilder. Movements must feel physically believable: realistic anatomy, gravity, momentum, balance.<br><br>Audio: realistic gym ambience, distant machines, metallic dumbbell clinking, ventilation noise, clothing rustling, subtle paw movements, natural heavy breathing during exercise.<br><br>Tone: completely serious fitness influencer behavior in an inherently funny situation. The humor comes only from a realistic beaver acting like a professional gym influencer. No exaggerated cartoon comedy.<br><br>No dialogue, music, captions, subtitles, voiceover, beauty filters, cinematic effects, slow motion, artificial fur smoothing, exaggerated facial expressions, character morphing, extra limbs, or distorted anatomy.<br><br>Must look like genuine, unedited smartphone footage of a real anthropomorphic beaver filming fitness content for Reels or TikTok in an actual commercial gym.<br><br>Duration: exactly 10 seconds. Aspect ratio: 9:16. Frame rate: 30 FPS.<br>Style: hyper-realistic, raw smartphone footage, authentic viral social media content.</details> | <img src="./assets/case6-ref1.jpg" width="220" alt="Mascot character sheet"> | <video src="https://github.com/user-attachments/assets/91e10935-1cef-46e1-9877-749cd8587c37" width="480" controls></video> |

[Open or download video](assets/case6-video.mp4)

**Provided file** — 15.07 seconds · 1080 × 1920 · audio track included.

**A mascot performing familiar human actions** — Identity details, gym materials, and everyday exercise movements establish the intended contrast.

- **Author**: [@hammertime_one](https://x.com/hammertime_one/status/2130690502819275061)
- **Setup**: `{image1}` = mascot character sheet. Vertical 9:16 fitness-influencer style (made on Picsart).
**Duration note** — The supplied prompt requests 10 seconds, while the provided video runs approximately 15 seconds. The original submitted duration parameter has not been confirmed.


---

## UGC & AI Influencers

### Case 7: Selfie UGC Hook (5s)

| Prompt | Reference Image | Final Result |
| :--- | :--- | :--- |
| <details><summary>View Full Prompt</summary><br>Create a raw 5-second vertical 9:16 iPhone front-camera video of the young woman from {image1}.<br><br>Use {image1} as the sole reference for her face, skin pores, hair, necklace, nose stud, and pink lace tank top.<br><br>Setting: casual bedroom with warm off-white walls, dark curtains, and soft ambient indoor lighting. Slight handheld camera tilt.<br><br>0:00-0:01.8: Close-up selfie angle. She looks casually into the lens, tilts her head slightly, and rests her cheek on her hand with a relaxed expression.<br><br>0:01.8-0:03.5: She drops her hand, cracks a subtle knowing smile, and tucks a strand of hair behind her ear while glancing down and back up.<br><br>0:03.5-0:05.0: Slight natural phone wobble as she shifts posture, parts her lips softly, and holds eye contact with a faint smirk.<br><br>Visuals: authentic iPhone front-camera grain, natural bedroom shadows, slight low-light softness, realistic hair physics. No studio lighting, no beauty filter, no plastic skin, no captions or text.<br><br>Audio: subtle room tone and light clothing movement.</details> | <img src="./assets/case7-ref1.jpg" width="220" alt="Character reference"> | <video src="https://github.com/user-attachments/assets/510a6b83-73c5-4e9b-b50b-376445131900" width="480" controls></video> |

[Open or download video](assets/case7-video.mp4)

**Provided file** — 5.04 seconds · 1080 × 1918 · audio track included.

**Small movements for a short UGC clip** — Eye contact, a hand gesture, and phone movement provide enough action for a five-second clip.

- **Author**: [@akxstcyy](https://x.com/akxstcyy/status/2130007220029198754)
- **Setup**: `{image1}` = the woman (face, skin, hair, jewelry, outfit). Raw iPhone front-camera look.


### Case 8: Gym Influencer from One Photo

| Prompt | Reference Image | Final Result |
| :--- | :--- | :--- |
| <details><summary>View Full Prompt</summary><br>1) Character sheet (made from one photo):<br>Character sheet of the woman in the reference photo on a plain light grey background, even soft light. Six views in two rows. Top row, full body: front, left side, back. Bottom row, head and shoulders close up: front, left side, back. Same face, hair, body, outfit and jewelry in every view. Neutral expression, arms relaxed. No text, no labels.<br><br>2) Video prompt (sheet as image 1):<br>A realistic 10 second vertical phone video of the woman from image 1 working out. Take her face, hair, body, skin and outfit only from image 1.<br><br>Place: a real commercial gym. Dark walls, black rubber floor, silver machines, mirrors, hard overhead lights.<br><br>0:00 to 0:03.5, medium shot. She stands side on, turns her upper body to the camera, lifts the hem of her top a little and taps her obliques while she tightens her abs. She looks into the lens once.<br><br>0:03.5 to 0:08, hard cut. One black dumbbell in her right hand, left hand behind her head. Slow side bends. The weight pulls her shoulder down and her core works to bring her back up.<br><br>0:08 to 0:10, hard cut to a wider shot. She sets the dumbbell on the rack, breathes out and smiles at the camera. The clip ends while she is still moving.<br><br>Look: handheld iPhone footage shot by a friend. Skin pores, a little sweat, real muscle movement, fabric that stretches and folds, slightly off framing, natural shadows. She is the same person in all three shots.<br><br>Sound: gym room tone, machines far off, plates clinking, air vents, her breathing. No speech, no music.<br><br>No captions, no text, no filters, no smoothing, no cinematic grading.</details> | <img src="./assets/case8-ref1.jpg" width="220" alt="Six-view character sheet"> | <video src="https://github.com/user-attachments/assets/342564de-0f36-47e5-b804-6b2925a1b844" width="480" controls></video> |

[Open or download video](assets/case8-video.mp4)

**Provided file** — 10.04 seconds · 480 × 854 · audio track included.

**A two-stage character workflow** — First create the six-view character sheet, then use it to guide the workout video.

- **Author**: [@michaelaubry](https://x.com/michaelaubry/status/2130177189186506957)
- **Setup**: One photo turned into a six-view character sheet, then used as image 1 for the video. The author shared both prompts.
**Workflow note** — Generate the character sheet with an image model first. Submit only the second prompt to the video model, with the sheet as its reference.


---

## Fashion Editorial

### Case 9: Cinematic Editorial from a Midjourney Still

| Prompt | Reference Image | Final Result |
| :--- | :--- | :--- |
| <details><summary>View Full Prompt</summary><br>create an editorial of this ref image @  use the exact cinematic color grade and style from @ be super clean and proffessional , very elegnat indie music ..cinematic clips and camera shots..no slop..max shot length 5 sec... and variables allowed... use the exact given refrence image @</details> | <img src="./assets/case9-ref1.jpg" width="220" alt="Reference image (Midjourney V8)"> | <video src="https://github.com/user-attachments/assets/1be924e8-a46a-4efe-833b-ed8ee289ac3e" width="480" controls></video> |

[Open or download video](assets/case9-video.mp4)

**Provided file** — 30.04 seconds · 1280 × 720 · audio track included.

**An open-ended editorial prompt** — A short prompt delegates shot selection while emphasizing the source image’s colour and style.

- **Author**: [@RareParkStudios](https://x.com/RareParkStudios/status/2130273634510164391)
- **Setup**: A single Midjourney V8 image as the reference (made on Pollo AI). This prompt is short and loose. It shows how much HappyWan fills in from one reference.


---

## Comedy Gag

### Case 10: Sandpit Stunt Gag

| Prompt | Reference Image | Final Result |
| :--- | :--- | :--- |
| <details><summary>View Full Prompt</summary><br>Use the sheet as the character reference. Create a 5-second vertical phone video in a stunt warehouse with a platform, trainer and sandpit. Keep his face and costume consistent.<br><br>0–1s: He grins and jumps into the sand.<br>1–3s: He disappears, leaving one glove visible.<br>3–5s: The trainer pulls him up. Sand spills from his mouth and he laughs.<br><br>Tilt down with the jump, then hold for the reaction.</details> | <img src="./assets/case10-ref1.jpg" width="220" alt="Character sheet"> | <video src="https://github.com/user-attachments/assets/8c04af91-bcb8-47a8-b3a2-06eeacc2f74d" width="480" controls></video> |

[Open or download video](assets/case10-video.mp4)

**Provided file** — 5.04 seconds · 720 × 1280 · audio track included.

**A three-beat comedy gag** — The prompt divides five seconds into a jump, disappearance, and reaction.

- **Author**: [@babaieamamayi](https://x.com/babaieamamayi/status/2131298511668814191)
- **Setup**: Character sheet as the only reference. Vertical phone-video style (made on Picsart).


---

## How to Use the HappyWan API

This example generates a seven-second video at 720p from one opening image. Use a composition suitable for the first frame. The local filename below is a placeholder for your own image.

### 1. Create an account and API key

Sign up for SeeGen AI, join the official Discord, and follow the instructions to claim 200 credits. In Account Settings, create an API key. Store it locally and keep it out of Git commits and screen recordings. [SeeGen AI](https://seegen.ai/) · [Discord](https://discord.gg/ew7E5xqsre)

The following commands use a macOS or Linux terminal with Bash or Zsh and cURL. This entry method keeps the key out of shell history.

```bash
printf 'Paste your SeeGen API key, then press Enter: '
read -r -s SEEGEN_API_KEY
export SEEGEN_API_KEY
printf '\n'
```

### 2. Upload your first frame

Replace the image path below with a local file.

```bash
curl --fail-with-body --silent --show-error \
  -X POST 'https://seegen.ai/api/v1/assets/upload' \
  -H "Authorization: Bearer $SEEGEN_API_KEY" \
  -F 'file=@/absolute/path/to/first-frame.png'
```

Save the returned `assetId` and HTTPS `url`. If processing is pending, query the numeric asset ID until the asset is ready.

```bash
ASSET_ID='REPLACE_WITH_ASSET_ID'

curl --fail-with-body --silent --show-error \
  -H "Authorization: Bearer $SEEGEN_API_KEY" \
  "https://seegen.ai/api/v1/assets/status?assetId=$ASSET_ID"
```

Use the image when its status is `ACTIVE`. If a `contentReview` object is present, its status must also be `ALLOW` or `DISABLED`. If review is `PROCESSING`, wait and query again. A `PENDING` platform review can be requested with its numeric asset ID.

```bash
curl --fail-with-body --silent --show-error \
  -X POST 'https://seegen.ai/api/v1/assets/review' \
  -H "Authorization: Bearer $SEEGEN_API_KEY" \
  -H 'Content-Type: application/json' \
  -d "{\"assetId\": $ASSET_ID}"
```

After requesting review, query the asset again. A blocked or failed asset needs attention before generation. The API documentation explains the status values. [Asset upload and review](https://seegen.ai/api-docs)

### 3. Create the video task

Create a file named `request.json`. Replace the image URL and prompt with your own. The prompt below suits a calm outdoor opening image.

```json
{
  "model": "happywan",
  "inputs": {
    "videoWorkflowTab": "image-to-video",
    "urls": ["https://REPLACE_WITH_YOUR_UPLOADED_IMAGE_URL"],
    "prompt": "Use the uploaded image as the exact opening frame. A gentle breeze moves the grass and loose fabric. The camera slowly pushes forward in one continuous shot. Preserve the scene and natural daylight. Quiet outdoor ambience.",
    "duration": "7s",
    "outputResolution": "720p",
    "generateAudio": true,
    "outputFormat": "mp4"
  }
}
```

First-frame generation follows the source image’s aspect ratio. For a landscape result, prepare a landscape image.

Run this command from the folder containing `request.json`.

```bash
curl --fail-with-body --silent --show-error \
  -X POST 'https://seegen.ai/api/v1/jobs/createTask' \
  -H "Authorization: Bearer $SEEGEN_API_KEY" \
  -H 'Content-Type: application/json' \
  --data-binary @request.json
```

Save the returned `taskId`. This example costs 196 credits at the listed rate. For a longer case, set the duration in the request to match your intended output and check the balance first. Time ranges inside the prompt guide the action; the request’s duration determines the requested clip length.

### 4. Check the task

```bash
TASK_ID='REPLACE_WITH_TASK_ID'

curl --fail-with-body --silent --show-error \
  -H "Authorization: Bearer $SEEGEN_API_KEY" \
  "https://seegen.ai/api/v1/jobs/queryTask?taskId=$TASK_ID"
```

Repeat the query every few seconds while the task is processing. On `COMPLETED`, copy the video URL from `output[0].url`. On `FAILED`, read the returned error. If a request loses its connection, check the saved task ID or account history before creating another generation.

### 5. Download the result

Replace the placeholder with the result URL.

```bash
VIDEO_URL='https://REPLACE_WITH_OUTPUT_VIDEO_URL'

curl --fail --location "$VIDEO_URL" --output happywan-result.mp4
```

Continue with the official Playground for other reference modes, extension, and editing. [HappyWan Playground](https://seegen.ai/api-playground/happy-wan) · [HappyWan API documentation](https://seegen.ai/api-docs#happywan)

## Prompting tips

- Give each reference a clear job. Describe which image defines the character, product, opening composition, or visual style.
- Choose a manageable sequence of actions. A short clip needs time for an action and its reaction.
- For longer clips, use timed beats or numbered shots. Treat their timing as creative guidance.
- Name the camera movement and whether the sequence uses cuts or a continuous shot.
- Describe the desired audio, including dialogue language, ambience, sound effects, and music.
- Review your output against the prompt. Change the part that missed its target before adding more detail everywhere.
- For character sheets, ask the model to use the depicted identity and outfit while placing the character in the intended scene.

## Troubleshooting

| What you see | What to check |
| --- | --- |
| The character sheet appears as the opening frame | Check whether you selected First Frame to Video when you intended a character reference workflow. |
| A reference is ignored or confused with another | Confirm image order, reference roles, workflow, and the submitted image URLs. |
| The clip is too short for the requested events | Check the request duration and simplify the sequence, leaving room for reactions. |
| Credits are insufficient | Check output duration and resolution, plus any input-video charges. |
| An uploaded image is pending | Query its asset status and platform review status before submitting. |
| A task takes longer than expected | Keep querying the existing task ID. |
| An example differs from the shared result | Original parameters may be undisclosed, and generations can vary. Compare one change at a time. |

## Sources and attribution

This collection includes a SeeGen example and community examples credited alongside each case. Some setup notes identify the original generation platform. Each creator’s post is linked for context.

Prompt text is preserved from the supplied collection, including its spelling and reference markers. Original-post wording and unreported generation settings have not been independently confirmed for every example. The duration mismatch in Case 6 and input ambiguity in Case 2 are noted alongside those cases.

Videos, images, and creator-written prompts remain attributable to their respective creators. Attribution does not grant a separate licence to reuse their work. Consult the original creator for reuse terms.

Pricing and API details were checked on December 11, 2026. Use the current documentation when running a request. [SeeGen AI API documentation](https://seegen.ai/api-docs#happywan)
