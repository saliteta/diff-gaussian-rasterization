# Differential Gaussian Rasterization (with Fisher Information Matrix Support)

Used as the rasterization engine for the paper "3D Gaussian Splatting for Real-Time Rendering of Radiance Fields". This version has been extended with Fisher Information Matrix computation capabilities by combining functionality from `rasterization_and_pup_fisher`. If you can make use of it in your own research, please be so kind to cite us.

## Changes from Original

This fork extends the original differential Gaussian rasterization with Fisher Information Matrix computation support. The changes include:

- **Added Fisher Information Matrix computation**: New `GaussianRasterizerFisher` class and `rasterize_gaussians_fisher` function for computing Fisher information matrices during backward pass
- **New CUDA kernels**: Added `backward_fisher.cu` and `backward_fisher.h` for Fisher matrix computation
- **Backbone only**: Only the core rasterization backbone has been modified; the interface and forward pass remain compatible with the original implementation

**License**: The newly added Fisher Information Matrix computation code is licensed under MIT License. The original codebase retains its original license (see LICENSE.md).

<section class="section" id="BibTeX">
  <div class="container is-max-desktop content">
    <h2 class="title">BibTeX</h2>
    <pre><code>@Article{kerbl3Dgaussians,
      author       = {Kerbl, Bernhard and Kopanas, Georgios and Leimk{\"u}hler, Thomas and Drettakis, George},
      title        = {3D Gaussian Splatting for Real-Time Radiance Field Rendering},
      journal      = {ACM Transactions on Graphics},
      number       = {4},
      volume       = {42},
      month        = {July},
      year         = {2023},
      url          = {https://repo-sam.inria.fr/fungraph/3d-gaussian-splatting/}
}</code></pre>
  </div>
</section>