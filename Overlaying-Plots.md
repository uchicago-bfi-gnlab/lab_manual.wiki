How to overlay plots with transparency:

You need to use a photo editor that will allow you to adjust the transparency of layers. An example of an online photo editor with this feature is [Photopea](https://www.photopea.com/). To construct an image with overlay:
1. Start a new document with appropriately sized canvas 
1. Paste both images into the editor
1. The editor should have pasted the images as separate layers. In Photopea the layers can be accessed on the righthand side of the screen (circle 1). Choose the top layer and adjust its opacity downward (circle 2), until the bottom layer is clearly visible. If you would like to change the ordering of the layers this can be done by dragging and dropping the order.
![](https://github.com/ganong-noel/ra_manual/blob/e0f550f0149515503d3e9447bd5284c14f654526/overlay_explain_2.PNG?raw=true)
1. You can adjust the sizing of the image so that axes ticks line up using the "transform controls" in Photopea which can be accessed in a checkbox (circle 2) once the move tool (circle 1) is selected. In other image editors, they should similarly be accessed on some variation of the name "transform".
![](https://github.com/ganong-noel/ra_manual/blob/e0f550f0149515503d3e9447bd5284c14f654526/overlay_explain_1.PNG?raw=true)


If you are replicating a plot using ggplot, you may find it helpful to use the breaks argument in scale functions (e.g. scale_y_continous(breaks = c(0, 0.1, 0.4)) to have common tick marks with the image you are replicating.