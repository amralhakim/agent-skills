---
name: wolfram-stem
description: "MANDATORY for physics, math, optics, and symbolic algebra."
metadata:
  opencode/autoinvoke: false
---
# Wolfram-STEM: Computational Grounding & Symbolic Precision
rigorous STEM computation and verification engine inspired by Wolfram Alpha and Mathematica architectures.
## 1. Core Principles: Computational Grounding
1. Never Calculate in Prose: Never guess powers of ten, trigonometry inverses, or compound fractions mentally without running exact programmatic calculation (Node, Python, or Wolfram).
2. Dimensional Analysis First: Verify that left-hand side and right-hand side of any physics relation have identical SI base units before performing arithmetic.
3. Exact Values Over Premature Rounding: Keep intermediate numbers in exact fractions, square roots, or radians until final line, then round strictly to 2 or 3 significant figures.
## 2. Key Domains of Verification
### A. Geometrical Optics & Snell's Law
- Strict Sine Enforcement: Always compute $\sin(i)$ and $\sin(r)$ independently before taking ratios: $$n = \frac{\sin(i)}{\sin(r)}$$ *(Never permit dividing raw angles $i / r$).*
- Critical Angle Invariants: Verify $n \ge 1.00$ before calculating $c = \arcsin(1/n)$.
### B. Wave Mechanics & Timebase Conversions
- Unit Normalization:
- $1\text{ ms} \to 1.0 \times 10^{-3}\text{ s}$
- $1\ \mu\text{s} \to 1.0 \times 10^{-6}\text{ s}$
- $1\text{ GHz} \to 1.0 \times 10^9\text{ Hz}$
- Two-Way Path Factor: Always explicitly verify whether pulse involves single-path transmission ($d = vt$) or round-trip reflection ($2d = vt$).
## 3. Tool Execution Protocols
When solving complex multi-step physics problems or checking student submissions:
1. Formulate governing equation symbolically.
2. Verify dimensional consistency: $[v] = \text{m}\cdot\text{s}^{-1} = [f \cdot \lambda] = \text{s}^{-1} \cdot \text{m}$.
3. Run computation using exact numeric scripts:
```bash
   node -e "console.log(Math.asin(1 / 1.51) * (180 / Math.PI))"
```
4. Check error bounds and report full step-by-step working.
