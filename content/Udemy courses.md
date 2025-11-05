links: 
tags:

# Generative AI 2025

- Can we deform beam initial conditions into final conditions using latent space?

- We have a true distribution P and model distribution Q.
- The information is intrinsic to P, and given by $h(x) = -logP(x)$
- The entropy is intrinsic to P, and given by the average information needed to represent an event $H = \sum P log P$
- The cross entropy is the average info needed when I use my model distribution (because I don't know better) $H=\sum P log Q$
- The KL divergence is the delta between the entropy and the cross-entropy. It measures the inefficiency of my representation.



Issues with traditional GAN:
- Mode collapse
- flat gradients -> replace with earth movers distance (replace discriminator with critic)

![[image_20250528.png]]

Multi-modal models
 - We train encoding of text and image pairs into common latent space via contrastive learning.
 - On generation, user prompt is encoded, while image generation is performed so that its encoding matches the text encoding as closely as possible.




