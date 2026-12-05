# MiniRT

A not so minimal raytracer.

Part of 42's C/C++ Common core, MiniRT has you explore the joys of rendering 3D scenes, from scratch of course, with opening a window, printing a pixel and listening for input events as our only external tools. Our version of MiniRT goes the extra mile to implement many features that were never asked in 42's Subject, because this project is a lot of fun.

The subject asks for the program to open a window that renders a raytraced scene defined from a `.rt` config file. It should be able to display spheres, planes and cylinders for shapes. The bonus part asks for specular lights, textures and cones.

This MiniRT includes all of the bonuses from the subject, but also adds the following :
- Real time camera movement.
- Real time Scene edition and exports.
- Triangles to import 3D models.
- Bump/Normal map perturbation for Planet textures
- Reflections

Although allowed by the subject for bonuses, we did not use more external tools. We wanted to keep the project's simple nature. Therefore, no multithreading was used for renders.

# Render examples

<p align="center">
  <img width="36.5%" alt="earth" src="https://github.com/user-attachments/assets/004d9254-cb8e-48a2-be78-9f04b1b45f92" />
  <img width="62.3%" alt="europe" src="https://github.com/user-attachments/assets/46039d21-a515-4737-b72c-4b495d56a054" />
  <br>
  <img width="57.8%" alt="pc" src="https://github.com/user-attachments/assets/8c5ce61a-c6da-440c-9e6c-02af9adae4f1" />
  <img width="41%" alt="teto" src="https://github.com/user-attachments/assets/2f373336-9eca-475e-9b52-f5d8ba16e441" />
</p>

# Installation

*for Debian based distros*
MiniLibX (MLX) require the following dependencies:
```
sudo apt-get update && sudo apt-get install xorg libxext-dev zlib1g-dev libbsd-dev
```

Clone and build the project
```
git clone https://github.com/stellaaash/miniRT
cd miniRT
make
```

Finally, to load a map
```
./miniRT maps/subject4.rt
```
