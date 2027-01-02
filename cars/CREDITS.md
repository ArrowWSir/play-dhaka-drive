# Car models

## Bijoy GT (`bijoy.glb`)

Body based on **"Fictional supercar - V12 Goblin"** by **ollitei** (Olli Teittinen).

- Source: https://sketchfab.com/3d-models/fictional-supercar-v12-goblin-0a20e49ad5774d778567cb5c3f345786
- Licence: Creative Commons Attribution 4.0 International, https://creativecommons.org/licenses/by/4.0/
- Obtained from the Objaverse copy of the Sketchfab file:
  https://huggingface.co/datasets/allenai/objaverse/resolve/main/glbs/000-112/0a20e49ad5774d778567cb5c3f345786.glb

Changes made for Dhaka Drive: scaled to the game's axles and widened at the front arches; the emblems, engine badge and
number plate removed; wheels, brakes, door mirrors and cabin replaced; rear wing, exhaust pipes, lamp insides and steering wheel added;
the textures replaced by per-vertex materials and baked occlusion. The author does not endorse this game.

The untouched source file is `tools/blender/car_bijoy_source.glb`; `car_bijoy_atlas.npy` is one of its textures as raw pixels.

## All other cars (Rajpath 95, Padma 4x4, Shalik, Boishakhi, Nawab, Mohish, Shapla, Doel and Jamuna) and the motorbike Finge

Own work for Dhaka Drive, no third-party models or textures.

## Cabin materials (`trim.webp`)

Leather, walnut, suede and forged carbon: pictures generated with Higgsfield for Dhaka Drive, made seamless by
`tools/build-trim.py` from the files in `tools/trim`.

The cars are fictional. They show no real makes, badges or logos.
