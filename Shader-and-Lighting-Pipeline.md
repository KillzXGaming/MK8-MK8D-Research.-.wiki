
## Lighting System

The game uses diffuse environment maps which is created at runtime. These consists of multiple light sources like ambient, directional and hemisphere lighting.

![](https://i.imgur.com/vODcDkD.png)

The giant spherical light that is on top is the directional light. This light source is adjusted to produce the amount of light you see in a map. Night time maps will use lower values (0.5 - 1.1) and day time maps will use higher values (2.0+).

Hemisphere lighting is the base color under directional lighting. This one is usually the ground and sky color of the map you are doing.

The hemi lighting can also influence things like shadow color.

![](https://i.imgur.com/xoagJC6.png)

These maps are generated with aamp parameters found in .bgenv using the bagllmap and course_area.baglenv files.

### How they are assigned

The game will load common/genv/Turbo_cmn.bgenv aamp parameters by default if a track does not have them. 
Then it uses the bagllmap to load a list of light maps. Each light map has a light source which can be found in course_area.baglenv which gets assigned by name and type. 

MK8 divides these into 3 types. diffuse##, diffuse_course##, and diffuse_effect##. 

- diffuse_course used by the course model.
- diffuse_effect for particle effects.
- diffuse used for everything else. These are assigned through collect area checks.

The game uses the gsys_light_diffuse render info parameter to determine which one to assign to what material.
If the object moves around, it uses gsys_areaenv_lightmap  from [collect.genvres](https://github.com/KillzXGaming/MK8-MK8D-Research.-/wiki/Shader-and-Lighting-Pipeline#areas-for-moving-objects).


## Areas for moving objects

An object can move and change between areas easily so to assign what area a model is in, the game tracks which box the position of the model is in.

![](https://i.imgur.com/ac9UYka.png)

The mesh box's material setting determine what area settings to use.

- gsys_areaenv_lightmap (what light map to use in bagllmap)
- gsys_areaenv_envmap (what cubemap to use in baglcube)
- gsys_areaenv_bloom (what bloom setting to use in baglenv)
- gsys_areaenv_envobjset (what fog setting to use in baglenv)

## Areas for course model

Course models use the material to determine the area settings.

In render info:
- gsys_light_diffuse (determines the lightmap in bagllmap to use)

In material parameters:

- gsys_area_env_index_diffuse (determines what area index to use. used when shader option enable_area_env_direct == 1)
- gsys_area_env_data0 (additional env indices)

## Reflection Cubemaps

These are made at runtime when the game loads.

Models render into the cubemap based on the render info settings.

- gsys_cube_map (if set to 1 it displays in cubemap)
- gsys_cube_map_only(if set to 1 it does not appear in game and only in cubemap)



