[**aseprite-converter**](../../index.md)

***

[aseprite-converter](../../modules.md) / [assetpack](../index.md) / aseprite

# Function: aseprite()

> **aseprite**(`options?`): `AssetPipe`

Defined in: [assetpack/index.ts:17](https://github.com/DRincs-Productions/aseprite-converter/blob/72e01ab4c6c3e804573ba9b648e1b16e978783a5/src/assetpack/index.ts#L17)

Converts Aseprite/LibreSprite (`.ase`, `.aseprite`) and Pixelorama (`.pxo`) files into a PNG
texture and a PixiJS spritesheet JSON while AssetPack builds the project.

## Parameters

### options?

[`AsepritePluginOptions`](../interfaces/AsepritePluginOptions.md) = `{}`

## Returns

`AssetPipe`

## Example

```ts
import { aseprite } from "aseprite-converter/assetpack";
export default { entry: "./raw", output: "./public", pipes: [aseprite(), ...pixiPipes()] };
```
