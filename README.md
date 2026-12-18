# Qwen4-35B-A3B-Uncensored v6 (AD-IQ2_XXS) Multi-Part Mirror

Multi-part GitHub Release mirror (`< 2 GiB` per asset) of `AtomicChat/Qwen4-35B-A3B-Uncensored-GGUF` (`v6` `AD-IQ2_XXS` + `Repair LoRA`).

## Reassemble after downloading release assets

```bash
cat Qwen4-35B-A3B-Uncensored-AD-IQ2_XXS-00001-of-00002.gguf.part* > Qwen4-35B-A3B-Uncensored-AD-IQ2_XXS-00001-of-00002.gguf
cat Qwen4-35B-A3B-Uncensored-AD-IQ2_XXS-00002-of-00002.gguf.part* > Qwen4-35B-A3B-Uncensored-AD-IQ2_XXS-00002-of-00002.gguf
shasum -a 256 -c *.sha256
```
