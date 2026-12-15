[**aseprite-converter**](../../index.md)

***

[aseprite-converter](../../modules.md) / [index](../index.md) / convertFile

# Function: convertFile()

> **convertFile**(`path`, `options?`): `Promise`\<[`ConvertFileResult`](../interfaces/ConvertFileResult.md)\>

Defined in: [convert.ts:81](https://github.com/DRincs-Productions/aseprite-converter/blob/72e01ab4c6c3e804573ba9b648e1b16e978783a5/src/convert.ts#L81)

Reads a file, converts it and writes `<name>.png` and `<name>.json` into `outDir`.

## Parameters

### path

`string`

### options?

[`ConvertFileOptions`](../interfaces/ConvertFileOptions.md) = `{}`

## Returns

`Promise`\<[`ConvertFileResult`](../interfaces/ConvertFileResult.md)\>
