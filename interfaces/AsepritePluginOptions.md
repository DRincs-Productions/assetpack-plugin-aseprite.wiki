[**@drincs/assetpack-plugin-aseprite**](../index.md)

***

[@drincs/assetpack-plugin-aseprite](../globals.md) / AsepritePluginOptions

# Interface: AsepritePluginOptions

Defined in: [index.ts:7](https://github.com/DRincs-Productions/assetpack-plugin-aseprite/blob/a90c3c7a2711474beb538f18dc03cade507fb656/src/index.ts#L7)

## Properties

### layerPrefix?

> `optional` **layerPrefix?**: `string`

Defined in: [index.ts:9](https://github.com/DRincs-Productions/assetpack-plugin-aseprite/blob/a90c3c7a2711474beb538f18dc03cade507fb656/src/index.ts#L9)

Include only pixel layers whose names begin with this value.

***

### maxTextureSize?

> `optional` **maxTextureSize?**: `number`

Defined in: [index.ts:15](https://github.com/DRincs-Productions/assetpack-plugin-aseprite/blob/a90c3c7a2711474beb538f18dc03cade507fb656/src/index.ts#L15)

Maximum width of the generated texture. Frames are laid out left to right and wrap to a new
row when the next frame would exceed this width.

#### Default

```ts
4096
```
