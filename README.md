# identiretoque-modelos

Cópias de arquivos de modelos de terceiros, publicadas sem alteração para que o download seja estável.
Não contém código.

## BiRefNet-portrait (release `birefnet-portrait-v1`)

- **Arquivo:** `BiRefNet-portrait-epoch_150.onnx` (972.666.916 bytes)
- **SHA-256:** `1ba1c8ff5a7bbfadc8d8d13fb11d7be793f91f23d9d466549e37a854f6668f99`
- **Origem:** release `v1` do repositório oficial do autor,
  <https://github.com/ZhengPeng7/BiRefNet/releases/tag/v1>
- **Autor:** Peng Zheng et al., "Bilateral Reference for High-Resolution Dichotomous Image Segmentation"
  (CAAI Artificial Intelligence Research, 2024). Repositório: <https://github.com/ZhengPeng7/BiRefNet>
- **Licença:** MIT, a do repositório original. O texto está em [LICENSE](LICENSE), com o copyright do autor.

O arquivo é idêntico ao original: confira pelo SHA-256 acima.

## Remover objeto (release `remover-objeto-v1`)

- **Arquivo:** `lama_fp32.onnx` (208.044.816 bytes)
- **SHA-256:** `1faef5301d78db7dda502fe59966957ec4b79dd64e16f03ed96913c7a4eb68d6`
- **Origem:** conversão para ONNX publicada por Carve, revisão `c3c0c9e468934d62e79c329e35d82dd09ff8c444` de
  <https://huggingface.co/Carve/LaMa-ONNX>
- **Autor do modelo:** Roman Suvorov et al. (Samsung Research), "Resolution-robust Large Mask Inpainting with
  Fourier Convolutions" (WACV 2022). Repositório: <https://github.com/advimman/lama>
- **Licença:** Apache License 2.0, a do repositório original e a da conversão. O texto está em
  [LICENSE-APACHE-2.0](LICENSE-APACHE-2.0).

O arquivo é idêntico ao original: confira pelo SHA-256 acima.

## Seleção do objeto (release `selecao-v1`)

- **Arquivos:**
  - `selecao-foto.onnx` (134.429.092 bytes), SHA-256 `276054aed484eca872f3a6c7b705abf554033de6d5d3e13c1b3b8f84e1866584`
  - `selecao-objeto.onnx` (21.162.352 bytes), SHA-256 `63584aef6183aa030df71fcef826fab3a55ab32853c3c075cf3d7cda6d6ca106`
- **Origem:** SAM 2.1 Hiera Tiny convertido para ONNX por onnx-community, revisão
  `b9034919d2d898944252ac8984061e0efa48ed21` de <https://huggingface.co/onnx-community/sam2.1-hiera-tiny-ONNX>
  (`onnx/vision_encoder.onnx` e `onnx/prompt_encoder_mask_decoder.onnx`).
- **Autor do modelo:** Nikhila Ravi et al. (Meta AI), "SAM 2: Segment Anything in Images and Videos" (2024).
  Repositório: <https://github.com/facebookresearch/sam2>
- **Licença:** Apache License 2.0, a do repositório original e a da conversão. O texto está em
  [LICENSE-APACHE-2.0](LICENSE-APACHE-2.0).

Única mudança: a conversão original guarda os pesos num arquivo à parte (`.onnx_data`); aqui cada parte foi
regravada num arquivo só (`onnx.save_model(..., save_as_external_data=False)`), com os mesmos pesos e o
mesmo grafo. `selecao-foto.onnx` vem de `vision_encoder.onnx`; `selecao-objeto.onnx`, de
`prompt_encoder_mask_decoder.onnx`.
