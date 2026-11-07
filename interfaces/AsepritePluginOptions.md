[**@drincs/assetpack-plugin-aseprite**](../index.md)

***

[@drincs/assetpack-plugin-aseprite](../globals.md) / AsepritePluginOptions

# Interface: AsepritePluginOptions

Defined in: [index.ts:8](https://github.com/DRincs-Productions/assetpack-plugin-aseprite/blob/f4b46cedee5f7f12c53acbe0e8c4a471ad7ff25c/src/index.ts#L8)

## Properties

### layerPrefix?

> `optional` **layerPrefix?**: `string`

Defined in: [index.ts:10](https://github.com/DRincs-Productions/assetpack-plugin-aseprite/blob/f4b46cedee5f7f12c53acbe0e8c4a471ad7ff25c/src/index.ts#L10)

Include only raster layers whose names begin with this value.

***

### maxTextureSize?

> `optional` **maxTextureSize?**: `number`

Defined in: [index.ts:16](https://github.com/DRincs-Productions/assetpack-plugin-aseprite/blob/f4b46cedee5f7f12c53acbe0e8c4a471ad7ff25c/src/index.ts#L16)

Maximum width of the generated texture. Frames are laid out left to right and wrap to a new
row when the next frame would exceed this width.

#### Default

```ts
4096
```
