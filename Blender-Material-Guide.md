## `obj` and `mtl` File

Graphic library now can load `obj` files with materials specified in `mtl` files. To properly export these contents, we should briefly know how they work.

### Brief Explanation

OBJ files are composed of vertices, faces and normal vectors. Without extra info, it can only describe a mesh without color. This is why when we export the model, we always have a `mtl` file go with it. To use a `mtl` file in `obj` file, there is always a line like this on top: `mtllib filename.mtl`.  
To apply a material to faces, we put `usemtl MatName` before face sections to specify the color of those faces.

Then, how to create a material in `mat` file?

### Color Parameters in Phong Model and in `mtl`

The shading scheme we use is Phong shading model. It is composed of:
- Ambient `(r, g, b)`: a term that would be multiply with a very dim ambient light. Usually just 1 1 1.
- Diffuse `(r, g, b)`: the major color of the object.
- Specular `(r, g, b)`: the reflection color of the object. For normal object, it would be gray, that is `r=g=b`. For metal, its specular color can have a hint.
- Emission `(r, g, b)`: emission color of the object. Usually just 0.
- Shininess `s`: this determines how big is the highlight spot. The larger the value, the smaller the highlight.

Luckily, these parameters are also present in `mtl` file!
- `Ns s`: shininess.
- `Ka r g b`: ambient.
- `Kd r g b`: diffuse.
- `Ks r g b`: specular.
- `Ke r g b`: emission.

We create a material by: `newmtl MatName`, and then specify these parameters. We can have multiple materials in `mtl` file.

### Manual Coloring

With these in mind, we can manually color models. For example, I create a `default.mtl` and use it in `bunny.obj` so its color is no longer hard-coded.

<table style="width:100%">
<tr>
<th>default.mtl</th>
<th>bunny.obj</th>
<th>Image</th>
</tr>
<tr>
<td>
<pre><code>
# default.mtl
newmtl Green
Ns 100.000000
Ka 1.000000 1.000000 1.000000
Kd 0.100000 0.800000 0.500000
Ks 0.100000 0.800000 0.400000
Ke 0.000000 0.000000 0.000000

newmtl Yellow
Ns 100.000000
Ka 1.000000 1.000000 1.000000
Kd 0.500000 0.800000 0.000000
Ks 0.400000 0.800000 0.000000
Ke 0.000000 0.000000 0.000000
</code></pre>
</td>
<td>
<pre><code>
# bunny.obj
mtllib default.mtl
# vertices
v ...
v ...
# normals
vn ...
vn ...
# faces
usemtl Green
f ...
f ...
usemtl Yellow
f ...
f ...
</code></pre>
</td>
<td>
<img src="https://cdn.jsdelivr.net/gh/TonyZYT2000/ImageHost@master/WeirdBunny.png"/>
</td>
</tr>
</table>

## Do All These in Blender!

Above method would work but is very boring. Instead, we can color the model in Blender, export `obj` and `mtl` and import in our program.

### Make Sure Normal is Normal

Before coloring, it is important to make sure normal vectors are facing correctly. We can turn on `face orientation` in Blender. Blue means the outer face and red means the inner face. Only the outer face can be lit correctly.

![Face Orientation](https://cdn.jsdelivr.net/gh/TonyZYT2000/ImageHost@master/FaceOrientation.png)

In this example, the ground is flipped. By rotating it `180` degrees, we can have the outer side pointing up.

### Simple Color

Then, we can just assign colors in Blender. The shader in Blender is very powerful, but when export, it will convert its color to the parameters we specified above. Below, we create a material and mess with its parameters.

|![Create Material](https://cdn.jsdelivr.net/gh/TonyZYT2000/ImageHost@master/CreateMaterial.png) | ![BSDF](https://cdn.jsdelivr.net/gh/TonyZYT2000/ImageHost@master/BSDF.png?) |
| --- | --- |

The terms that really make a difference are those in red rectangle.
- Base color will just be `Kd` diffuse.
- When metallic is $0$, `Ks` is just specular times base color.
- When metallic nonzero and with perhaps specular tint, Blender will calculate the correct `Ks` with some ~~magic~~ math.
- Roughness will affect `Ns` with some underlying math.


### Export

Any way, we can now create materials in Blender. When we export `obj` file with "Write Material" enabled, we will get `obj` file with `mtl` file that could directly be used in our program. The image below also configures the coordinate system so model will be positioned correctly in our program.

![Export](https://cdn.jsdelivr.net/gh/TonyZYT2000/ImageHost@master/ExportOBJ.png)

## Texturing

Now, I will briefly discuss how to texture the model. There are many online texture resources that can greatly enhance the visual result. Notice to view the material, you should select the material preview mode on the upper right corner.

![Textured Result](https://cdn.jsdelivr.net/gh/TonyZYT2000/ImageHost@master/TextureResult.png)

The major texture mapping we have implemented are diffuse, specular and normal mapping. As their name suggest, they replace diffuse, specular and normal with values encoded in image. They can be attached and visualized in Blender easily. Just click on "Base Color", "Specular" and "Normal" in the material BSDF, and attach "Image Texture" nodes respectively.

### Diffuse Map

![Diffuse Map](https://cdn.jsdelivr.net/gh/TonyZYT2000/ImageHost@master/DiffuseMap.png)

### Specular Map

![Specular Map](https://cdn.jsdelivr.net/gh/TonyZYT2000/ImageHost@master/SpecularMap.png)

### Normal Map

| ![Normal Map 1](https://cdn.jsdelivr.net/gh/TonyZYT2000/ImageHost@master/NormalMap1.png) | ![Normal Map 2](https://cdn.jsdelivr.net/gh/TonyZYT2000/ImageHost@master/NormalMap2.png) |
| --- | --- |

Normal map involves two steps. We first attach a "Normal Map" node to "Normal", attach "Image Texture" as its color.

### Repetition

Above method will map a texture to a whole surface. However, in some circumstances, we may want to repeat the texture pattern.

![Texture without Repetition](https://cdn.jsdelivr.net/gh/TonyZYT2000/ImageHost@master/TextureNoRepeat.png?)

For example, if a single texture occupies the whole ground, it will be enlarged too much. When we zoom in, the ground will be blurry. It is reasonable to have it repeated several times. This can be operated in the "UV Editing" tab in Blender.

![UV Editing](https://cdn.jsdelivr.net/gh/TonyZYT2000/ImageHost@master/TextureUVEdit.png)

The pane on the left shows the texture we attached, and the pane on the right shows the model. Make sure to select the model you want to texture, so its texture shown on the left.

When we select the surface that we want to texture, and view its texture in left pane, there will be a gray overlay telling the region we are mapping the texture. Select the whole region and scale it (by pressing "S"). This will make the texture region larger than the actual texture image. Blender would then automatically repeat the texture image (nothing happen in the left pane, but this will be visible in model viewer).

| Select | Scale |
| --- | --- |
| ![Select](https://cdn.jsdelivr.net/gh/TonyZYT2000/ImageHost@master/TextureSelect.png) | ![Scale](https://cdn.jsdelivr.net/gh/TonyZYT2000/ImageHost@master/TextureScale.png) |

Then, go back to the "layout" tab and view our model in material preview mode. We should have repeated texture on the plane that would be blurry when zoomed closer.

![Texture with Repetition](https://cdn.jsdelivr.net/gh/TonyZYT2000/ImageHost@master/TextureWithRepeat.png)

### Export

The export is easy. For convenience, save the blend file with all the textures, and export to same folder. The `obj` 'mtl` files plus all the textures would be all the things we need to import in our program.

