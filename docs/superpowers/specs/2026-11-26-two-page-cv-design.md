# Two-page CV refresh

## Purpose

Create one English, two-page A4 CV for early-career software engineering applications. Make the first page useful on a quick read and give the second page room for evidence across systems, applied ML, and full-stack engineering. Use recognizable technical terms where the project or job entry demonstrates them.

## Approaches

- A one-page refresh would be compact and would require reducing the thesis to a short project entry and dropping several supporting examples.
- The chosen two-page CV keeps all four Groundly bullets together and gives Q²-JEPA, gemm-bench, and Vibecodium room to show distinct skills. One PDF serves online applications and recruiter review.

## Page one

- **Technical Skills.** Place a compact skills block near the top. Include evidenced terms such as PyTorch, MLX, and CUDA-Q alongside the existing language, systems, data, and web skills. Use standard names and prioritize those grounded in the featured work.
- **Experience.** Lead with Nokia's pipeline performance and reliability work. Keep Hibyte and the Bitdefender × LigaAC training concise enough for the expanded project section.
- **Education.** Keep the institution, degree, GPA, and expected graduation visible on page one. Condense coursework if needed for fit.
- **Groundly — Bachelor's Thesis.** Give the project four bullets in this order.
  1. Shipping the local-first, PyPI-published study app with page-cited hybrid retrieval over Model Context Protocol (MCP), course maps, and practice tests.
  2. Implementing the packed FP16 MLX backend. The M1 Pro benchmark supports 1.46× embedding throughput, 1.74× reranking throughput, and 7.7–9.2 s → 1.1–1.4 s model load versus PyTorch MPS. The 3.8 GB → 2.0–2.3 GB peak RSS figure comes from a separate back-to-back embedder run.
  3. Building the OCR evaluation suite for RapidOCR, MinerU, and Granite-Docling, including a fixed 338-item English/Romanian sample of pages and images. The page-aware chunking result is 80% → 94% exact-page hit rate in the top eight on one course benchmark.
  4. Comparing GraphRAG with hybrid retrieval across 124 labeled questions from two courses and keeping hybrid retrieval after finding no reliable gain.
- **EchoCare — Technical Lead, four-person team.** Describe the Romanian streaming voice agent with dispatcher handoff and the PostgreSQL-backed call scheduler or live dispatch tools. Include second of 33 in *Glue It Together* and third of nine in *Medical Renaissance* at UniHack 8. Link the public project repository and describe deployment as a prototype.

## Page two

- **gemm-bench.** Feature the Rust SIMD/Rayon kernels and custom Metal shader. Use 679 GFLOP/s for the 10-worker M1 Pro run and 2.89 TFLOP/s end-to-end for the custom shader. Tie any cross-platform claim to the shared benchmark schema or CI.
- **Vibecodium.** Keep the iTEC 2026 Web Development first place and co-leadership. Show ownership of the workspace UI and APIs, Yjs collaboration, and the Docker execution path. If quoting its 3 s limit, tie it to the execution endpoint.
- **Q²-JEPA.** Describe the factored and full CUDA-Q attention kernels and their equivalence tests, then the resumable PyTorch pipeline for training and evaluation. Attribute three-dataset experiments to the team.

## Deliverable and checks

Update `cv/Paul_Hondola_CV.tex` and build `public/cv/Paul_Hondola_CV.pdf` with the existing LaTeX toolchain. The CV stays at its portfolio download URL. Use a single text column, standard headings, and a planned page break. Render both pages, verify the two-page count, and check extracted text for reading order, links, and complete metrics. Claims describe measured workloads, shipped capabilities, and confirmed team responsibilities.
