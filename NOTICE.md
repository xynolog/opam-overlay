# Third-party archives

The `archives` release of this repository holds unmodified copies of these
upstream source archives. Each is under the licenses of the packages it
serves, which the archive itself carries; the license of this repository
covers none of them. An asset is named by the strongest checksum that the
packages' opam files state for it, which dune checks on every fetch. The
opam files under `packages/` are the pinned opam repositories' (CC0-1.0),
each with only its url's src rewritten. xynolog/build-tools'
`ocaml/opam-overlay.py` writes this file.

| Asset | Upstream | Package: license |
|---|---|---|
| `sha256-865692630c07c3ab87c66cdfc2734c0fdfc9c34a57f8e89ffec7c7d15e7a70fa.tbz` | https://erratique.ch/software/astring/releases/astring-0.8.5.tbz | astring.0.8.5: ISC |
| `sha512-77416442448462fb316b9b64ec213038153e82c6de030d511838a15bb13b80700598c1bcfae1c90ef766d4f42c9bf5dcf231eeff23709558246d7946962858cc.tbz` | https://erratique.ch/software/bos/releases/bos-0.3.0.tbz | bos.0.3.0: ISC |
| `sha512-6cc3c116d748d3f97f9a0b2f06ee645df9c09d2042b73d8f8114a5cb030ce99a2149acda6cc0886e0a3f7776152b50f49337fdf5603a387acb2b6a85b8c5bccf.tbz` | https://erratique.ch/software/cmdliner/releases/cmdliner-2.1.2.tbz | cmdliner.2.1.2: ISC |
| `sha512-ff47c6a6de992e718e1eae1364dd7c4cc4297cec4f6575d675dee0f4a80b79f413235df9467ecd29be2b6884c43b4410b129f5f2d0bc9919022a19901e0f3028.tar.gz` | https://gitlab.inria.fr/fpottier/fix/-/archive/20261126/archive.tar.gz | fix.20261126: LGPL-2.0-only WITH OCaml-LGPL-linking-exception |
| `sha512-3f40155fc6a7315202e410585964307d63416c8001fd243667ed9d8d1a02b67deecacb25e9c2feb409c537bbdfb7817d91168de4ddd643532ff51d6c1c696a4a.tbz` | https://erratique.ch/software/fmt/releases/fmt-0.11.0.tbz | fmt.0.11.0: ISC |
| `sha256-12b08ff192d037d9b6d69e9ca19d1d385184f20b3237c27231e437ac81ace70f.tbz` | https://erratique.ch/software/fpath/releases/fpath-0.7.3.tbz | fpath.0.7.3: ISC |
| `sha256-6a00db1b12b6f55e1b2419f206fdfbaa669e14b51c78f8ac3cffa0a58897be83.tbz` | http://erratique.ch/software/hmap/releases/hmap-0.8.1.tbz | hmap.0.8.1: ISC |
| `sha512-122b7a77bd07aee1e0cb8e07e82b195a12528cf015e72fa0dd5afaae26ce04bad9b29f32a6d3bd3547fe522b8a036608785e8adb900e31580a0d555719bbb7e7.tbz` | https://erratique.ch/software/logs/releases/logs-0.10.0.tbz | logs.0.10.0: ISC |
| `sha512-aafad186f328ae8dd4cc69af0f30c1a0b208cf5148a7a94c150099be03838503c5ec12918de26cd7f794b5a72f114bc1bae8d81058bd0ea10372a3b06818687e.tar.gz` | https://gitlab.inria.fr/fpottier/menhir/-/archive/20260209/archive.tar.gz | menhir.20260209: GPL-2.0-only<br>menhirCST.20260209: LGPL-2.0-only WITH OCaml-LGPL-linking-exception<br>menhirGLR.20260209: LGPL-2.0-only WITH OCaml-LGPL-linking-exception<br>menhirLib.20260209: LGPL-2.0-only WITH OCaml-LGPL-linking-exception<br>menhirSdk.20260209: LGPL-2.0-only WITH OCaml-LGPL-linking-exception |
| `sha512-c7d0ef764c3cc803b9c06216601057d5092b624ee313780df70f6a0a462f12671986af69c90e811038419cae4648c62acbef71398ceb8d0d3c9dcda6ff0fab80.tbz` | https://erratique.ch/software/mtime/releases/mtime-2.2.0.tbz | mtime.2.2.0: ISC |
| `sha512-b0c3240dd9e777a5e60b5269eb2e312fc644d29ef55e257d2f2538c03bf62274173ed36e13858c44d2dbee8fe375c9c483e705706e4aa5b3b5c4609ca6324a5c.tbz` | https://erratique.ch/software/ptime/releases/ptime-1.2.0.tbz | ptime.1.2.0: ISC |
| `sha512-f1bb631c986996388e9686d49d5ae4d8aaf14034f6865c62a88fb58c48ce19ad2eb785327d69ca27c032f835984e0bd2efd969b415438628a31f3e84ec4551d3.tbz` | https://erratique.ch/software/rresult/releases/rresult-0.7.0.tbz | rresult.0.7.0: ISC |
| `sha512-c36c549a362ddf5b7fe3f6ff91c79b7ab531c43633bb9737576370bcbd69db7e1625d247c278a869b503d45a175e9753231ccf595e5bfa4e3b7e2602ac3d3b42.tbz` | https://erratique.ch/software/topkg/releases/topkg-1.1.1.tbz | topkg.1.1.1: ISC |
| `sha512-89047b5586244c6636e8ebef64c911cb830bfe4e3cb62a344a1938a934ef51fdde75418785dc46da6e9a8d0eec1bdd22d508b6c4a4b29f6a48a220c8f718ad9f.tbz` | https://erratique.ch/software/uucp/releases/uucp-18.0.0.tbz | uucp.18.0.0: ISC |
| `sha512-ff7f8d2548e6fe887813d98dae8240236d9881354200bdcf6c8186a958bf9d95ccdc2a19ae31f1dffdf266adaabdc444ba7727c1e50c8a3f1f339b99427f92f1.tbz` | https://erratique.ch/software/uuseg/releases/uuseg-18.0.0.tbz | uuseg.18.0.0: ISC |
| `sha512-e35f408bc971cd8da3077e6c3321e0d8f4eb569898e0e219fde62dae78fbd0a0095cb7f036287656f6a1b346584f7b9f0c6dec0a5a092180da36e43247027598.tbz` | https://erratique.ch/software/uutf/releases/uutf-1.0.4.tbz | uutf.1.0.4: ISC |
