[**aseprite-converter**](../../index.md)

***

[aseprite-converter](../../modules.md) / [index](../index.md) / convertFile

# Function: convertFile()

> **convertFile**(`path`, `options?`): `Promise`\<[`ConvertFileResult`](../interfaces/ConvertFileResult.md)\>

Defined in: [convert.ts:81](https://github.com/DRincs-Productions/aseprite-converter/blob/f5aaa7da6da642096f36b4d953669aeaadf889b2/src/convert.ts#L81)

Reads a file, converts it and writes `<name>.png` and `<name>.json` into `outDir`.

## Parameters

### path

`string`

### options?

[`ConvertFileOptions`](../interfaces/ConvertFileOptions.md) = `{}`

## Returns

`Promise`\<[`ConvertFileResult`](../interfaces/ConvertFileResult.md)\>
