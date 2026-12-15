[**aseprite-converter**](../../index.md)

***

[aseprite-converter](../../modules.md) / [index](../index.md) / toSpritesheet

# Function: toSpritesheet()

> **toSpritesheet**(`bytes`, `filename`, `options?`): `Promise`\<[`Conversion`](../interfaces/Conversion.md)\>

Defined in: [convert.ts:45](https://github.com/DRincs-Productions/aseprite-converter/blob/f5aaa7da6da642096f36b4d953669aeaadf889b2/src/convert.ts#L45)

Converts the bytes of an Aseprite/LibreSprite (`.ase`, `.aseprite`) or Pixelorama (`.pxo`) file
into a PNG texture and a PixiJS spritesheet JSON.

## Parameters

### bytes

`Buffer`\<`ArrayBufferLike`\> \| `Uint8Array`\<`ArrayBufferLike`\>

File content.

### filename

`string`

File name, used to pick the format (`.pxo` is Pixelorama) and in messages.

### options?

[`ConvertOptions`](../interfaces/ConvertOptions.md) = `{}`

## Returns

`Promise`\<[`Conversion`](../interfaces/Conversion.md)\>
