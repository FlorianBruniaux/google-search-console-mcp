# Main README infographic provenance

Generated and reviewed on 2026-12-01 against public source [`d0d039fbe3fbbd21177cdcd338e26e00dabd7bd3`](https://github.com/FlorianBruniaux/google-search-console-mcp/tree/d0d039fbe3fbbd21177cdcd338e26e00dabd7bd3). The [fact inventory](prompts/search-console-overview.facts.md) links each claim to source and states its limits. The artwork describes source behavior, not a new live-provider validation or a PyPI release.

## Reproduce and inspect

- [Exact standalone prompt](prompts/search-console-overview.en.txt), SHA-256 `68e70018e9ccabebfc98bb0f4eb64220dc6bdc5345c8e83205df49b97323f594`.
- [Native response](gemini/native/search-console-overview.en.jpg), SHA-256 `5e1e18a937e40be128811ba07bb8f63de2029ce2c10d47f8d9e24d10239be531`.
- [README PNG](search-console-overview.png), SHA-256 `b2f9b0049c1434a156930f958098f71088556c42a167e0aa270608a68349a17a`.

One CLI invocation of `gemini-image`, requesting model `gemini-3-pro-image` with `--aspect 3:2`, returned one final image. No errors, rejected render or retry. The CLI does not expose a resolved backend version or usage/billing metadata. The provider received the standalone public brief only, without private account data or reference-image uploads.

The native response is JPEG, 1264 × 848 px. It was preserved byte-for-byte under its correct extension. The published PNG is a local `sips` format conversion at the same native dimensions, without resizing, cropping or padding. A separate 1000 px-wide preview was used for review and is not a second generated image. Requested aspect ratios and resolution classes do not override the measured output dimensions.

Visual direction: ivory `#F3F0E9`, graphite `#191B1D`, orange `#F97316`, paper cards, condensed headings, useful pencil drawings and orange brick markers. Only visual direction is reused from the approved DPR reference, with project-specific content.

## Review result

Accepted after opening the native response and the delivered PNG, then reviewing at 1000 px width. All 38 inventory strings, including technical labels and the source revision, were read against the brief. The four inter-card arrows follow scope, server analysis, returned evidence, interpretation and human review. No return loop or automatic write path is shown. Small arrows inside source/document pencil icons are illustrative, not additional workflow connections. Body copy and footer are legible, with no cropped text.

The overview preserves the distinction between observations and hypotheses, caller confirmation and server guards, API acceptance and indexation. The few-clicks example is illustrative. No tool count, private identity, credential, local path or unmeasured improvement appears in the new artwork. Local checks cover file types, native dimensions, hashes, relative references, publication scope and whitespace. They do not establish provider runtime behavior or ranking effects.

Existing 81/96-tool English diagrams, conceptual Gemini illustrations and tracked vector assets remain unchanged. No French workflow image exists in this source baseline. French site documentation and screenshots are retained without regeneration.

## Cost record

Exactly **1 Gemini request**, **1 successful final image**, **0 retries**, against a ceiling of 2 requests. Estimated image-output cost: **USD 0.134**, using the official Standard 1K/2K rate for the requested model, [verified in Google's pricing table](https://aistudio.google.com/docs/pricing#gemini-3-pro-image) on 2026-12-01. Incremental and cumulative image-output estimates for this project are both USD 0.134. Input tokens, text/thinking, taxes and any other charges are excluded. This is an estimate, not verified billing or a usage receipt.
