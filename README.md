# Full Keyboard models

Full Keyboard for Steam Frame includes both Chinese language packs at build time. Chinese conversion works offline on the headset.

| Language | Input | Release asset | Details |
|---|---|---|---|
| Simplified Chinese | Toneless Pinyin | `zh-cn-30m.v1.q8_0.tar.gz` | [Model card](models/zh-cn-30m.v1/MODEL_CARD.md) · [Manifest](models/zh-cn-30m.v1/model.json) |
| Traditional Chinese (Taiwan) | Zhuyin | `zh-tw-30m.v1.q8_0.tar.gz` | [Model card](models/zh-tw-30m.v1/MODEL_CARD.md) · [Manifest](models/zh-tw-30m.v1/model.json) |

## Inside a pack

| File | Purpose |
|---|---|
| `*.gguf` | The single Q8_0 model that scores candidate conversions. |
| `vocab.json` | Maps characters to the token IDs the model uses. |
| `reading-table.tsv` or `reading-table.txt` | Maps Pinyin to candidate characters, or Zhuyin to characters and scored phrases. |
| `pronunciation.json` (Simplified only) | Default and alternate readings and the phrase dictionary used to rank polyphonic characters. |
| `settings.json` | Architecture, search width and ranking settings for the decoder. |
| `model.json` | Identifies the language and files and records their SHA-256 hashes. |
| `MODEL_CARD.md` | Intended use and evaluation. |
| `LICENSE`, `reading-table-LICENSE.txt`, `notices/` | Model use terms and third-party licenses. See [third-party attributions](notices/ATTRIBUTIONS.md) for credits by language pack. |

Place both downloaded tarballs beside `SHA256SUMS` from the same release and run `sha256sum -c SHA256SUMS` before extracting them.

The [model license](LICENSE) allows official use, development and testing for contributions to [Full Keyboard](https://github.com/TaiKeid/steam-frame-full-keyboard), and personal use in a private, undistributed fork. Contributors may share source-only forks and pull requests. Only official release channels may distribute the weights; contributors and private fork users must keep their model-enabled builds private. Creating, using, or distributing derivative models is prohibited, including distillation from suggestions, rankings, or scores, even for private use. The keyboard source and third-party data keep their own licenses.
