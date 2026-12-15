[**aseprite-converter**](../../index.md)

***

[aseprite-converter](../../modules.md) / [index](../index.md) / ConvertFileOptions

# Interface: ConvertFileOptions

Defined in: [convert.ts:66](https://github.com/DRincs-Productions/aseprite-converter/blob/72e01ab4c6c3e804573ba9b648e1b16e978783a5/src/convert.ts#L66)

## Extends

- [`ConvertOptions`](ConvertOptions.md)

## Properties

### indent?

> `optional` **indent?**: `number`

Defined in: [convert.ts:70](https://github.com/DRincs-Productions/aseprite-converter/blob/72e01ab4c6c3e804573ba9b648e1b16e978783a5/src/convert.ts#L70)

Spaces used to indent the written JSON.

#### Default

```ts
2
```

***

### layerPrefix?

> `optional` **layerPrefix?**: `string`

Defined in: [convert.ts:9](https://github.com/DRincs-Productions/aseprite-converter/blob/72e01ab4c6c3e804573ba9b648e1b16e978783a5/src/convert.ts#L9)

Include only pixel layers whose names begin with this value.

#### Inherited from

[`ConvertOptions`](ConvertOptions.md).[`layerPrefix`](ConvertOptions.md#layerprefix)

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

[`ConvertOptions`](ConvertOptions.md).[`maxTextureSize`](ConvertOptions.md#maxtexturesize)

***

### name?

> `optional` **name?**: `string`

Defined in: [convert.ts:17](https://github.com/DRincs-Productions/aseprite-converter/blob/72e01ab4c6c3e804573ba9b648e1b16e978783a5/src/convert.ts#L17)

Base name of the output files and prefix of the frame names.

#### Default

```ts
the file name without extension
```

#### Inherited from

[`ConvertOptions`](ConvertOptions.md).[`name`](ConvertOptions.md#name)

***

### outDir?

> `optional` **outDir?**: `string`

Defined in: [convert.ts:68](https://github.com/DRincs-Productions/aseprite-converter/blob/72e01ab4c6c3e804573ba9b648e1b16e978783a5/src/convert.ts#L68)

Folder the files are written to.

#### Default

```ts
the input's folder
```
