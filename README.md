# Discrete Tokenization for Multimodal LLMs

A survey of discrete tokenization methods for multimodal large language models, written and presented as the final deliverable of a master's seminar at the Technical University of Munich.

## Materials

📄 **Manuscript** — [Seminar — Discrete Tokenization for Multimodal LLMs (PDF)](Seminar___Discrete_Tokenization_for_Multimodal_LLMs_Manuscript.pdf)
&nbsp;&nbsp;&nbsp;&nbsp;7-page IEEE-style survey paper, single-author.

🎞️ **Slides** — [Seminar talk (PPTX)](Seminar_-_Discrete_Tokenization.pptx)
&nbsp;&nbsp;&nbsp;&nbsp;21-slide companion deck for the seminar presentation.

## Abstract

Large language models operate on discrete tokens, but extending this paradigm to multimodal data such as images, video, and audio requires quantizing high-dimensional continuous representations into discrete codes. This work surveys discrete tokenization methods for multimodal large language models. It introduces the foundational architectures — the Vector Quantized Variational Autoencoder (VQ-VAE) and its adversarially trained extension VQ-GAN — and discusses how the absence of a meaningful prior-matching regularizer in vector-quantized models necessitates learning an explicit prior for generation. The codebook collapse problem is examined, along with mitigation strategies. Finally, the manuscript compares prominent quantization approaches including Gumbel-Softmax relaxation, Finite Scalar Quantization (FSQ), and Lookup-Free Quantization (LFQ), identifying the lack of systematic cross-method benchmarking as a key gap in the current literature.

## Topics covered

- **Foundational architectures** — VQ-VAE, VQ-GAN, the role of the straight-through estimator, and why discrete latent models lack a meaningful KL prior.
- **Quantization methods** — Vector Quantization (VQ), Residual VQ, Product Quantization, Additive Quantization, Finite Scalar Quantization (FSQ), Lookup-Free Quantization (LFQ), Binary Spherical Quantization (BSQ), and Graph Anchor-Relation Tokenization (GART).
- **Codebook collapse** — diagnosis and mitigation strategies, including regularized quantization with prior-distribution and stochastic-mask regularizers, EMA codebook updates, and codebook initialization.
- **Case study: Emu3** — how MoVQGAN-based vision tokenization combined with deterministic VQ and product-quantization-style channel decomposition enables a unified next-token prediction framework across text, image, and video.
- **Open challenges** — argument for a systematic, controlled benchmark comparing VQ, RVQ, PQ, AQ, FSQ, LFQ, BSQ, and regularized variants under identical conditions.

## Talk outline (slides)

1. Introduction and motivation
2. VQ-VAE — architecture, posterior, loss function, EMA dictionary updates
3. VQ-GAN — adversarial extension, loss function, transformer-based composition of images
4. Codebook collapse in VQ
5. Finite Scalar Quantization (FSQ) — design goals, neural-compression analogy, vocabulary scaling
6. Lookup-Free Quantization (LFQ) — binary integer mapping, vocabulary scaling
7. Continuous vs. discrete tokenization — information loss across modalities

## Context

- **Course:** Master's seminar, Technical University of Munich
- **Format:** IEEE conference-style manuscript (7 pages) + 21-slide presentation
- **Date:** 2025
- **Author:** Lars Husemann

This is a seminar deliverable, not a peer-reviewed publication.

## References

The work draws on 18 references spanning foundational papers (VQ-VAE 2017, VAE 2013), recent quantization methods (FSQ 2023, LFQ 2023, BSQ 2024), and contemporary multimodal systems (Emu3 2024, DALL-E 3, SDXL, LLaVA-1.6). Full citations are in the manuscript bibliography.

## License

These materials are shared here for portfolio and reference purposes. Please cite or credit appropriately if you reference this work.
