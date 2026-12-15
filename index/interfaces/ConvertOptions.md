[**aseprite-converter**](../../index.md)

***

[aseprite-converter](../../modules.md) / [index](../index.md) / ConvertOptions

# Interface: ConvertOptions

Defined in: [convert.ts:7](https://github.com/DRincs-Productions/aseprite-converter/blob/72e01ab4c6c3e804573ba9b648e1b16e978783a5/src/convert.ts#L7)

## Extended by

- [`ConvertFileOptions`](ConvertFileOptions.md)

## Properties

### layerPrefix?

> `optional` **layerPrefix?**: `string`

Defined in: [convert.ts:9](https://github.com/DRincs-Productions/aseprite-converter/blob/72e01ab4c6c3e804573ba9b648e1b16e978783a5/src/convert.ts#L9)

Include only pixel layers whose names begin with this value.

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

***

### name?

> `optional` **name?**: `string`

Defined in: [convert.ts:17](https://github.com/DRincs-Productions/aseprite-converter/blob/72e01ab4c6c3e804573ba9b648e1b16e978783a5/src/convert.ts#L17)

Base name of the output files and prefix of the frame names.

#### Default

```ts
the file name without extension
```
