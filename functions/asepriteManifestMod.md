[**@drincs/assetpack-plugin-aseprite**](../index.md)

***

[@drincs/assetpack-plugin-aseprite](../globals.md) / asepriteManifestMod

# Function: asepriteManifestMod()

> **asepriteManifestMod**(`options?`): `AssetPipe`

Defined in: [manifest.ts:27](https://github.com/DRincs-Productions/assetpack-plugin-aseprite/blob/f4b46cedee5f7f12c53acbe0e8c4a471ad7ff25c/src/manifest.ts#L27)

Adds aliases without the `.aseprite`/`.ase` extension to the manifest written by `pixiManifest`.
AssetPack's `trimExtensions` skips extensions longer than six characters, so
`walk.aseprite` would otherwise only be reachable as `walk.aseprite`.

Add it after `pixiPipes` (or `pixiManifest`) with the same manifest `output`.
An alias is not added when another manifest entry already uses it.

## Parameters

### options?

[`AsepriteManifestModOptions`](../interfaces/AsepriteManifestModOptions.md) = `{}`

## Returns

`AssetPipe`
