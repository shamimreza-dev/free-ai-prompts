# Free AI Video Prompts for Kling, Veo, Hailuo and Others

20 prompts. Tips and background: [full guide on WebDiscover](https://www.webdiscover.org/ai/ai-video-prompts/)

## Text to video prompts

### Nature from the air

```text
8-second video, 16:9. A river winds through a misty green valley at sunrise. Slow drone flight forward, steady height. Realistic, soft golden light. Sound: water and birds. No people, no text.
```

### Street scene

```text
8-second video, 9:16. An old man repairs a bicycle in a narrow street after rain. Static shot at eye level, people walk by blurred in the background. Realistic documentary look, warm evening light. Sound: tools and quiet voices.
```

### Animal in slow motion

```text
5-second video, 16:9. A golden retriever shakes off water on a beach, slow motion, drops shine against the sun. Camera stays at the height of the dog. Realistic. Sound: waves.
```

### Cooking close-up

```text
6-second video, 9:16. Butter melts in a black pan, a hand adds chopped garlic, light smoke rises. Macro close-up from the side, very slow push in. Soft window light. Sound: sizzling. No text.
```

### Scene with spoken words

```text
8-second video, 16:9. A young woman in a blue coat stands at a train station and says in a calm voice: "[your sentence]". Medium shot, camera does not move. Realistic, soft morning light, quiet station sound. No subtitles.
```

## Image to video prompts

### Portrait comes alive

```text
The person blinks, turns the head slightly to the left and smiles. Hair moves a little in the wind. Camera does not move. Face, clothes and background stay the same.
```

### Old family photo

```text
Very small, natural movements: the people breathe, blink and smile gently. No one leaves the place. Camera does not move. Keep the faces exactly as in the photo and keep the old photo look.
```

### Landscape photo

```text
Clouds move slowly from left to right, water ripples, grass bends in light wind. Slow zoom in. Nothing new appears in the picture.
```

### Moving effect for a product photo

```text
The product turns slowly by 30 degrees on its stand. A soft light moves across the surface from left to right. Label and shape stay exactly the same. Plain background.
```

### Hug from an old photo

```text
The two people turn to each other and hug gently for three seconds, then look at the camera and smile. Camera does not move. Both faces stay exactly the same.
```

Use it only with pictures of people who agreed, or of your own late relatives.

## Dance and music prompts

### Simple dance

```text
8-second video, 9:16. An adult dancer in a yellow hoodie does a simple side step with arm waves in an empty studio with a wooden floor. Full body visible, static camera. Movement on the beat at 110 BPM. Feet stay on the floor, hands have five fingers.
```

### Cartoon baby dance

```text
6-second video, 9:16. A cartoon baby elephant in a small blue shirt claps and bounces to a happy drum beat in a colourful playroom. 3D animation style, static camera, soft light.
```

Use a cartoon figure and not a photo of a real child.

### Folk dance on stage

```text
8-second video, 16:9. A group of four dancers in red and white sarees turns slowly in a circle on a lit stage. Wide shot, slow push in. Sound: dhol and flute.
```

## Animation and cartoon prompts

### 3D cartoon character

```text
8-second video, 16:9. 3D animation. A small green robot with round eyes and one bent antenna waters a flower on a roof. The flower opens, the robot jumps with joy. Slow push in. Soft morning light. Sound: light wind, small robot beeps.
```

### Whiteboard explanation

```text
10-second video, 16:9. A hand draws a simple picture of [topic] with a black marker on a white board, line by line. Camera from above, does not move. No text except "[word]".
```

### Anime city

```text
6-second video, 16:9. Hand-drawn anime style. A girl with a red scarf looks out of a moving tram at evening, city lights pass by. Camera inside the tram, slight movement. Sound: rails and soft rain.
```

## Prompts for ads, channels and greetings

### Product advert

```text
8-second video, 9:16. [Product] stands on a wet black stone. Water drops fall in slow motion, light from behind. Slow circle of the camera by 45 degrees. Clean, modern, no hands, no text. The label stays sharp and unchanged.
```

### Intro for a YouTube channel

```text
5-second video, 16:9. Colourful ink spreads in clear water and forms an empty space in the middle. Black background, fast start, calm end. No text.
```

Add your channel name later in a video editor. It will be spelled correctly.

### Festival or birthday greeting

```text
8-second video, 9:16. A table with [lamps / cake / lanterns], warm light, small sparks in the air. Slow push in. At the end the lower half of the picture is empty for a text. Sound: soft bells. No text.
```

## JSON prompt template

### JSON video prompt

```text
{
  "duration_seconds": 8,
  "aspect_ratio": "16:9",
  "scene": "[place, time of day, weather]",
  "subject": "[who or what, with clothes and colours]",
  "action": "[one action from start to end]",
  "camera": "[static shot, slow push in, tracking shot, drone]",
  "style": "[realistic, 3D animation, 1970s film]",
  "lighting": "[soft morning light]",
  "audio": "[natural sound, one spoken sentence, or music]",
  "avoid": ["text on screen", "extra fingers", "sudden cuts"]
}
```

[Back to the list](../README.md)
