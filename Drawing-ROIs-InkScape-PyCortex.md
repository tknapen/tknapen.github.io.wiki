# Drawing ROIs in Inkscape

- original tutorial and figures by Nick Hedger ([N-HEDGER](https://github.com/N-HEDGER))

Pycortex uses an svg file of the cerebral cortex flatmap. On that 2D surface you can easily draw ROIs as SVG paths, without having to draw in 3D, which requires all sorts of specialized programs. These 2D SVG ROIs are also easily rendered in 3D in the pycortex webviewer interface. 

But, when you randomly draw shapes on a surface, they will either have gaps or overlap, which is not what we want - we want the surface to be tiled perfectly with complementary ROIs. This tutorial shows you how to create those complementary ROIs in Inkscape. 

1. Define some appropriate data for drawing the ROI you want to draw. Here I define a binary mask based on the Glasser parcellation. Equally, this could be polar angle data, or t statistics resulting from some contrast.  I want to draw a part of the **STS** referred to as **STSva** (see white region below).  Note that this neighbours other portions of the **STS** (the **STSdp** and the **STSda**). Potentially, this makes drawing the ROI quite difficult - as we ideally don’t want our new ROI to overlap with these existing ones.

![img1](https://github.com/tknapen/tknapen.github.io/blob/master/img/wiki/pycortex_inkscape/image8.png)
![img1](https://github.com/tknapen/tknapen.github.io/blob/master/img/wiki/pycortex_inkscape/image2.png)

2. Now use the `cortex.utils.add_roi` command to create the ROI. The first argument is the data, the second argument is the name of the ROI you want to draw. Inkscape should open. 

![img1](https://github.com/tknapen/tknapen.github.io/blob/master/img/wiki/pycortex_inkscape/image9.png)

3. Make sure the ROI you want to draw is highlighted in the layers panel. 

![img1](https://github.com/tknapen/tknapen.github.io/blob/master/img/wiki/pycortex_inkscape/image7.png)

4. Select the freehand line tool.

![img1](https://github.com/tknapen/tknapen.github.io/blob/master/img/wiki/pycortex_inkscape/image12.png)

5. Use the data to guide drawing the ROI. Make a closed path. Rather than just trying to trace the line where the current ROI meets the border of the other ROIS, just let the line invade into the neighbouring ROIS. However, take note of the ROIs that you invade. Here for instance, I invade into the **STSda** and **STSdp**.

![img1](https://github.com/tknapen/tknapen.github.io/blob/master/img/wiki/pycortex_inkscape/image5.png)

6. Repeat 1-3 for the other hemisphere, if necessary.

7. For these invaded layers, right click on them in the layers panel and select ‘duplicate current layer’ (in my case, this creates **STSda_copy** and **STSdp_copy**). Then raise all these new, duplicated layers to the top.

8. Also create a duplicate of the current layer in which you drew the new ROI (in my case this will create **STSva_copy**). Leave this in its default position.

9. Now use the ‘select and transform objects’ tool to select all of the invaded layers. Hold shift to select multiple. 

![img1](https://github.com/tknapen/tknapen.github.io/blob/master/img/wiki/pycortex_inkscape/image11.png)
![img1](https://github.com/tknapen/tknapen.github.io/blob/master/img/wiki/pycortex_inkscape/image3.png)

10.  Now press Path - Union to select these invaded roi paths. A new path will be created that encompasses all of them you just selected. 

![](https://github.com/tknapen/tknapen.github.io/blob/master/img/wiki/pycortex_inkscape/image5.png)

11.  Now select the path you just drew for the new ROI and this new, unified path you just created. 

![img1](https://github.com/tknapen/tknapen.github.io/blob/master/img/wiki/pycortex_inkscape/image13.png)

12. Now- press Path - Difference.
13. Repeat 7-10 for the other hemisphere, if necessary.
14. Now delete the layer you initially drew the ROI in (i.e. in my case STS_va).
15. You will notice that the segments that invade other ROIS have now disappeared. 

![img1](https://github.com/tknapen/tknapen.github.io/blob/master/img/wiki/pycortex_inkscape/image1.png)

16. Rename the duplicate of this layer the original name (ie. rename ‘STSva_copy’ to ‘STSva’). This layer now contains the appropriate path for this ROI. 
17. Delete all the duplicates of the other layers you created (i.e. STSda_copy and STSdp_copy).
18. Press save. Then exit inkscape.
19. To verify that the ROI has been created successfully, try something like the following:

![img1](https://github.com/tknapen/tknapen.github.io/blob/master/img/wiki/pycortex_inkscape/image4.png)
 
20. Note that the following result has been produced. The ROI now adjoins nicely with the neighbouring ROIS without invading them, and will be shown in webgl too. 

![img1](https://github.com/tknapen/tknapen.github.io/blob/master/img/wiki/pycortex_inkscape/image6.png)




