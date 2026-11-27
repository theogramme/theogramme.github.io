---
title: "Procedural Stylized Terrain"
date: 2026-11-27
draft: false
categories: []
banner: "/images/cf9ad7ae-909d-4bca-a17c-942da8b96fe1_rw_1200.gif"
---

I made a small procedural stylized terrain generator that uses geometric shapes with a point smoothing algorithm and mesh extrusion. It uses polyextrude by nicoversity. This was an experiment and my first try at procedural generation.

![](/images/e517ed58-18ef-4124-bf14-8a873d3e96ac_rw_1200.gif)

This function generates a set of Vector3 positions and returns them. These positions are then used to place the shapes.

![](/images/277ae83c-3d8a-4fb9-a61b-7784ead82ef4_rw_1200.jpg)

This function randomly chooses shapes from the list provided and returns them.

![](/images/ff8912f6-24e3-474b-ad60-775088f50cd2_rw_1200.jpg)

This function takes a list of positions and a prefab shapes to generate the stylized terrain. Each shape is instantiated in one of the Vector3 positions from the positions list and then extruded with the ShapeGenerator class. The length of the extrusion always takes into account the previous extrusion length to generate different height levels. Finally, the Palette Generator is used to colour the generated mesh's materials.

![](/images/112da95b-ed53-4cbf-8b60-fc7e0330700d_rw_1200.jpg)

The ObjectSpawner class spawns objects using random raycasting and also checks if any other object is close to the ray hit point to avoid object overlapping.

![](/images/cf9ad7ae-909d-4bca-a17c-942da8b96fe1_rw_1200.gif)

![](/images/2b8a9f8a-7194-4234-93e3-92c8539c650e_rw_1200.jpg)

The PaletteGenerator samples colours from a small 2x2 px image. This allowed me to use the Colorwheel app to get AI powered color replacement feeding it the 2x2 image.

![](/images/0fa27c1f-2de4-448f-9e09-70de552c3ecb_rw_1200.gif)

This function samples the colors and returns an array of them.

![](/images/79754969-9f2f-4234-8a19-0feac19c2c47_rw_600.jpg)
