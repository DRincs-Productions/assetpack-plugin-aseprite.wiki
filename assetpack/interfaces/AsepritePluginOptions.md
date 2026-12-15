[**aseprite-converter**](../../index.md)

***

[aseprite-converter](../../modules.md) / [assetpack](../index.md) / AsepritePluginOptions

# Interface: AsepritePluginOptions

Defined in: [assetpack/index.ts:5](https://github.com/DRincs-Productions/aseprite-converter/blob/72e01ab4c6c3e804573ba9b648e1b16e978783a5/src/assetpack/index.ts#L5)

## Extends

- `Pick`\<[`ConvertOptions`](../../index/interfaces/ConvertOptions.md), `"layerPrefix"` \| `"maxTextureSize"`\>

## Properties

### layerPrefix?

> `optional` **layerPrefix?**: `string`

Defined in: [convert.ts:9](https://github.com/DRincs-Productions/aseprite-converter/blob/72e01ab4c6c3e804573ba9b648e1b16e978783a5/src/convert.ts#L9)

Include only pixel layers whose names begin with this value.

#### Inherited from

[`ConvertFileOptions`](../../index/interfaces/ConvertFileOptions.md).[`layerPrefix`](../../index/interfaces/ConvertFileOptions.md#layerprefix)

***

### maxTextureSize?

> `optional` **maxTextureSize?**: `number`

Defined in: [convert.ts:15](https://github.com/DRincs-Productions/aseprite-converter/blob/72e01ab4c6c3e804573ba9b648e1b16e978783a5/src/convert.ts#L15)

Maximum width of the generated texture. Frames are laid out left to right and wrap to a new
row when the next frame would exceed this width.

#### Default

```ts
4096
```

#### Inherited from

[`ConvertFileOptions`](../../index/interfaces/ConvertFileOptions.md).[`maxTextureSize`](../../index/interfaces/ConvertFileOptions.md#maxtexturesize)
