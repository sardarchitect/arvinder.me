---
title: "A Brief History of 3D Reconstruction"
date: 2026-09-05
draft: false
---
## What is 3D Reconstruction
Digitizing reality.
Real-world -> digital-world

## Sensing
Active sensing: Active/live sensing for example autonomous vehicles, XBox Sensor, laser line scanner (direct scanning)
Passive sensing: Static data for example images, shape from shading, point clouds (indirect scanning using context, perspective, light, etc.).

## History
- Perspective: during the rennaissance
- Stereoscopy: Sir Charles Wheatstone. 1830s device to make it seem 3D.
- Metrophotography: Aime Laussedat. 1860s. Use photos to build maps of 3D space.
- Photogrammetry: Albrecht Meydenbauer. 1860s. Using multiple camera positions to triangualte points and understand the 3D geometry.
- Aerial Photography: Map making during world war 1 (1920s). Cameras mounted to aircraft. Using pegions to take photos.
- Stereoplotters: 1930s. Using 2 photos to triangulate a point and understanding topography based on matching points.
- Analytical Plotters: 1960s. Using computers to calculate the 3D map paired photographs. 
- Bundle Adjustment: DC Brown, 1960s. Using known points, compensating for lens distortion, triangualte points to understand topography. 
- Early Computer Vision: Larry Roberts. 1960s. Teaching computers how to see objects in an image. Edge detection, etc.
- David Marr. 1970s. Segmenting and decomposing an image to its different layers and inferring geometry based on that. 
- Stereo Vision: Marr and Poggio. 1970s. Programming a computer using optimization to understand depth. 

## Algorithmic Workflows
- Modern stereo vision: 2 images to create 3D/semi-3D maps, normal maps, depth perception.
- Feature detection/description: Automate matching points of interest in multiple images, audit them by predicting valid camera transformations, and automating matching vs old ways of manually metrophotograpmatry.
- Structure from motion: Start from 2 images but start to add multiple other images to reconstuct much larger spatial data. Use techniques like bundle adjustment to reduce drag and build up 3D models. Incremental building of models.
- Global Structure from Motion: Take all images from input at once, and minimize all constraints at once vs incrementally. Incremental is more accurate. 
- After solving camera angles, do a per pixel depth esimation to add color and more detail in the point cloud data.
- Building Rome in a Day, 2009. Using open source image data to reconstruct ancient Roman ruins using a supercomputer.

## ML-based Workflows
- Monocular depth estimation using machine learning
- Stereo Depth estimation using ML using AHCF (Attentive Hybrid Cost Filtering). Using context clues in environment to generate depth maps.
- Neural network based one shot 3D model generation: see Duster and Master like using VGGT
- NeRF (Neural Radiance Fields): What if neural net WAS the 3D data instead of using it to generate point clouds? 
- Gaussian Splatting: Using gaussians to represent a 3D model
- Triangle splatting: Using triangles instead of Gaussian to optimize 3D scene


Citation: The Evolution of Image Baed 3D Reconstruction (https://www.youtube.com/watch?v=Gwib5IcTKHI&list=PLcjo_v5TQGE3C-MMCxQw6_zWtFd8-8c9P)
