---
title: 'TesserOn: Synchronized Multi-View Video Virtual Try-On from a Single Video'

authors:
  - Xiangyu Sai
  - admin
  - Hugo Bertiche
  - Alberto Garcia-Garcia
  - Thabo Beeler
  - Sergio Orts-Escolano
  - Yong Xu
  - Sergio Escalera
  - Meysam Madadi

author_notes:
  - 'Equal contribution'
  - 'Equal contribution'

date: '2026-12-10'
doi: ''

publishDate: '2026-12-10'

publication_types: ['article']
venue: 'arXiv'
venue_color: 'bg-slate-100 text-slate-800'

publication: '*arXiv preprint arXiv:2612.16588*, 2026'
publication_short: ''

abstract: 'Judging a garment means seeing it on a moving person from every side. Current virtual try-on (VTON) delivers only part of this: video VTON is tied to the camera that filmed the person, multi-view VTON is frozen in time, and chaining the two lets the errors of the first stage spread to every generated view. We present TesserOn, which generates synchronized multi-view try-on videos from a monocular video, a garment image, and view-specific body conditions with one unified network. TesserOn tiles the views of a time instant on a canvas and stacks canvases along time, so that editing the garment in the observed view and synthesizing the unobserved views become a single inpainting problem, solved by a pretrained image DiT without new view or temporal layers. NCS-PosMap, a new dense body representation, combines invariant anatomical colours with view-dependent normal shading to condition generation and guide correspondence routing in Structured Cross-View Attention (SCVA), without requiring camera parameters as network inputs. A role-conditioned training scheme with noise-perturbed context enables the network to autoregressively extend its outputs across time and viewpoints spanning 360°. Area-weighted flow matching up-weights supervision on the regions to be generated. As a video VTON model on our ViViD test subset, TesserOn lowers FVD from 74.6 to 47.0 and LPIPS from 0.063 to 0.038 against the best competing result for each metric; on MV-Fashion, the complete TesserOn reduces paired novel-view FVD from 456.0 to 29.7 and LPIPS from 0.112 to 0.055 against a retrained Eevee + MV-Adapter cascade, evaluated across nine generated viewpoints.'

summary: ''

tags:
  - Virtual Try-On
  - Multi-View Video Generation
  - Diffusion Transformer
  - Flow Matching

featured: true

url_pdf: 'https://arxiv.org/pdf/2612.16588'
url_code: 'https://github.com/locphattruong/TesserOn'
url_dataset: ''
url_poster: ''
url_project: ''
url_slides: ''
url_source: 'https://arxiv.org/abs/2612.16588'
url_video: ''

image:
  caption: ''
  focal_point: ''
  preview_only: false
---
