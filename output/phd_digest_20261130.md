# 📚 RecSys Research Digest — 2026-11-23 ~ 2026-11-30

> 자동 생성: 2026-11-30 03:54 | 팀 연구 주제 기반 시맨틱 필터링 적용

---

## 🧠 Executive Summary

This week's selection reveals a strong emphasis on advancing graph and geometric representation learning through novel structural priors, with several papers directly intersecting the team's core interests. The most relevant contributions span point cloud self-supervised learning (J3PA scaling JEPA to 1B-parameter transformers on 3D LiDAR), graph representation learning (adaptive Laplacians for heterophilous message passing, training-free graph kernels encoding subgraph structure, and hierarchical weight-space learning on computational graphs), and integral persistence computation — a foundational advance for our TDA pipeline. The neuroscience-inspired positional encoding paper (grid cell hexagonal symmetry in ViTs) offers a compelling case study in how geometric priors (isotropic Euclidean metrics) can concretely improve transformer architectures, directly relevant to our work on geometric inductive biases.

A notable meta-theme is the tension between learned complexity and principled simplicity. The NSPPK graph kernel achieves GNN-competitive accuracy without any training, the IG attribution study debunks elaborate diffusion-based explainers in favor of Gaussian baselines, and TESSAL compresses exponential-size tensors for continual learning. These results collectively suggest that well-chosen structural and mathematical priors — exactly the team's expertise in equivariance, topology, and spectral methods — can substitute for or dramatically compress learned representations. Meanwhile, the integral persistence paper opens new theoretical ground for computing homological invariants over arbitrary coefficient fields, which could enhance our persistent homology pipelines and Betti number computations with torsion-sensitive information.

The graph-focused papers are particularly dense this week. The adaptive graph Laplacian work for heterophilous settings connects to our spectral graph convolution and sheaf-theoretic interests (heterophily is precisely where standard message passing fails and where sheaf neural networks shine). H-GMNs' permutation-equivariant pooling on computational graphs extends equivariant network design into the weight-space domain, a novel application of symmetry principles the team should monitor. J3PA's approach to preventing positional information leakage in masked prediction on point clouds addresses a subtle but critical issue for self-supervised geometric learning at scale.

---

## 📄 Top Papers This Week


### 1. J3PA: A Predictive Approach to Self-Supervised 3D Representation Learning on Point Clouds

| 항목 | 내용 |
|------|------|
| **저자** | Pauline Nässlander et al. |
| **발행일** | 2026-11-25 |
| **카테고리** | cs.CV, cs.AI, cs.LG |
| **관련성 점수** | 0.581 |
| **arXiv** | [링크](https://arxiv.org/abs/2611.35165v1) \| [PDF](https://arxiv.org/pdf/2611.35165v1) |

**요약:** J3PA adapts joint-embedding predictive architectures (JEPA) to 3D LiDAR point clouds by solving positional information leakage and scaling a pure transformer to 1B parameters for self-supervised pre-training.

**핵심 기여:**

- Identifies and addresses positional information leakage—a failure mode specific to adapting JEPA to point clouds—by introducing a sparse deformable attention layer that prevents the predictor from bypassing the learned representations via leaked spatial coordinates.

- Redesigns existing convolution-transformer hybrid encoders into a pure transformer architecture, enabling scalable self-supervised pre-training on a combined corpus of outdoor LiDAR datasets (up to 1B parameters).

- Proposes a voxel-size-parametric distillation procedure that produces smaller models (135M and 42M params) adaptable to varying inference budgets and deployment environments, outperforming both SSL and fully supervised baselines under linear probing across diverse tasks.

- Publicly releases models and code as LiDAR foundation models, demonstrating strong generalization including to datasets unseen during training, establishing predictive SSL as a viable paradigm for 3D point cloud foundation models.


**팀 관련성:** Directly relevant to the team's work on point cloud learning with geometric deep learning. The paper's treatment of positional information leakage reveals subtle geometric pitfalls when transferring 2D SSL paradigms to 3D—insights valuable for designing equivariant or geometry-aware self-supervised architectures. The pure transformer design and voxel-parametric distillation also offer a scalable backbone that could serve as a foundation for exploring geometric priors, equivariant layers, or topological augmentations on large-scale 3D data.

---

### 2. Graph Representation Learning and Its Applications to Integer-valued Parameter Estimation in Linear Models

| 항목 | 내용 |
|------|------|
| **저자** | Qincheng Lu |
| **발행일** | 2026-11-26 |
| **카테고리** | cs.LG |
| **관련성 점수** | 0.528 |
| **arXiv** | [링크](https://arxiv.org/abs/2611.35486v1) \| [PDF](https://arxiv.org/pdf/2611.35486v1) |

**요약:** This thesis proposes adaptive graph Laplacians for heterophilous message passing and develops graph-based learning-to-optimize methods (GCEPNet, GDIM) for integer-valued parameter estimation in linear models.

**핵심 기여:**

- Introduces a new class of graph Laplacians enabling adaptive message passing that handles varying levels of graph homophily, outperforming state-of-the-art baselines on 6 of 7 benchmarks — directly addressing a known limitation of standard Laplacian-based local aggregation.

- Proposes GCEPNet, which recasts integer-valued linear model estimation into a spectral graph convolutional form, significantly reducing the computational bottleneck of existing estimators while matching or exceeding their accuracy.

- Develops GDIM, a graph-based denoising diffusion model for integer parameter estimation that achieves favorable accuracy-runtime trade-offs and uniquely handles both overdetermined and underdetermined linear systems.

- Extends the Babai estimator framework to L2-regularized settings with a learning-based approach to maximize success probabilities, bridging classical lattice reduction techniques with modern deep learning.


**팀 관련성:** Highly relevant to our team's work on spectral/spatial graph convolutions, graph Laplacian theory, and diffusion processes. The adaptive Laplacian construction for heterophilous graphs connects to our research on Hodge Laplacians and topological signal processing, while the spectral GCN reformulation of linear estimation (GCEPNet) and the graph-based diffusion estimator (GDIM) offer concrete examples of applying geometric deep learning principles — message passing and diffusion — to combinatorial optimization problems beyond typical node/graph classification tasks.

---

### 3. Hierarchical Graph Metanetworks

| 항목 | 내용 |
|------|------|
| **저자** | Ioannis Kalogeropoulos, Giorgos Bouritsas, Yannis Panagakis |
| **발행일** | 2026-11-25 |
| **카테고리** | cs.LG |
| **관련성 점수** | 0.513 |
| **arXiv** | [링크](https://arxiv.org/abs/2611.34726v1) \| [PDF](https://arxiv.org/pdf/2611.34726v1) |

**요약:** Hierarchical Graph Metanetworks (H-GMNs) introduce permutation-equivariant hierarchical pooling/unpooling over neural network computational graphs, enabling scalable weight-space learning on large architectures like ResNet-18 and ViT.

**핵심 기여:**

- Proposes H-GMNs that exploit the inherent hierarchical structure of neural networks (neurons → layers → blocks) via symmetry-preserving graph coarsening and refinement, reducing computational cost from scaling with parameter count to remaining nearly constant with metanetwork depth.

- Extends the graph metanetwork framework to Transformer architectures by introducing a novel graph construction that preserves permutation symmetries (including attention head symmetries) and supports multi-level hierarchical pooling.

- Introduces new large-scale model zoos (ResNet-18, ViT, varying-architecture ViT) with up to 86M parameters, substantially pushing the scale frontier for weight-space learning benchmarks.

- Demonstrates strong empirical gains in sample efficiency and memory scalability over flat GMNs and non-equivariant baselines across diverse tasks: Lipschitz bound proxy estimation, generalisation/robustness prediction, backdoor detection, and pruning.


**팀 관련성:** This work directly advances equivariant message-passing on graphs by designing hierarchy-aware pooling that respects permutation symmetry groups inherent in neural network weight spaces. It connects core team interests in geometric inductive biases, graph neural network architectures, and symmetry-preserving design to the emerging application domain of learning over neural network parameters, offering a principled framework grounded in group-equivariant design principles.

---

### 4. Structure Meets Attributes: A Sparse Graph Kernel Built from Neighborhood Pairs and Paths

| 항목 | 내용 |
|------|------|
| **저자** | Cosmina Simionescu, Fabrizio Costa |
| **발행일** | 2026-11-26 |
| **카테고리** | cs.LG |
| **관련성 점수** | 0.511 |
| **arXiv** | [링크](https://arxiv.org/abs/2611.35991v1) \| [PDF](https://arxiv.org/pdf/2611.35991v1) |

**요약:** NSPPK is a training-free graph kernel that encodes structure via hashed rooted-subgraph pairs connected by shortest paths, with structure-dependent aggregation of continuous node attributes, achieving competitive or superior accuracy to GNNs on attributed graph classification.

**핵심 기여:**

- Proposes the Neighborhood Subgraph Pairwise Path Kernel (NSPPK), which constructs explicit, high-dimensional sparse feature vectors from pairs of rooted neighborhood subgraphs linked by shortest-path connectors, natively handling continuous node attributes without discretization.

- Introduces a structure-dependent attribute aggregation scheme that conditions continuous feature summarization on local graph topology, avoiding the information loss of binning while maintaining the efficiency of hashing-based explicit feature maps.

- Achieves linear-time complexity in the number of nodes (given fixed structural parameters and bounded local degree), is fully deterministic, requires no training or dataset-specific hyperparameter tuning of structural parameters, and is trivially parallelizable across graphs.

- Empirically obtains the best average accuracy rank among evaluated graph kernels and outperforms several GNN baselines (paired with XGBoost) on 5 of 6 benchmarks, with additional scalability experiments on QM9 and MolPCBA demonstrating applicability to larger molecular datasets.


**팀 관련성:** Directly relevant to the team's work on graph representation learning and geometric/topological methods for graphs. NSPPK offers a strong, interpretable, training-free baseline for attributed graph classification that could complement learned GNN and topological embeddings—useful both as a competitive reference point and as a featurization module combinable with equivariant or higher-order architectures.

---

### 5. Do Feature Attributions Need Generative Flows? A Theoretical and Empirical Reality Check

| 항목 | 내용 |
|------|------|
| **저자** | Emre Kavak, Christian Wachinger |
| **발행일** | 2026-11-26 |
| **카테고리** | cs.LG, cs.CV |
| **관련성 점수** | 0.473 |
| **arXiv** | [링크](https://arxiv.org/abs/2611.36030v1) \| [PDF](https://arxiv.org/pdf/2611.36030v1) |

**요약:** A systematic ablation study shows that generative flow-based paths for Integrated Gradients attributions offer no consistent benefit over simple Gaussian baselines with straight-line paths, debunking claimed gains of diffusion/flow-matching explainers.

**핵심 기여:**

- Introduces a baseline–path decomposition framework that cleanly separates three confounded factors in recent generative attribution methods: baseline distribution, input-specific pairing (coupling), and trajectory curvature, enabling principled ablation.

- Proves theoretically that exact Euclidean quadratic optimal-transport flows between Gaussians and data distributions collapse to straight lines, undermining the motivation for learned curved trajectories in IG-based explainers.

- Demonstrates empirically across vision benchmarks and architectures that Expected Gaussian IG (averaging straight-line IG over independent Gaussian baselines) matches or outperforms heavy generative flow pipelines at zero generator cost.

- Establishes a methodological standard: generative attribution methods must be ablated sequentially against straight-line and random-baseline controls before attributing gains to learned manifolds or flows.


**팀 관련성:** Though primarily an XAI/attribution paper, its theoretical analysis connects to optimal transport on Euclidean spaces and flow-matching on data manifolds — topics adjacent to the team's interests in diffusion processes on Riemannian manifolds and geometric priors. The finding that OT flows collapse to straight lines in Euclidean settings could inform discussions on when manifold-aware generative paths genuinely matter versus when simpler geometric constructions suffice, relevant for teams building diffusion-based models with geometric structure.

---

### 6. Computing Integral Persistence Efficiently

| 항목 | 내용 |
|------|------|
| **저자** | Tamal K. Dey, Raphaël Tinarrage |
| **발행일** | 2026-11-25 |
| **카테고리** | cs.CG, math.AT |
| **관련성 점수** | 0.470 |
| **arXiv** | [링크](https://arxiv.org/abs/2611.35324v1) \| [PDF](https://arxiv.org/pdf/2611.35324v1) |

**요약:** A cubic-time algorithm computes persistence barcodes over all field coefficients simultaneously by correcting a rational reduction at exceptional primes, with a theoretical framework decomposing integral torsion effects on barcodes.

**핵심 기여:**

- Proposes the first cubic-time algorithm (for fixed dimension) that computes persistence barcodes of a simplicial filtration over all fields at once, starting from a rational coefficient reduction and applying vineyard-style updates at exceptional primes.

- Provides a nearly cubic algorithm for deciding whether a filtration's barcode is field-independent, an important practical question for robust topological feature extraction.

- Identifies and formally distinguishes three sources of torsion in integral persistence—map torsion, tensor torsion, and Tor torsion—and characterizes how each transforms the rational barcode (swapping deaths, extending bars rightward, and extending bars leftward, respectively).

- Demonstrates empirical speedups over established algorithms (e.g., computing standard reduction independently per prime), validating the practical efficiency of the correction-based approach.


**팀 관련성:** Directly relevant to our TDA and topological deep learning efforts: persistence barcodes are foundational features in persistent homology pipelines, and understanding field-dependence of barcodes matters when choosing coefficients for Vietoris-Rips/Čech complexes or vectorizing topological descriptors for downstream learning. The efficient multi-field computation could accelerate topological feature extraction in representation learning workflows that leverage Betti numbers and persistence diagrams.

---

### 7. Neural strategy of cognitive map representation informs position encoding in visual transformer

| 항목 | 내용 |
|------|------|
| **저자** | Tianhao Chu et al. |
| **발행일** | 2026-11-26 |
| **카테고리** | cs.CV, cs.LG, q-bio.NC |
| **관련성 점수** | 0.440 |
| **arXiv** | [링크](https://arxiv.org/abs/2611.35686v1) \| [PDF](https://arxiv.org/pdf/2611.35686v1) |

**요약:** Grid cells' hexagonal symmetry preserves isotropic Euclidean metrics in 2D space; embedding this principle into visual transformer positional encodings reduces directional anisotropy and improves performance over standard axis-factorized (band-cell-like) encodings.

**핵심 기여:**

- Provides a theoretical dissection of band cells vs. grid cells: band cells enable neuron-efficient 1D path integration (avoiding quadratic cost of 2D tiling), while grid cells' hexagonal lattice is necessary and sufficient for encoding isotropic L2 (Euclidean) rather than anisotropic L1 (Manhattan) distances.

- Shows that standard positional encodings in vision transformers (e.g., sinusoidal, axial decompositions) correspond to a band-cell-like factorization that inherently distorts Euclidean geometry, introducing directional anisotropy in the learned spatial metric.

- Proposes a grid-cell-inspired positional encoding that projects 2D positions onto hexagonally symmetric directions, reducing directional anisotropy by over 8× and yielding consistent improvements across five visual recognition benchmarks.

- Bridges neuroscience (cognitive map theory) and geometric deep learning by formalizing how symmetry properties of neural spatial representations translate into inductive biases for AI architectures.


**팀 관련성:** This work is directly relevant to our interests in geometric priors and inductive biases in deep learning. The paper formalizes how the symmetry group of the hexagonal lattice (a subgroup of E(2)) endows positional encodings with isotropic Euclidean structure — connecting to our work on equivariant networks, gauge equivariance on manifolds, and the broader theme of encoding geometric and topological structure into neural architectures. The metric-preserving encoding principle could inform position/coordinate representations in graph networks, point cloud models, and manifold-based architectures.

---

### 8. TESSAL: Chain Tensor-Sketched Deep Analytic Continual Learning

| 항목 | 내용 |
|------|------|
| **저자** | Owen Whitaker et al. |
| **발행일** | 2026-11-26 |
| **카테고리** | cs.LG |
| **관련성 점수** | 0.439 |
| **arXiv** | [링크](https://arxiv.org/abs/2611.36006v1) \| [PDF](https://arxiv.org/pdf/2611.36006v1) |

**요약:** TESSAL enables deep nonlinear analytic continual learning in polynomial space by compressing exponential-size moment tensors via a recursive Chain TensorSketch over input-coupled multilinear network heads.

**핵심 기여:**

- Introduces Chain TensorSketch, a recursive left-to-right streaming sketch that compresses the L-fold outer-product sufficient statistics of deep multilinear heads from O((d+1)^{2L}) to O(m^2), making deep analytic continual learning tractable without exemplar storage.

- Proves that depth-induced variance grows only linearly O(L/m) with the chain sketch versus exponentially O(3^L/m) with naïve flat sketching, and that the sketch induces a non-negative implicit tensor-norm regularizer.

- Shows that parameter recovery through the same sketch requires zero parameter-side FFTs—collapsing to L−1 sparse shift-and-hash steps—and admits exact closed-form final-layer elimination via Variable Projection with inverse-free Envelope gradients.

- Demonstrates consistent +1.4–3.0 pt gains over shallow analytic heads across seven ViT-B/16 benchmarks (including million-scale ImageNet-1K, Places365, iNat21) at matched 0.40 GB state, matching or surpassing 10×–21× larger full-replay baselines in under 30 seconds.


**팀 관련성:** While primarily a continual learning method, the core technical machinery—tensor decomposition via sketching, multilinear algebra over outer-product spaces, and implicit functional regularization—connects to the team's interests in algebraic and geometric structure in neural networks. The Chain TensorSketch's variance analysis and the interplay between polynomial (Π-Net) architectures and streaming sufficient statistics may inspire analogous compression strategies for equivariant or higher-order tensor features encountered in geometric and topological deep learning (e.g., higher-order message passing or simplicial signal representations).

---

### 9. Generalization of Sharpness-Aware Minimization with Interpolating Neural Networks

| 항목 | 내용 |
|------|------|
| **저자** | Tan Sun, Junhong Lin |
| **발행일** | 2026-11-26 |
| **카테고리** | cs.LG, stat.ML |
| **관련성 점수** | 0.428 |
| **arXiv** | [링크](https://arxiv.org/abs/2611.35400v1) \| [PDF](https://arxiv.org/pdf/2611.35400v1) |

**요약:** Provides stability-based generalization bounds for Sharpness-Aware Minimization (SAM) in over-parameterized interpolating shallow networks, achieving dimension- and parameter-count-independent O(1/n) rates.

**핵심 기여:**

- Derives generalization error bounds for full-batch SAM on interpolating shallow networks using algorithmic stability, avoiding the dimension-dependent factors common in PAC-Bayesian approaches.

- Shows that under a neural tangent kernel (NTK) separability condition with T=Θ(n) iterations, the generalization gap simplifies to Õ(1/n), independent of network width/parameter count.

- Introduces a self-bounded loss and neural network realizability framework that naturally captures the interpolation and near-initialization behavior of over-parameterized networks.

- Extends the analysis to non-interpolating settings and stochastic SAM, bounding generalization in terms of distance from initialization and empirical risk of a reference point.


**팀 관련성:** This paper is tangential to our core research topics in geometric/topological deep learning. However, it offers useful theoretical insights into SAM's generalization properties in over-parameterized regimes—relevant if team members use SAM as an optimizer for training equivariant or graph neural networks and want to understand its theoretical underpinnings beyond empirical gains.

---

### 10. CORE: Cayley-Parameterized Rotating Embeddings for Object Discovery

| 항목 | 내용 |
|------|------|
| **저자** | Despoina Touska, Pascal Cerfontaine |
| **발행일** | 2026-11-26 |
| **카테고리** | cs.CV, cs.AI, cs.LG |
| **관련성 점수** | 0.428 |
| **arXiv** | [링크](https://arxiv.org/abs/2611.36056v1) \| [PDF](https://arxiv.org/pdf/2611.36056v1) |

**요약:** CORE replaces additive phase biases in Rotating Features with learned rank-2 Cayley-parameterized orthogonal transformations, decoupling object-affiliation updates from semantic magnitude for improved unsupervised object discovery.

**핵심 기여:**

- Identifies a geometric flaw in Rotating Features (RF): additive latent biases act as translations rather than rotations in feature space, entangling phase-based object binding with magnitude-based semantic information.

- Proposes CORE, which parameterizes per-channel phase updates as orthogonal transformations via a rank-2 Cayley map, ensuring norm-preserving rotations that cleanly separate object affiliation from feature magnitude.

- The rank-2 Cayley parameterization provides an efficient, gradient-friendly way to learn rotations on hyperspheres without the overhead of full orthogonal matrix parameterization or manifold optimization.

- Demonstrates improved object discovery performance on both synthetic and real-image benchmarks, validating that geometry-preserving inductive biases yield tangible gains in object-centric learning.


**팀 관련성:** Directly relevant to the team's work on geometric priors and inductive biases in deep learning, as well as equivariant neural networks with symmetry group representations. The paper provides a concrete example of how enforcing the correct group action (orthogonal rotations on hyperspheres via Cayley parameterization, rather than translations) leads to better disentanglement — a design principle transferable to equivariant architectures on manifolds and higher-order structures.

---


## 🏭 Industry Blog Highlights



## 📈 이번 주 트렌드 분석

### Emerging Trends

- Scaling self-supervised predictive architectures (JEPA-style) to 3D geometric data: J3PA demonstrates that joint-embedding predictive methods can be adapted to unstructured point clouds at billion-parameter scale, suggesting a convergence of foundation model paradigms with geometric deep learning.

- Principled simplicity outperforming learned complexity: Multiple papers (NSPPK's training-free graph kernel matching GNNs, IG attribution ablation debunking flow-based explainers, TESSAL's tensor sketching compression) reinforce that mathematically grounded priors and structural encodings can rival or surpass expensive learned alternatives.

- Neuroscience-inspired geometric priors for positional encoding: The grid cell paper demonstrates that encoding isotropic Euclidean symmetry (hexagonal grids) into transformer positional encodings yields measurable gains, opening a research direction connecting continuous symmetry groups to attention mechanism design.

- Heterophily-aware and adaptive graph Laplacians: The thesis on adaptive Laplacians for heterophilous message passing signals growing interest in going beyond standard GCN-style homophily assumptions, connecting to sheaf neural networks and higher-order spectral methods.

- Integral and torsion-sensitive persistent homology computation: The cubic-time integral persistence algorithm enables practical computation of persistence barcodes capturing torsion phenomena across all field coefficients, expanding the discriminative power of TDA pipelines beyond standard field-specific computations.


### 팀 액션 아이템


---

*이 뉴스레터는 RecSys Research Agent가 자동 생성했습니다.*
*arXiv + 0개 기술 블로그 → 시맨틱 필터링(threshold=0.35) → LLM 요약*