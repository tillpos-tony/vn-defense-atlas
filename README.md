# vn-defense-atlas

English | [Tiếng Việt](README.vi.md)

3D models of Vietnamese defense industry products, for 3D printing and visual effects.

## Models

| Asset | Description |
|---|---|
| [HVSN](HVSN/) | Multipurpose anti-submarine frigate |
| [VSSL-01](VSSL-01/) | Cổ Loa rocket launcher truck, deployed and stowed |
| [VSS-01](VSS-01/) | Tia Chớp missile, carried by the VSSL-01 |
| [XTC-02](XTC-02/) | 4x4 amphibious armoured personnel carrier |
| [XTC-03](XTC-03/) | 8x8 amphibious armoured personnel carrier |

## Using the models

Each asset folder has a `preview.png` and two sets of files:

| Folder | Formats | Size | For |
|---|---|---|---|
| `print/` | STL, 3MF | Scaled, in millimetres | 3D printing |
| `vfx/` | GLB, USDZ | Full scale, in metres, with materials | Rendering, games, AR |

`HVSN` prints at 1:350. `VSSL-01`, `VSS-01`, `XTC-02` and `XTC-03` print at 1:35, so they fit together as a set.

**The print files are not print-ready.** They contain loose pieces and details too thin to print at scale.
Read "Print notes" in the asset's `SPEC.md` before slicing.

## Accuracy

The models show external appearance only. They are approximations built from public sources, not
engineering data. Each `SPEC.md` lists which values are published, measured from photos or estimated,
along with the sources and any conflicts between them.

## Contributing

Corrections and new Vietnamese defense products are welcome.

### Rules

- Use public sources only, and list them in `SPEC.md`.
- Do not commit third-party photos, or overlays of them.
- Edit the `.sculta` model, never the generated files.

### Folder layout

Each asset has one top-level folder, named by its designation.

```
<DESIGNATION>/
  <model>.sculta   model source, in metres; one or more
  SPEC.md          hand-written: published / measured / estimated values, with sources
  export.conf      optional, hand-written: export settings
  preview.png      generated: 4-view image of the primary model
  print/           generated: STL + 3MF per model
  vfx/             generated: GLB + USDZ per model
```

`export.conf` holds `KEY=VALUE` lines:

| Key | Meaning | Default |
|---|---|---|
| `SCALE` | Print scale, so `35` means 1:35 | `350` |
| `PRIMARY` | Model shown in `preview.png`, without `.sculta` | The only model; required if there are several |

### Steps

1. Create a branch, or fork the repo.
2. Add or edit the `.sculta` model and its `SPEC.md`.
3. Regenerate the outputs. This needs `bash`, `python3` and the `sculta` CLI (0.5.1):

   ```sh
   scripts/export.sh HVSN
   ```

4. For a new asset, add a row to the Models table in `README.md` and `README.vi.md`.
5. Commit the sources and outputs together, using [conventional commits](https://www.conventionalcommits.org/),
   for example `feat(hvsn): add HVSN frigate asset`.
6. Open a pull request.

By contributing, you agree to license your work under the terms below.

## License

- **Models, images and documentation:** [CC BY 4.0](LICENSE). You may use, change and sell them if you
  credit `dzungtr`, link to this repo and the license, and say whether you made changes.
- **Code in `scripts/`:** [MIT](scripts/LICENSE).
