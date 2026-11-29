# Sprite atlases: provenance

The two atlas PNGs here are the owner-approved Studio exports, promoted into the official game specifications on
2026-11-29. Each file is byte-identical to the PNG embedded, base64, in `game.atlas.png` of its game's
`monstera.spec.json`, which is the source of truth for the generated apps (`tools/monstera/tests/test_sprites.py` checks
this). The bytes were decoded from the approved spec, not re-encoded or recompressed. The artwork is AI-generated media
(see "Original sprite sheets").

| File | Dimensions | Grid | Bytes | SHA-256 | Embedded in (spec SHA-256) |
|---|---|---|---|---|---|
| `pumpkin-blaster-atlas.png` | 512 × 512, 8-bit RGBA | 4 × 4 cells of 128 × 128 | 186,228 | `36cc98b99a45dc24a701703a6dadff769dfbe67317b5b8a3a13e70a179c6028b` | `apps/pumpkin-blaster/monstera.spec.json` (`54148c564650de89cfaa255a7a80a34136d753b72dcb1740cc94e5ceb6f69530`) |
| `trick-or-treat-rush-atlas.png` | 512 × 512, 8-bit RGBA | 4 × 4 cells of 128 × 128 | 185,862 | `bab1bdcb28279396d0bfe9a79b3de2ab95cd9b28faf08e6aeb85742b96246dd7` | `apps/trick-or-treat-rush/monstera.spec.json` (`145eccfb5a18356f6635ca681122883a79915db6791016838a5b4f947d6e4ebd`) |

## Chain of custody

| Step | Pumpkin Blaster | Trick or Treat Rush |
|---|---|---|
| 1. Original sprite sheet (1254 × 1254 RGBA, 4 × 4) | `Pumpkin blaster Arcade Sprite Sheet.png`, `d489c74326c934fc367524d1a2f4a6acc5483c7c2086c68e1a19ab8ae730b89d` | `Trick-or-Treat Rush Sprite Sheet.png`, `34c63308fe856df3c0634d2a74f3188c55c0600847f3a74a77b72d4e8f78eeb2` |
| 2. Alpha cleanup and resample to 1024 × 1024 (256 × 256 cells) | `pumpkin-blaster-sprite-sheet.png`, `baa7614c42e09baadb0f26452abc7069b398cf8e2eff8b2ca110b548779b60e5` | `trick-or-treat-rush-sprite-sheet.png`, `0a423501eabe863933a82cb10b4efdd8777b7df64133f81a6722ed1f59f03c27` |
| 3. MONSTERA Studio atlas authoring (4 × 4 slice, 128 × 128, `fit: contain`, bilinear) and export | `exports/pumpkin-blaster/atlas.png` (`36cc98b9…`) and `monstera.spec.json` | `exports/trick-or-treat-rush/atlas.png` (`bab1bdcb…`) and `monstera.spec.json` |
| 4. Atlas embedded in the canonical game spec | `apps/pumpkin-blaster/monstera.spec.json` `game.atlas.png` | `apps/trick-or-treat-rush/monstera.spec.json` `game.atlas.png` |
| 5. Generated native assets (same bytes, written by `monstera generate`) | `android/app/src/main/assets/monstera-atlas.png`, `ios/Sources/PumpkinBlaster/Resources/monstera-atlas.png` | `android/app/src/main/assets/monstera-atlas.png`, `ios/Sources/TrickOrTreatRush/Resources/monstera-atlas.png` |

The originals and every intermediate file are kept outside the repository under the owner's `apps/Image assets/`
directory, with the reports `ASSET-AUDIT.md`, `processed/ASSET-REPAIR-REPORT.md`, `processed/STUDIO-IMPORT-REPORT.md`
and `processed/EXPORT-AUDIT.md`. In Studio the sheets were imported with the label `user-owned` / `proprietary-owned`;
that label is not evidence of authorship or rights. The C2PA record below covers the original sheets (step 1) only; the
later steps are documented by the reports and hashes above, not by C2PA.

## Original sprite sheets: C2PA content credentials

Each original sheet carries one `caBX` chunk of 23,654 bytes holding one C2PA manifest. Read and validated on 2026-11-29
with the Content Authenticity Initiative's `c2pa-python` 0.39.0 (c2pa-rs SDK 0.92.0) against the official C2PA trust list
(`c2pa-org/conformance-public`, `trust-list/C2PA-TRUST-LIST.pem`, SHA-256
`62673a9e68e30f953eda65b4171e980ee111e1f12385989b1230fdfe787bfae8`). Validation ran on copies; the original files'
SHA-256 values above were unchanged afterwards.

| Field (signed claim unless noted) | Pumpkin Blaster | Trick or Treat Rush |
|---|---|---|
| Generation system | ChatGPT, model/version `gpt-image` (`c2pa.created` software agent) | same |
| C2PA claim generator | OpenAI Media Service API (c2pa-rs 0.79.2, C2PA spec 2.2.0) | same |
| Digital source type | AI-generated media (IPTC `trainedAlgorithmicMedia`) | same |
| Generation timestamp (UTC, `c2pa.created`) | `2026-11-26T11:01:50.360826208Z` | `2026-11-26T11:02:51.256502510Z` |
| Other recorded actions | `c2pa.converted`, `c2pa.watermarked.unbound` | same |
| Manifest | `urn:c2pa:b1610d01-7aef-4dd8-9c2d-7d3230d2104a` | `urn:c2pa:cae3c3fd-5ec6-48c9-bfa4-bd661cf888d2` |
| Signing certificate | CN `OpenAI Media Service`, issuer `OpenAI OpCo, LLC`, chaining to SSL.com C2PA RSA Root CA 2025 | same certificate |
| Validation state | **Trusted** | **Trusted** |
| Claim signature | PS256, valid, inside the certificate's validity | same |
| Image data hash / assertion hashes | match / all match (actions, hash.data, icon) | same |
| Certificate revocation (OCSP) | not revoked | not revoked |
| Timestamp | message digest matches; the OpenAI TSA certificate is not on the trust list (informational) | same |

**Creator attribution.** No individual creator or account identity is identified in the signed C2PA claim. OpenAI's
service signed the claim as the generating system; it is not recorded, and must not be described, as the human creator.
Individual creator: **unknown**.

**Ingredients.** No ingredient assertions are present in either manifest. The manifests set `allActionsIncluded: false`,
so this does not prove that no external input (for example a prompt image or reference) was used. Inputs: **unknown**.

**Rights basis.** No license or rights assertion is embedded in either C2PA manifest. Assuming the sheets were generated
through the owner's ChatGPT account under the OpenAI Terms of Use effective January 1, 2026
(https://openai.com/policies/terms-of-use/), those Terms provide that, as between the user and OpenAI and to the extent
permitted by applicable law, the user owns the Output, and OpenAI assigns to the user all its right, title and interest,
if any, in and to Output. This is a terms-based output ownership basis, not a third-party license, and not a guarantee
that the artwork is protected by copyright. The same page states that residents of the EEA, Switzerland or the UK, and
business or API use, are governed by other terms; the assumption above holds only for an individual account under these
Terms. Which account generated the sheets: **unknown** (not in the C2PA claim). License name: **none**. Copyright
registration: **none known**.

## Placeholder art (superseded)

Before promotion both games used original 16 × 16 pixel art drawn as text grids in `make_atlases.py` (MIT, same as the
repository, 2026-11-23). That script is kept, but it refuses to run while any target holds art it did not draw, so it
cannot replace the approved artwork by accident.
