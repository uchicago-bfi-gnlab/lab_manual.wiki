
This document describes default settings. We deviate from these defaults in specific cases when a plot is unclear or ugly.

## Make plots in R
* Legend positioning
    * Default is bottom-right `c(0,1)` inside the plotting area
    * Caveats:
        * move legend so it doesn't block data. [Instructions](https://stackoverflow.com/questions/10747307/legend-placement-ggplot-relative-to-plotting-region/35193668#35193668).
        * if there is no place within the plot region that doesn't block data, put the legend below the plot area using `"bottom"`
* File format: plots are PNGs 6 inches wide by 4 inches 
    * We prefer PNG to PDF since git can [diff](https://help.github.com/articles/rendering-and-diffing-images/) on PNGs, but not PDFs.
        * Caveat: sometimes if you switch to a new computer there will be subtle plot differences ([example](https://github.com/ganong-noel/strategic/issues/281#issuecomment-519529238)). When you take over someone else's code, you should first run it without making any changes. Ideally, this will lead to a commit with only these plot changes.
    * Use 300 dpi
* Colors: use package `RColorBrewer` (nicely visualized at http://colorbrewer2.org)
    * for two colors or with an idea that we are moving around a single variable, we use `Blues`
    * for qualitaitve differences, we use `Set2`. if possible, add other info (e.g. `shape` aesthetic) so lines are distinguishable in black-and-white printing.  
* Scales: use `scale_y_continuous(labels = scales::percent)` for variables measured in percent and `scale_y_continuous(labels = scales::dollars)` for variables measured in dollars
* Animations: save intermediate plots in a list and then use `save_animation()` to automatically save the graphs following the naming conventions. See MWE [here](https://github.com/ganong-noel/lab_code/tree/master/examples/save_animation_example.R), which includes tips on getting the legend not to move. 
* Histograms with two series
  * use bars side-by-side to emphasize similarity (e.g. Figure 1 in our strategic default paper)
  * solid vs hollow bars to emphasize difference (e.g. online appendix figure 19 in our UI paper)

## Make plots in Python
Refer the the plot guide for R above for style. We use the package `plotnine` to make plots in python that look similar to `ggplot2` plots in R. Note the following useful tips:   
* Colors can imitate `ggplot` using `plotnine.scale_color_brewer()`, but to get the same transparency as the default in `RColorBrewer`, set the `alpha` argument in geoms. Markers use the markers available to `matplotlib` [here](https://matplotlib.org/api/markers_api.html) Linetypes also use `matplotlib` [linestyles](https://matplotlib.org/2.0.2/api/lines_api.html#matplotlib.lines.Line2D.set_linestyle)
    
    ```
    import plotnine as p9
    colors = p9.scale_color_brewer(type = 'qual', palette = 2)
    shapes = p9.scale_shape_manual(values = ['o', '^', 's', 'D'])
    vert_line = p9.geom_vline(xintercept = 1.5, linetype = '--')
    plot = plot + p9.geom_line(alpha=0.5) + shapes + vert_line
    ```