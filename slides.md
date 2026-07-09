---
# try also 'default' to start simple
# theme: eloc
title: 3D Rendering on Paper
# apply UnoCSS classes to the current slide
class: text-center
transition: none
# enable Comark Syntax: https://comark.dev/syntax/markdown
comark: true
# duration of the presentation
duration: 5min
fonts:
  sans: 'Hack Nerd Font Mono'
  serif: 'Hack Nerd Font Mono'
  mono: 'Hack Nerd Font Mono'
  local: 'Hack Nerd Font Mono'
  fallbacks: false
  provider: none
---

# 3D rendering on paper

---
layout: quote
---

<style>
img {
transform: scale(0.8);
margin-top: -80px;
}
</style>

![img](https://cdn.badcop.live/2026/07/09/40_25.png)

---

<style>
:has(> video) {
  text-align: center;
}
video {
  position: absolute;
  max-height: 150%;
  top: -15%;
  left: 25%;
}
</style>

<video src="https://cdn.badcop.live/2026/07/09/26_02.mp4" autoplay loop></video>

---
layout: quote
---

<style>
img {
justify-self: center;
}
</style>

# HP ColorPro 7440A
&nbsp;

![img](https://cdn.badcop.live/2026/07/09/31_56.png)

---
layout: quote
---

![img](https://cdn.badcop.live/2026/07/09/29_40.png)

---
layout: quote
---

![img](https://cdn.badcop.live/2026/07/09/24_38.jpg)

---

<style>
img {
width: 70%;
transform: scaleX(-1);
}
</style>

# ??????
&nbsp;

![img](https://cdn.badcop.live/2026/07/09/43_24.png)

---
layout: quote
---

<style>
h1 { text-align: center; }
</style>

# 3D rendering on paper

---
layout: quote
---

<style>
h1 { text-align: center; }
</style>

# ~~3D rendering on paper~~

---
layout: quote
---

<style>
h1 { text-align: center; }
</style>

# triangles.

---
layout: quote
---

![img](https://cdn.badcop.live/2026/07/09/56_09.png)

---
layout: quote
---

![img](https://cdn.badcop.live/2026/07/09/01_17.png)

---
layout: quote
---

![img](https://cdn.badcop.live/2026/07/09/04_00.png)

---
layout: quote
---

![img](https://cdn.badcop.live/2026/07/09/04_55.png)

---
layout: quote
---

## Triangle - Triangle = Vec&lt;Triangle&gt;
![img](https://cdn.badcop.live/2026/07/09/12_18.png)

---
layout: two-cols-header
---

# Glossary


::left::

<v-click>

- **Point**: 3 `F64`s

</v-click>

<v-click>

- **Line**: 2 points

</v-click>

<v-click>

- **Triangle**: 3 points

</v-click>


<v-click>

- **Face**: one triangle on a 3d model
  * comprised of 3 `FacePart`s
  * `eyes`
  * `noes`
  * `ears`

</v-click>

::right::

<v-click>

- **Hair**: screen-space projection of face

</v-click>
<v-click>

- **Haircut**: clipped triangles of `Hair`

</v-click>
<v-click>

- **F64**: f64, but capitalized
  - (also sortable)

</v-click>

<v-click>

- **Intersection**: where 2 lines meet
  - sometimes real
  - sometimes imaginary

</v-click>

---
layout: quote
---

<img src="./assets/cal.png" style="inset: 0; height: 100%; width: 100%; position: absolute; object-fit: contain">

---
layout: quote
---

<img src="./assets/cal2.png" style="inset: 0; height: 100%; width: 100%; position: absolute; object-fit: contain">

---
layout: quote
---

![img](./assets/god.png)

---
layout: quote
---

<img src="./assets/yolo.png" style="inset: 0; height: 100%; width: 100%; position: absolute; object-fit: contain">

---
layout: center
---

![img](./assets/process/image5.png)

---
layout: center
---

![img](./assets/process/image2.png)

---
layout: center
---

![img](./assets/process/image3.png)

---
layout: center
---

![img](./assets/process/image4.png)

---

a few backend rewrites

<v-click>

- Rust that generates JS to draw lines on an HTML canvas\
  with bash glue

</v-click>

<v-click>

- `cursed_subtract_debug()`

</v-click>

<v-click>

- Rust + Yew (aka React in Rust)\
  can't really recommend it

</v-click>

<v-click>

- interactive debugging! HTML buttons!

</v-click>

<v-click>

- Rust + Raylib\
  it's pretty good

</v-click>

<v-click>

- some click/drag-based debugging features

</v-click>

<v-click>

- but we don't really need that anymore, because

</v-click>

---
layout: quote
---

<img src="./assets/crate.png" style="inset: 0; height: 100%; width: 100%; position: absolute; object-fit: contain">

---
layout: quote
---

<img src="./assets/bicolor.png" style="inset: 0; height: 100%; width: 100%; position: absolute; object-fit: contain">
