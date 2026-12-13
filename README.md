# AI Voice Changer Models

RVC voice conversion models created and trained by **[VoVanRusLvSC2](https://github.com/VoVanRusLvSC2) in 2023 and 2024**.

The collection contains four model families and all **55 original `.pth` files**, including intermediate training checkpoints. Total download size: **3.04 GB (2.83 GiB)**.

**[Download the models](https://github.com/VoVanRusLvSC2/AI-Voice-Changer-Models/releases/tag/models-2023-2024)** · **[Browse every checkpoint](CATALOG.md)**

## Models

| Model family | Files | Highest numbered checkpoint |
| --- | ---: | --- |
| Adjutant Little Story | 13 | [Epoch 390 / step 6630](https://github.com/VoVanRusLvSC2/AI-Voice-Changer-Models/releases/download/models-2023-2024/Adjutant_Little_Story_e390_s6630.pth) |
| Horner CinemaBrif | 13 | [Epoch 650 / step 22750](https://github.com/VoVanRusLvSC2/AI-Voice-Changer-Models/releases/download/models-2023-2024/Horner_CinemaBrif_e650_s22750.pth) |
| Protoss Hybrid | 10 | [Epoch 500 / step 7500](https://github.com/VoVanRusLvSC2/AI-Voice-Changer-Models/releases/download/models-2023-2024/ProtossHybrid_e500_s7500.pth) |
| Queen Tutorial | 19 | [Epoch 900 / step 42300](https://github.com/VoVanRusLvSC2/AI-Voice-Changer-Models/releases/download/models-2023-2024/Queen_Tutorial_e900_s42300.pth) |

The table links to the highest numbered checkpoint in each family. Epoch count is not a quality ranking; earlier checkpoints are available in the [full catalog](CATALOG.md). The additional [Queen_Tutorial.pth](https://github.com/VoVanRusLvSC2/AI-Voice-Changer-Models/releases/download/models-2023-2024/Queen_Tutorial.pth) also records epoch 900 internally.

All 55 checkpoints identify themselves as **RVC v2**, **40 kHz**, with **pitch guidance enabled**. These details come from the files' embedded metadata.

## Download and use

1. Open the [release](https://github.com/VoVanRusLvSC2/AI-Voice-Changer-Models/releases/tag/models-2023-2024) or [catalog](CATALOG.md) and download the `.pth` file you want.
2. Import it into an RVC v2 compatible voice changer. In the original RVC WebUI layout, place it in `weights/`, refresh the model list, and select it.
3. This release contains weights only; retrieval `.index` files are not included. Leave the index path empty and set the index/retrieval rate to `0` when using these files without an index.

Weights are attached to the GitHub release. Cloning the repository or downloading GitHub's automatic **Source code** ZIP retrieves the documentation and catalog, without the model weights.

To download all 55 models with GitHub CLI:

```shell
gh release download models-2023-2024 --repo VoVanRusLvSC2/AI-Voice-Changer-Models --pattern "*.pth" --dir weights
```

## File integrity

Original filenames and file contents are preserved. [models.json](models.json) lists each file's size, training checkpoint, model metadata, download URL, and SHA-256 hash. [SHA256SUMS.txt](SHA256SUMS.txt) provides the hashes separately.

For example, calculate a downloaded file's hash in PowerShell and compare it with the corresponding entry in `SHA256SUMS.txt`:

```powershell
Get-FileHash -Algorithm SHA256 .\weights\ProtossHybrid_e500_s7500.pth
```

## По-русски

Модели для изменения голоса RVC, которые **VoVanRusLvSC2 создал и обучил в 2023 и 2024 годах**.

В архиве сохранены все 55 исходных файлов четырёх групп: Adjutant Little Story, Horner CinemaBrif, Protoss Hybrid и Queen Tutorial. Формат всех моделей — RVC v2, 40 кГц, с поддержкой высоты тона.

Скачайте нужный `.pth` из [релиза](https://github.com/VoVanRusLvSC2/AI-Voice-Changer-Models/releases/tag/models-2023-2024) или [каталога](CATALOG.md). Для исходного RVC WebUI поместите файл в папку `weights/`, обновите список и выберите модель. Индексы `.index` в эту публикацию не входят: при работе без индекса оставьте его путь пустым и установите степень использования индекса в `0`.

Все промежуточные версии доступны отдельно. Большее число эпох не обязательно означает лучшее качество голоса.
