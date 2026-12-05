---
title: "Depth sorting in 2D"
date: 2026-02-22
draft: false
categories: []
banner: "/images/shdsheuy273jskd.png"
---

Rendering a depth map as part as your prerendered background allows you to simulate 3D depth sorting with 2D sprites. I had to create a custom "depth", which is not actual depth (camera to fragment distance) but the values along an axis. I then map the sprite Y position to the depth map range and it allows me to perform this neat effect.

<iframe src="https://www.linkedin.com/embed/feed/update/urn:li:ugcPost:7431374171559002112?compact=1" height="399" width="504" frameborder="0" allowfullscreen="" title="Embedded post"></iframe>