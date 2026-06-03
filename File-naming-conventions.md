Our file naming convention differs between file formats due to different file naming conventions between Firefox desktop and mobile codebase.

Navigate to ["Sizing scale"](https://github.com/FirefoxUX/acorn-icons/wiki/Sizing-scale) to learn more about our sizing scale.

## Desktop
This is the format of desktop icon names:
`[name]-size.svg` (e.g. `update-circle-24.svg`)

### Duotone icons
Some icons need two regions that the Firefox chrome can color independently (for example, a filled disc plus a contrasting glyph on top, or a badge with a background-colored stroke). These carry an extra `-duotone` segment immediately before the size:
`[name]-duotone-size.svg` (e.g. `add-circle-fill-duotone-16.svg`)

A `-duotone-*.svg` must be authored with the two channels on individual child elements:
- one or more children with `fill="context-fill"`
- one or more children with `fill="context-stroke"`
- the root `<svg>` carries `fill-opacity="context-fill-opacity"` but no `fill`

Standard (single-channel) icons keep the same name without `-duotone` and have their root fill set automatically by the pipeline — there is no need to author the channels by hand.

## Mobile
### Android
This is the format of Android icon names:
`ic_[name]_size.xml` (e.g. `ic_update_circle_24.xml`)

### iOS
This is the format of iOS icon names:
`[name]Size.pdf` (e.g. `updateCircleLarge.pdf`)
