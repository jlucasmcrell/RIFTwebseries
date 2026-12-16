# RIFT web series

Start with the **[Unified Production Bible v10.8](docs/canon/RIFT_Production_Bible_v10_7.md)** for story continuity. The source filename ends in `v10_7`. Its title and revision notes identify the June 28, 2026 edition as v10.8.

## Find a character or story

| Looking for | Where to start |
| --- | --- |
| How the team meets | [First-contact flash](docs/canon/RIFT_Production_Bible_v10_7.md#version-108-june-10-2026----flash-origin-branch--zara-heterochromia) and [Season One scene cards](docs/scene-cards/season-one.md) |
| Zara Chen, Alana Ferretti and Clara Voss | [Core team profiles](docs/canon/RIFT_Production_Bible_v10_7.md#6-the-core-team) and [voice directions](docs/scene-cards/voices.md) |
| Entities, limitations and behavior | [Villains](docs/canon/RIFT_Production_Bible_v10_7.md#8-the-villains) and [fairy tale entities](docs/canon/RIFT_Production_Bible_v10_7.md#8b-season-2-expansion----fairy-tale-entities-locations-and-mythology) |
| Story arcs | [Five-season outline](docs/canon/RIFT_Production_Bible_v10_7.md#11-story-structure----all-five-seasons) and [character arcs](docs/canon/RIFT_Production_Bible_v10_7.md#12-character-arcs----full-series) |

The flash-discovery story is the primary Season One origin. The Bible allows alternate versions of how the team meets. In the post-flash continuity Zara has a violet left eye and an ice-blue right eye. Alana's drawings anticipate events. Clara works with wards and thresholds. Some older prompts differ on ages, accents and origins. For Clara's age, the core profile and Season One opening cards agree on 17 despite an older appearance block in section 19.

## Scene cards

These are writing and staging notes extracted from Prompt Studio. Each collection preserves the source order, scene IDs, actions, dialogue and sound cues.

| Collection | Cards |
| --- | ---: |
| [Opening sequence](docs/scene-cards/titles.md) | 11 |
| [Season One](docs/scene-cards/season-one.md) | 40 |
| [Vignettes I](docs/scene-cards/vignettes-1.md) | 32 |
| [Vignettes II](docs/scene-cards/vignettes-2.md) | 32 |
| [Extended takes](docs/scene-cards/extended.md) | 2 |

## Production guides

- [Prompting doctrine v8.0](docs/production/RIFT_PROMPTING_DOCTRINE_v8_0.md)
- [Camcorder doctrine](docs/production/RIFT_CAMCORDER_DOCTRINE_v1.md)
- [Realism addendum](docs/production/RIFT_REALISM_PROMPTING_ADDENDUM_v1_0.md)
- [JoyEcho multishot guide](docs/production/RIFT_JOYECHO_MULTISHOT_DOCTRINE_v1_0.md)
- [RIFT H3 prompt specification](docs/production/H3_NATIVE_PROMPT_SPEC_v1.md) and MiniMax's [base](https://huggingface.co/MiniMaxAI/MiniMax-H3/blob/main/docs/VIDEO_PROMPT_WRITING_GUIDE_base_en.md) and [reference](https://huggingface.co/MiniMaxAI/MiniMax-H3/blob/main/docs/VIDEO_PROMPT_WRITING_GUIDE_ref_en.md) guides

## Prompt collections

The [full document index](LIBRARY.md) lists each prompt pack and archived draft. Image and video prompts are stored separately.

- [Flash-origin image and video prompts](prompts/flash-origin)
- [Fairy tales, large-scale anomalies, random encounters and Zara in the bunker](prompts/anthologies)
- [Opening sequence H3 prompts](prompts/h3/_rift_intro_h3_v2_validation.txt)
- [Ten short scenes](prompts/h3/RIFT%20-%20MiniMax%20H3.md) and [10-second queue](prompts/h3/RIFT-piH3-queue.txt)
- [Zara, Alana and Clara · ten 30-second scenes](prompts/h3/RIFT-Zara-Alana-Clara-30s.txt)

The two pi-H3 queues contain draft scenes. Each entry has a positive line, a negative line and a `--` separator. The local RIFT reader sends the positive field to MiniMax H3. Set duration separately in the workflow. The [H3 specification](docs/production/H3_NATIVE_PROMPT_SPEC_v1.md) recommends chaining shorter generations for longer scenes. The 30-second drafts are written as full scenes for the local queue.

## Archive

[Production Bible v4.2](archive/canon/RIFT_Production_Bible_v4.2.txt) and the [early prompt packs](archive/prompt-packs) document earlier versions of the series. [Production notes](archive/production) include the historical pipeline handoff and local workflow prompt text.

Four alternative LTX libraries are already on repository branches. Their [master prompts](https://github.com/jlucasmcrell/RIFTwebseries/pull/1), [library draft](https://github.com/jlucasmcrell/RIFTwebseries/pull/2), [expanded draft](https://github.com/jlucasmcrell/RIFTwebseries/pull/3) and [six-file collection](https://github.com/jlucasmcrell/RIFTwebseries/pull/4) remain separate for comparison.
