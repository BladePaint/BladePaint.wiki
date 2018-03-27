Guide to Editing document.svg
================================================================================
There are many types of blade designs and many differently shaped oars. The goal of this project is to be able to generate imagery of every type of oar while preserving the geometry of the original design. To accommodate the variety of constraints, there are options baking into the template files to give authors control over how they are mapped.

Tricks to editing with a text editor
--------------------------------------------------------------------------------
> See SUPPORT for software suggestions

### Document Header
```svg
<?xml version="1.0" encoding="UTF-8" standalone="no"?>
<!DOCTYPE svg PUBLIC "-//W3C//DTD SVG 1.1//EN" "http://www.w3.org/Graphics/SVG/1.1/DTD/svg11.dtd">
<svg xmlns="http://www.w3.org/2000/svg" version="1.1"
  preserveAspectRatio="xMidYMid meet"
  viewBox="0 0 3 1"
  width="1024"
  overflow="visible">
```

When editing the file it maybe necessary to change the `viewbox` attribute to a different value to preview changes. The format is as follows
```svg
viewBox="${min-x} ${min-y} ${width} ${height}"
```

Additionally, the `preserveAspectRatio` should be set based on the type of geometry in the design
```svg
preserveAspectRatio="<align> [<meetOrSlice>]"
```

> The **\<align>** parameter indicates whether to force uniform scaling and, if so, the alignment method to use in case the aspect ratio of the ‘viewBox’ doesn't match the aspect ratio of the viewport. The <align> parameter must be one of the following strings:
> - none - Do not force uniform scaling. Scale the graphic content of the given element non-uniformly if necessary such that the element's bounding box exactly matches the viewport rectangle.
**(Note: if <align> is none, then the optional <meetOrSlice> value is ignored.)**
> - xMinYMin - Force uniform scaling.
Align the <min-x> of the element's ‘viewBox’ with the smallest X value of the viewport.
Align the <min-y> of the element's ‘viewBox’ with the smallest Y value of the viewport.
> - xMidYMin - Force uniform scaling.
Align the midpoint X value of the element's ‘viewBox’ with the midpoint X value of the viewport.
Align the <min-y> of the element's ‘viewBox’ with the smallest Y value of the viewport.
> - xMaxYMin - Force uniform scaling.
Align the <min-x>+<width> of the element's ‘viewBox’ with the maximum X value of the viewport.
Align the <min-y> of the element's ‘viewBox’ with the smallest Y value of the viewport.
> - xMinYMid - Force uniform scaling.
Align the <min-x> of the element's ‘viewBox’ with the smallest X value of the viewport.
Align the midpoint Y value of the element's ‘viewBox’ with the midpoint Y value of the viewport.
> - xMidYMid (the default) - Force uniform scaling.
Align the midpoint X value of the element's ‘viewBox’ with the midpoint X value of the viewport.
Align the midpoint Y value of the element's ‘viewBox’ with the midpoint Y value of the viewport.
> - xMaxYMid - Force uniform scaling.
Align the <min-x>+<width> of the element's ‘viewBox’ with the maximum X value of the viewport.
Align the midpoint Y value of the element's ‘viewBox’ with the midpoint Y value of the viewport.
> - xMinYMax - Force uniform scaling.
Align the <min-x> of the element's ‘viewBox’ with the smallest X value of the viewport.
Align the <min-y>+<height> of the element's ‘viewBox’ with the maximum Y value of the viewport.
> - xMidYMax - Force uniform scaling.
Align the midpoint X value of the element's ‘viewBox’ with the midpoint X value of the viewport.
Align the <min-y>+<height> of the element's ‘viewBox’ with the maximum Y value of the viewport.
> - xMaxYMax - Force uniform scaling.
Align the <min-x>+<width> of the element's ‘viewBox’ with the maximum X value of the viewport.
Align the <min-y>+<height> of the element's ‘viewBox’ with the maximum Y value of the viewport.  
>
> The **\<meetOrSlice>** parameter is optional and, if provided, is separated from the <align> value by one or more spaces and then must be one of the following strings:
> - meet (the default) - Scale the graphic such that:
aspect ratio is preserved
the entire ‘viewBox’ is visible within the viewport
the ‘viewBox’ is scaled up as much as possible, while still meeting the other criteria
In this case, if the aspect ratio of the graphic does not match the viewport, some of the viewport will extend beyond the bounds of the ‘viewBox’ (i.e., the area into which the ‘viewBox’ will draw will be smaller than the viewport).
> - slice - Scale the graphic such that:
aspect ratio is preserved
the entire viewport is covered by the ‘viewBox’
the ‘viewBox’ is scaled down as much as possible, while still meeting the other criteria
In this case, if the aspect ratio of the ‘viewBox’ does not match the viewport, some of the ‘viewBox’ will extend beyond the bounds of the viewport (i.e., the area into which the ‘viewBox’ will draw is larger than the viewport).
> -- <cite>[SVG 1.1 (2nd Edition)][1]</cite>

[1]:http://www.w3.org/TR/SVG11/coords.html#PreserveAspectRatioAttribute
