# Creating PBR Patch files for mods

### Background info
I recommend checking the following [link](https://github.com/Tantares/Resurfaced/wiki/Quick-and-Dirty-PBR-(with-Team-Color)) 
for a refresher on how the Resurfaced/Technicolor PBR system works.

Essentially, there are 7 textures that need to be generated, which are then packed into 3 images.
- The modified Diffuse and Glossy textures are packed into an Albedo texture, usually with an `-a` suffix.
- The Metal map goes into it's own texture with a `-m` suffix.
- Lastly, the Team color texture packs the Primary and Secondary color maps into the red and green channels respectively,
  as well as a modified Glossy and metal maps that are adjusted in the areas where the primary and secondary channels have white pixels. This one uses a `-tc` suffix by convention.

You'll want to edit various parts of the source images to make things look better with PBR rendering.
The following is by no means a definitive how to, but I find that following the following guidelines gives me decent results:
- For the Diffuse map, I try to aim for a pixel value of about 135 grey for metal and team color-able areas.
  Boost saturation of areas that should have color, such as wires, up to 120, 
  and de-saturate any metal and team color areas to compensate for compression artifacts. 
- For the Glossy map, metal and team color areas should have a value of around 200, and the team color version should half the brightness.
  Metal maps are pretty easy, white for metal and black for not metal, with the team color area set to black on the team color version.

Finally, before I get into it, I've tried to document the process as well as I can given the time available to me, 
but these steps will likely make much more sense if you browse the patcher files as examples.
Also, anywhere you see something like `[texture-name]`, that's a stand in for the actually texture-name or other item that you are working with.

### The general steps

1. <b>Get the model name of a given part.</b><br>
   I find the easiest way to do this is to open the ModuleManger.ConfigCache file in the KSP GameData directory.<br>
   Then search for `name = [Part-Title]` to find the path to the model file for that part.<br>This takes into account any mods that override part models, such as ReStock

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

<b> For each material that references a unique texture, we'll have to create a patch, following steps 4-9:</b>

4. <b>Create a folder called `[texture-name]` in the `[mod-name]/[texture-category]` folder,<br>
   and create a Masks folder inside of that folder.</b>

5. <b>Split the dds source texture (located in the same folder as the model) into RGB (Diffuse) and A (Glossy) channels.</b><br>
   To make this process easier, I've created a tool to pack and unpack PNG and DDS images into their component channels.<br>
   [Download Link Here](https://github.com/coldrifting/ImagePack/releases/latest)</b>

   Note: Since we are editing DDS files, which are lossily compressed (Think MP3, not PNG), there will be some loss of quality, 
   but we only need to do this once, so it shouldn't be too bad, especially if the file was compressed with the newer BC7 algorithm

6. <b>Load the diffuse image into a SVG image editor, and create your masks</b><br>
   Mask out where the primary and secondary team colors should go in black and white.<br>
   You can use grayscale gradients if you want to get really fancy, but simple black and white cutouts should be fine.<br>
   Once that's done, load the glossy image as well, and create any masks you think you'll need for the diffuse, glossy, and metal maps.<br>
   These mask files should cover anywhere where you think you'll need to make selective edits to the original textures.

7. <b>Save the masks you created in the previous step as SVG files inside the `[mod-name]/[texture-category]/[texture-name]/Masks` folder</b><br>
   If you use Inkscape, you can save as a plain SVG to reduce the file size. 

   You can also save PNG files inside `[mod-name]/[texture-category]/[texture-name]/Fill`, if what you need to do can't be done with vector graphics.
   Try to keep the amount of pixels minimal to avoid copying other assets wholesale and potential infringing on the source mod's license

8. <b>Once your masks are created, load the diffuse image into an image editor and import the SVG as a new layer.</b><br>
   If you're using [Paint.Net](https://paint.net/), I recommend installing the [SVG plugin](https://github.com/otuncelli/Scalable-Vector-Graphics-Plugin-for-Paint.NET/releases/latest).

   Copy the background layer to a new layer, then use the imported mask to select what you don't want to change, and delete it from the new layer.<br>
   Now you can play around with filters to get things to look how they need to.<br>
   As of the time of writing this article, the following operations are supported by the patcher:
   - Brightness (Lighten or Darken)
   - Copy (Copy a previous group, for example, to start a new group like metal_alt with edits from metal)
   - Curves (Create a lookup table to adjust pixel brightness dynamically - Very Useful!)
   - Fill (Fills the image with a single color, a set of channels from a dds file in gamedata, or a provided PNG)
   - Invert (Invert colors)
   - Saturation (Adjust color saturation)
   
   Repeat as needed until the diffuse looks right, then repeat the whole process for the glossy channel.<br>
   I recommend naming your layers to the effect you used, along with any relevant parameters, to make transferring to the patcher easier.

9. <b>Now it's time to make the actual patcher for this texture.</b><br>
   Create a YAML file called `[texture-name].yaml` inside `[mod-name]/[texture-category]/[texture-name]`,<br>
   and inside it, add the size of the image, and for each texture group, list your operations, with any masks applied to them.<br>
   <b>Here's an example below:</b>

   ```yaml
   # Assets can have both texture and model config sections defined
   # See the end of this article for more details on the model section
   texture:
     # The width and height of the texture
     size: [512, 512] 
   
     # A texture group
     color_primary: 

       # An effect
     - fill:
          # Loaded images always have an extension
          # PNG files are searched for in the Fill subfolder, not the Masks subfolder
         image: ReStock/Assets/Coupling/restock-airlock-inflatable-1.dds

         # Which channels to use when loading an image. 
         # When loading PNG images, set to rgba to use the alpha channel as the mask
         channels: rgb

        # Where should this effect be applied to
         mask: color_primary
   
     - curves:
         points: [ [44, 160], [114, 236] ]
         mask: color_primary # Masks are listed without the .SVG extension. Add an exclamation point to a mask to invert it
   
     color_secondary:
     - fill:
         image: ReStock/Assets/Coupling/restock-airlock-inflatable-1.dds
         channels: rgb
         mask: color_secondary
   
     - curves:
         points: [ [20, 128], [64, 230] ]
         mask: color_secondary
   
     diffuse:
     - fill:
         image: ReStock/Assets/Coupling/restock-airlock-inflatable-1.dds
         channels: rgb
   
     - saturation:
         percent: 0
         mask: window
         invert_masks: True # Inverts the final resulting mask from a single mask or a group of mask files
   
     - saturation:
         percent: 120
         mask: window
   
     - curves:
         points: [ [64, 160] ]
         mask: metal_1
   
     - curves:
         points: [ [64, 96] ]
         mask: metal_2
   
     - curves:
         points: [ [64, 128] ]
         mask: metal_3
   
     - curves:
         points: [ [64, 85] ]
         masks: 
         - color_primary
         - color_secondary
   
     gloss:
     - fill:
         image: ReStock/Assets/Coupling/restock-airlock-inflatable-1.dds
         channels: a
   
     - curves:
         points: [ [64, 128] ]
         mask: metal_4
   
     - curves:
         points: [ [40, 128], [90, 192], [255, 225] ]
         mask: metal_5
   
     - curves:
         points: [ [40, 128], [128, 232] ]
         mask: metal_2
   
     - curves:
         points: [ [30, 128], [100, 230] ]
         masks:
         - metal_1
         - metal_4
         - color_secondary
   
     - curves:
         points: [ [10, 128], [27, 207], [64, 235] ]
         mask: color_primary
   
     gloss_alt:
     - copy:
          group: gloss
   
     - brightness:
         percent: 50
         masks: 
         - color_primary
         - color_secondary
   
     metal:
     - fill:
         color: white
   
     - fill:
         color: black
         mask: window
   
     metal_alt:
     - copy:
         group: metal
   
     - fill:
         color: black
         masks: 
         - color_primary
         - color_secondary
   ```

   Note that their are 7 main groups:
   - color_primary
   - color_secondary
   - diffuse
   - gloss
   - gloss_alt
   - metal
   - metal_alt
   and they run in that order.
   
   If you just have 1 mask, you can set the mask key, but if you have multiple you want to apply to a single operation, 
   you'll need to use the masks key with a list of masks prefixed with a dash, as seen above.
   
   Finally, run the patcher and compare the image results (Again, I recommend using the ImagePacker program linked above).
   
   Once you're satisfied, you're done with the image part!

10. <b>Finally, you'll need to apply the created textures to the part</b><br>
    In `[Mod-Name]/Materials/[texture-category].yaml` (Creating the file if it doesn't exist), <br>
    add a material section, and then add a part section referencing 1 or more materials:<br>
    <b>For example:</b>
    ```yaml
    materials:
    - name: restock-pbr-patch-airlock-inflatable-1  # The name of the material definition to be applied by a part below
      main_tex:       ReStockPBR_Patch/Assets/Coupling/restock-airlock-inflatable-1-a
      metal_map:      ReStockPBR_Patch/Assets/Coupling/restock-airlock-inflatable-1-m
      team_color_map: ReStockPBR_Patch/Assets/Coupling/restock-airlock-inflatable-1-tc
      bump_map:                ReStock/Assets/Coupling/restock-airlock-inflatable-1-n
      emissive:                ReStock/Assets/Coupling/restock-airlock-inflatable-1-e
      tc1: sovietGreen  # A team color preset from technicolor
      tc2: metalBluish  # Set to blank or leave it out of the config file to only have a primary color
    
    parts:
    - name: InflatableAirlock
      after: ReStock  # Which mod the resulting patch should run after
      restock_plus_name: restock-airlock-1
      materials:
      - zone: main  # The technicolor zone the material should belong too
        name: restock-pbr-patch-airlock-inflatable-1
        target_material: restock-airlock-inflatable-1
    
      - zone: none  # Which technicolor zone this material should be applied to
        name: restock-pbr-patch-crewed-endcap-2  # The name of the material definition above to apply
        target_material: restock-crewed-endcap-2  # Set this to the material name of a mesh, as seen in blender
        target_transforms:
        - restock-crewed-endcap-2 # The name of a transform to select. Leave blank to just target a specified material
        ignore_transforms:
        - flag  # The name of a transform that needs to be ignored, typically because it is a child of a target_transform
    ```
    Some notes about the above config file:
    - In the material, tc1 and tc2 are preset names defined in config files located at `[KSP GameData]/Technicolor/Swatches`.
    - The name of any materials listed under a part should match the name of a material defined in the materials section
    - You can duplicate materials with different names with the same textures if you need different team colors for different transforms of a part
    - Notice how I've referenced the normal map from the original ReStockMod, which means I don't have to copy it to the PBR patch mod.
    - There's support for duplicating a part config to support both the MakingHistory version and ReStockPlus version with one config via the restock_plus_name field.
    - The following zones are included in technicolor by default:
      - main
      - shrouds
      - details
      - insulation
      - fabric
      - mli
      - ladders
      - hatches
      - tiles
    
    Finally, run the patcher again to create a KSP config file that adds shabby materials and patches the correct parts

11. <b>Copy the resulting patcher output to the GameData folder, and test it out in game.</b><br>
    Make any tweaks necessary, until you get it looking the way you like.<br>
    
    <b>You're Done!</b>

### P.S. - Model Adjustments

If you need to, there's also a model patcher you can run against source file models to adjust things such as uvs, normals, materials, and even transfer triangles from one transform to another, but most files shouldn't need this. 
If you're interested, check out `RestockPBR_Patch/Resources/Assets/Aero/restock-pbr-intake-mk2-ramp-1/restock-pbr-intake-mk2-ramp-1.yaml`
(or `RestockPBR_Patch/Resources/Assets/Command/restock-mk2-pod/restock-mk2-pod.yaml` for a simpler example)
to get an idea of what it's capable of, and/or check out the python patcher source code.