# MouseLane visual identity

<img src="MouseLane.svg" width="380" alt="MouseLane logo">

Two teal paths represent the two Macs. They meet at a single white pointer. The MouseLane wordmark uses vector outlines so it looks the same without a custom font.

| Asset | Files | Where to use it |
| --- | --- | --- |
| Primary logo | [SVG](MouseLane.svg) | README and documentation. The lettering adapts to light and dark themes. |
| Square icon | [Transparent PNG](MouseLane.png) | Source for the macOS icon and high-resolution previews. |
| macOS icon | [MouseLane.icns](../../Resources/MouseLane.icns) | Finder, the app, and distribution packages. |
| Connected menu bar icon | [SVG](ConnectedTemplate.svg) · [1×](../../Resources/MenuBar/ConnectedTemplate.png) · [2×](../../Resources/MenuBar/ConnectedTemplate@2x.png) | A solid pointer with two continuous paths. Use after both Macs approve the session. |
| Disconnected menu bar icon | [SVG](DisconnectedTemplate.svg) · [1×](../../Resources/MenuBar/DisconnectedTemplate.png) · [2×](../../Resources/MenuBar/DisconnectedTemplate@2x.png) | An outlined pointer with two broken paths. Also use while choosing a Mac. |
| Mac placement | [SVG](Placement.svg) | Shows which edge the pointer crosses. |

## Sizes and integration

<img src="MouseLane.png" width="128" alt="MouseLane app icon"> <img src="MouseLane.png" width="64" alt=""> <img src="MouseLane.png" width="32" alt=""> <img src="MouseLane.png" width="16" alt="">

- The app icon includes 16, 32, 128, 256, and 512 pt sizes at 1× and 2×. Place `MouseLane.icns` in `Contents/Resources/` and set `CFBundleIconFile` to `MouseLane.icns`. See [Apple’s icon set format](https://developer.apple.com/library/archive/documentation/Xcode/Reference/xcode_ref-Asset_Catalog_Format/IconSetType.html).
- Copy all four menu bar PNGs to `Contents/Resources/`. Load each image by its base name at 18 pt and set [`NSImage.isTemplate`](https://developer.apple.com/documentation/appkit/nsimage/istemplate) so macOS controls the color. Provide status text for VoiceOver and the menu.
- Load both images once at launch. Change the icon only when the connection state changes. Pointer movement should never redraw the menu bar.
- Bundle only the ICNS and menu bar PNGs. Keep the source artwork, README logo, and diagrams in the documentation.

## Check the assets

From the repository root on macOS, run `iconutil --convert iconset --output /tmp/MouseLane.iconset Resources/MouseLane.icns` to inspect the ten icon representations. Each pair of menu bar PNGs should measure 18 × 18 and 36 × 36 pixels with transparent backgrounds. Check that the two states are easy to tell apart in light and dark mode on Retina and non-Retina displays.
