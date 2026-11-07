[**@drincs/assetpack-plugin-aseprite**](../index.md)

***

[@drincs/assetpack-plugin-aseprite](../globals.md) / AsepritePluginOptions

# Interface: AsepritePluginOptions

Defined in: [index.ts:6](https://github.com/DRincs-Productions/assetpack-plugin-aseprite/blob/5ea352fb9fbf3f1da318d5f25db9a09a44b556fc/src/index.ts#L6)

## Properties

### layerPrefix?

> `optional` **layerPrefix?**: `string`

Defined in: [index.ts:8](https://github.com/DRincs-Productions/assetpack-plugin-aseprite/blob/5ea352fb9fbf3f1da318d5f25db9a09a44b556fc/src/index.ts#L8)

Include only raster layers whose names begin with this value.

***

### maxTextureSize?

> `optional` **maxTextureSize?**: `number`

Defined in: [index.ts:14](https://github.com/DRincs-Productions/assetpack-plugin-aseprite/blob/5ea352fb9fbf3f1da318d5f25db9a09a44b556fc/src/index.ts#L14)

Maximum width of the generated texture. Frames are laid out left to right and wrap to a new
row when the next frame would exceed this width.

#### Default

```ts
4096
```
