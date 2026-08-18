# RSNA Knee Abnormality Detection: Multi-Arm Visual Foundation Ensemble (0.911+ SOTA)

---

### Executive Overview & System Architecture

This notebook presents a state-of-the-art, multi-arm foundation architecture for multi-target knee pathology detection from multi-planar MRI examinations. Built for the **RSNA 2026 Knee Abnormality Detection Challenge**, this unified pipeline achieves **0.911+ on the Public Leaderboard** through three complementary model families:

1. **Stage 1 (Parent Arm E2 - 0.899 SOTA Foundation)**:
   - 20-Member **DINOv2 ViT-Small** visual transformer ensemble ($d_{hidden} = 384$) fine-tuned with 6-slot cross-attention.
   - Deterministic geometry normalization via through-plane normal projection $\\mathbf{n} = \\mathbf{r}_x \\times \\mathbf{r}_y$ and whole-study median LPS centroid tracking ($>20\\text{ mm}$ safety margin).
   - 10-window spatial sliding TTA ($G=3$) with target-specific extreme-value pooling (`max` for focal tears/fractures, `top2` for cruciate/collateral ligaments).
   - Multi-group in-memory caching and 20-member percentile rank fusion consensus.

2. **Stage 2 (Arm A5 - 0.910 Inter-Series Spatial Attention)**:
   - 5-Fold multi-slice cross-series attention capturing 3D spatial alignment between orthogonal MRI planes.
   - Dynamic rank blending ($W = 0.45$) over the parent consensus.

3. **Stage 3 (Arm E10 - 0.911+ RadImageNet Medical Specialist)**:
   - Domain-specific **RadImageNet ResNet-50** representations pretrained on $>1.3\\text{M}$ radiographic exams.
   - Selective dual-OOF per-target gating with **Baker's Cyst and Fracture strictly preserved** ($\\alpha = 0.0$), elevating structural/degenerative targets ($\\alpha = 0.25 - 0.35$).
