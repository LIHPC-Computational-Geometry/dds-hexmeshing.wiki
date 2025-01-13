https://github.com/brunolevy/GraphiteThree

# How to add a custom colormap

1. Open [GIMP](https://www.gimp.org/) and create a 1px-high image, as wide as you need. Color each pixel with the pencil tool.
![Capture d’écran du 2024-09-25 14-40-25](https://github.com/user-attachments/assets/502f0ca0-15c8-48f1-a123-f4a1d8d2f361)
1. Export the image as XPM into the Graphite source tree: `GraphiteThree/lib/icons/colormaps/my_colormap.xpm`
1. Edit the `autogui.colormaps` variable defined in `GraphiteThree/lib/autogui.lua` to append `{'my_colormap',false}`
1. Your colormap is now available in Graphite:
![Capture d’écran du 2024-09-25 14-52-29](https://github.com/user-attachments/assets/0154ee15-3a3f-4170-b1fd-1b66582b5b36)

> [!NOTE]
> This exact colormap can be found here : https://github.com/LIHPC-Computational-Geometry/validity-first-polycube-labeling/blob/main/src/labeling_colormap.xpm
