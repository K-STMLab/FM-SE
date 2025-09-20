# Foundation Models for Speech Enhancement Leveraging Consistency Constraints & Contrast Stretching

Systematic evaluation of foundation models for speech enhancement, introducing architectural adaptations to achieve state-of-the-art performance. We evaluate the proposed architecture on two well-known Speech Enhancement benchmarks (i.e., VoiceBank-DEMAND and DNS).

> [!WARNING]  
> This repository contains research currently under peer review. Full implementation details will be released upon acceptance.

## Foundation Models

**Self-Supervised Learning:**
- **Wav2Vec2.0**: [facebook/wav2vec2-large-960h](https://huggingface.co/facebook/wav2vec2-large-960h)
- **WavLM**: [microsoft/wavlm-large](https://huggingface.co/microsoft/wavlm-large)
- **HuBERT**: [facebook/hubert-large-ls960-ft](https://huggingface.co/facebook/hubert-large-ls960-ft)
- **UniSpeech**: [microsoft/unispeech-large](https://huggingface.co/microsoft/unispeech-large)
- **MockingJay**: [original s3prl implementation](https://github.com/s3prl/s3prl)
- **TERA**: [original s3prl implementation](https://github.com/s3prl/s3prl)
- **BEST-RQ**: Custom adaptation for magnitude STFT processing

**Weakly Supervised Learning:**
- **Whisper**: [openai/whisper-large-v3](https://huggingface.co/openai/whisper-large-v3)

## Key Contributions

- Dual-stream architecture combining foundation model representations with spectral features
- Consistency-preserving training addressing STFT/iSTFT reconstruction inconsistencies
- Perceptual contrast stretching (PCS) for enhanced frequency region processing
- Conformer-based enhancement head with attention mechanism

## Datasets

**VoiceBank-DEMAND:**
- Training: 11,572 utterances, Testing: 824 utterances
- [Edinburgh DataShare](https://datashare.ed.ac.uk/handle/10283/2791)

**DNS Challenge 2020:**
- 300-hour training subset
- [Microsoft DNS Challenge](https://github.com/microsoft/DNS-Challenge)

## Results

**VoiceBank-DEMAND:** WavLM-Large + PCS achieves PESQ 3.54 (SOTA)  
**DNS Challenge:** WB-PESQ 3.55, NB-PESQ 3.89, outperforming specialized architectures trained on 10× more data

## Authors

- **Muhammad Salman Khan** - University of Enna "Kore", Italy
- **Valerio Mario Salerno** - University of Enna "Kore", Italy
- **Moreno La Quatra** - University of Enna "Kore", Italy
- **Kuo-Hsuan Hung** - Academia Sinica, Taiwan
- **Szu-Wei Fu** - Nvidia Corporation, Taiwan
- **Yu Tsao** - Academia Sinica, Taiwan
- **Sabato Marco Siniscalchi** - University of Palermo, Italy & NTNU, Norway
