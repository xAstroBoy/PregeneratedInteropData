# PregeneratedInteropData

Pre-generated Il2CppInterop proxy ZIPs for [LemonLoader](https://github.com/xAstroBoy/LemonLoader) (AstroLoader).

LemonLoader generates Managed→Il2Cpp proxy assemblies on first launch. For games where on-device generation
is slow or unsupported, the loader downloads a ready-made set from here instead, keyed by the game's
`GameAssembly` SHA-512 hash: `<hash>.zip`. Each zip extracts to the game's MelonLoader folder
(`MelonLoader/Il2CppAssemblies/…`).

| Game | Package | Unity | Hash (truncated) |
|------|---------|-------|------------------|
| Batman: Arkham Shadow | `com.camouflaj.manta` | 2022.3.45 | `D66B7A86…096BCB5` |

These proxies carry the value-type field-offset fix (correct Vector3/Quaternion/Color), see
[xAstroBoy/Il2CppInterop@be7a570](https://github.com/xAstroBoy/Il2CppInterop/commit/be7a570).
