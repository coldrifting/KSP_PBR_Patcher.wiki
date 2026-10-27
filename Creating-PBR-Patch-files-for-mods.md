# Creating PBR Patch files for mods

### Background info
I recommend checking the following [link](https://github.com/Tantares/Resurfaced/wiki/Quick-and-Dirty-PBR-(with-Team-Color)) 
for a refresher on how the Resurfaced/Technicolor PBR system works.

Essentially, there are 7 textures that need to be generated, which are then packed into 3 images.
- The modified Diffuse and Glossy textures are packed into an Albedo texture, usually with an `-a` suffix.
- The Metal map goes into it's own texture with a `-m` suffix.
- Lastly, the Team color texture packs the Primary and Secondary color maps into the red and green channels respectively,
  as well as a modified Glossy and metal maps that are adjusted in the areas where the primary and secondary channels have white pixels. This one uses a `-tc` suffix by convention.

### General Texturing Tips
You'll want to edit various parts of the source images to make things look better with PBR rendering.
The following is by no means a definitive how to, but I find that following the guidelines below gives me decent results:
- For the Diffuse map, I try to aim for a pixel value of about 135 grey for metal and team color-able areas.
  Boost saturation of areas that should have color, such as wires, up to 120 percent, 
  and de-saturate any metal and team color areas to compensate for compression artifacts. 
- For the Glossy map, metal and team color areas should have a pixel value of around 200, and the team color version should half the brightness.
  Metal maps are pretty easy, white for metal and black for not metal, with the team color area set to black on the team color version.

Finally, before I get into it, I've tried to document the process as well as I can given the time available to me, 
but these steps will likely make much more sense if you browse the patcher files as examples.
Also, anywhere you see something like `[texture-name]` with brackets, that's a stand in for the actually texture-name or other item that you are working with.

### The general steps

1. <b>Get the model name of a given part.</b><br>
   I find the easiest way to do this is to open the ModuleManger.ConfigCache file in the KSP GameData directory.<br>
   Then search for `name = [Part-Title]` to find the path to the model file for that part.<br>
   This takes into account any mods that override part models, such as ReStock

2. <b>Load the model file into Blender</b><br>
   Next, import the .mu file from step 1 into Blender using the [Mu Plugin](https://github.com/taniwha/io_object_mu)<br>
   I recommend installing my [helper addon](https://github.com/coldrifting/io_object_mu_drag_drop) which lets you drag and drop .mu files into blender

3. <b>Research texture names</b><br>
   Once in blender, use viewport and outliner (on the left) to select meshes, 
   then switch to the material tab underneath the outliner
   (It's the one with a red and black checkerboard pattern on a sphere).

   Scroll down to the Mu Shader section, then expand the Textures dropdown.<br>
   Click on _MainTex if it is not selected, and remember it's name.

   Keep in mind there may be multiple materials in a Mu model file.<br> 
   To get a list of all materials, click the drop down button with a photo icon in the outliner (The Display Mode Toggle), <br>
   and select Blender File, then expand the Materials Section.

   To go back to the normal outliner view, click the file icon that has replaced the photo icon and select View Layer.

<b> For each unique texture that the model references, we'll have to create a patch, following steps 4-7:</b>

4. <b>Split the DDS source texture (located in the same folder as the model) into its RGB (Diffuse) and A (Glossy) channels.</b><br>
   To make this process easier, I've created a tool to pack and unpack PNG and DDS images into their component channels.<br>
   [Download Link Here](https://github.com/coldrifting/ImagePack/releases/latest)</b>

   Note: Since we are editing DDS files, which are lossily compressed (Think MP3, not PNG), there will be some loss of quality, 
   but we only need to do this once, so it shouldn't be too bad, especially if the file was compressed with the newer BC7 algorithm

5. <b>Plan your source texture edits</b><br>
   Open the Diffuse and Glossy images you extracted from the previous step and plan out where and how you will make your edits in an image editor.
   Using LUT curves is going to be your best friend here, and remember that you can copy textures from the specular (A) channel to the diffuse (RGB)
   or vise-versa if it will work better for the edits you need to make. Remember to follow the general texturing tips listed at the top of this page.

   As of the time of writing this article, the following operations are supported by the patcher:
   - Brightness (Lighten or Darken)
   - Copy (Copy a previous group, for example, to start a new group like metal_alt with edits from metal)
   - Curves (Create a lookup table to adjust pixel brightness dynamically - Very Useful!)
   - Fill (Fills the image with a single color, a set of channels from a DDS file in gamedata, or a provided PNG)
   - Invert (Invert colors)
   - Saturation (Adjust color saturation)
   - Blur (Apply a Gaussian blur with a set radius)
   - Noise (Add monochromatic noise with a set coverage percentage and intensity)

6. <b>Load the diffuse image into a SVG image editor, and create your masks</b><br>
   Now we need to make an SVG file that will contain the masks the define where we want to apply our edits to the source texture.
   In an SVG editor like Inkscape, load the diffuse and glossy images as references and make objects 
   representing each mask you will need for each individual edit to the texture.
   To make them easier to distinguish, you can assign different colors, 
   and the patcher will replace the fill and/or stroke of each mask with white by default.<br>
   If you need to, you can also embed PNG raster image data inside the SVG file, but try to avoid these if possible,
   to avoid blowing up the file size and potential infringement of the source mod's license.
   When you're done creating masks, save the SVG file with the name `[texture-name]` inside the `Source/[mod-name]/Textures/[texture-cateogry]` folder.

7. <b>Now it's time to make the actual patcher for this texture.</b><br>
   Create a YAML file called `[texture-name].yaml` next to the SVG file with the same name,<br>
   and inside it, add the size of the image, and for each texture group, list your operations, with any masks applied to them.<br>
   <b>Here's an example below:</b>

   ```yaml
   size: [ 256, 512 ] # The size of the source image (width by height)
   
   # Each group defines 1 or more operations to run
   color_primary:
     - fill:
         color: white
         masks:
           - color_primary 
   
   color_secondary:
     - fill:
         color: white
         masks:
           - color_secondary

   diffuse:
     # Copy a source image from the GameData folder
     # You can choose which channels to copy from the image (rgb, a, or rgba)
     - fill:
         image: Squad/Parts/Aero/airbrake/airbrake.dds
         channels: rgb 
   
     # I recommend setting saturation to 0 for non-color parts to reduce the visibility of compression artifacts
     # A saturation percentage of 120 is a good default for parts with color
     - saturation:
         percent: 0
   
     # Apply a LUT curve for adjusting brightness
     # You'll probably use this operation the most
     # Points are a list of X and Y pairs that each range from 0 to 255, listed in order of the x coordinates
     - curves:
         points:
           - [ 0, 75 ]
         # Notes about Masks
         # Masks are referenced by their id, which can be found by opening the SVG file you created earlier with a text file
         # Ids are not Inkscape labels. You can assign an ID to an object in Inkscape by using the object properties window.
         # Add an exclamation mark to the end of a mask name to set it to black instead of white
         # bg is a special mask keyword that gets a mask that covers the whole image
         # When an exclamation mark is applied to the special bg mask, it turns the mask white instead
         # This is useful to invert a mask as seen below
         masks:
           - bg! 
           - color_primary!
   
     - curves:
         points:
           - [ 255, 180 ]
         masks:
           - color_primary
   
     # To copy an embedded image from the SVG masks file, reference the id of the layer (no slashes)
     - fill:
         image: blur
   
   gloss:
     - fill:
         image: Squad/Parts/Aero/airbrake/airbrake.dds
         channels: rgb
   
     - saturation:
         percent: 0
   
     - curves:
         points:
           - [ 64, 115 ]
         masks:
           - bg!
           - color_primary!
   
     - fill:
         image: blur_gloss
   
     - curves:
         points:
           - [ 64, 90 ]
   
     - fill:
         color: "#DDDDDD"
         masks:
           - danger
   
   gloss_alt:
     - copy:
         group: gloss
   
     - brightness:
         percent: 50
         masks:
           - color_primary
   
   metal:
     - fill:
         color: white
   
   metal_alt:
     # Copy a previously ran group to use as a base for this texture
     - copy:
         group: metal 
   
     - fill:
         color: black
         masks:
           - color_primary
   
   ```

   Note that there are 7 main texture groups:
   - color_primary
   - color_secondary
   - diffuse
   - gloss
   - gloss_alt
   - metal
   - metal_alt

   and they run in that order (important if you wish to use the copy function to copy a previously ran group!).

   Finally, run the patcher and compare the image results 
   (Again, I recommend using the ImagePacker program linked above to see the individual RGB and A channels separately).

   This process requires a lot of fine tuning, going back to edit the SVG masks and the operation parameters in the YAML config.
   
   Once you're satisfied, you're done with the texturing part!

8. <b>Applying custom textures to parts</b><br>
   Now we need to tell the game to use our new textures by patching the part's model file.

   Create a YAML file with the same name as the model you want to patch 
   (See above for finding the model name) in the folder `Source/[Mod-Name]/Models/[Category]`<br>

   Here's an example of a model config below:
   ```yaml
   part: airbrake1  # The name of the part to patch
   model: Squad/Parts/Aero/airbrake/Airbrake  # the gamedata relative path to the model file to patch
   override: True  # If the source part CFG does not define a MODEL node (i.e. older parts that just have mesh = model.mu), this is required

   color_zones:
     main:
       tc1: porkjetWhite
       tc2: porkjetBlack
       # Only apply these colors to transforms that have one of the following materials
       materials:
         - example_material_1 
       # Only apply these colors to transforms that match one of the following names
       transforms:
         - example_transform_name_1
         - example_transform_name_2
     tiles:
       copy: material_1 # The name of the material to copy
       tc1: tileBlack
       # You can leave tc2 out to default it to blank (aka use tc1 or a metal texture instead, depending on how the texture is setup)
   ```

   Some notes about the above config file:
   - The patcher will patch the model file specified, 
     create a config file that tells the game to use the new model file, 
     and add a patch for technicolor color zones
   - In the material, tc1 and tc2 are preset names defined in config files located at `[KSP GameData]/Technicolor/Swatches`
   - Valid zone names can be found at `[KSP GameData]/Technicolor/TechnicolorZones.cfg`. As of writing this, they are:
     - main
     - shrouds
     - details
     - insulation
     - fabric
     - mli
     - ladders
     - hatches
     - tiles
   - If Material and Transform filters are active for a color zone, 
     all transforms matching a listed transform name that have a material matching a given material name will get the specified color zone applied
   - You can duplicate materials with different names with the same textures 
     if you need different team colors for different transforms of a part that reference the same material. 
     Use the copy parameter as seen above

   Finally, run the patcher to create the mod output folder

9. <b>Copy the resulting patcher output to the GameData folder, and test it out in game.</b><br>
   Make any tweaks necessary, until you get it looking the way you like.<br>
    
   <b>You're Done!</b>

### P.S. - Model Adjustments

If you need to, there's also a model patcher you can run against source file models to adjust things such as uvs, normals, materials, and even transfer triangles from one transform to another, but most models shouldn't need this. If you're interested, here's some config files that do a few different things to give you an idea of what you can do: 
- `Source/RestockPBR_Patch/Models/Command/restock-pbr-cockpit-mk2-1.yaml`
  - Fixing normals so that smooth surfaces look nice, <br>
    and transferring triangles from one mesh to another so that heat tiles look right in the thumbnail
- `Source/RestockPBR_Patch/Models/Aero/restock-pbr-intake-mk2-ramp-1.yaml`
  - A very complicated config with added support for multiple heat tile variants
