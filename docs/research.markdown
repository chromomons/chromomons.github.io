---
layout: page
title: Research
permalink: /research/
---

I study fluids that have internal structure, mostly when the fluid lives on a curved surface: lipid membranes whose molecules separate into domains, thin shells of liquid crystal whose defects wander around and annihilate each other, or, back in flat space, ferrofluids that respond to magnets. For each model I ask three questions. Does it have a solution, and how smooth is it? Can we build a finite element method that respects its physics, such as conservation of mass and dissipation of energy? Can we prove that the method converges, and how fast? The first question is PDE theory and the other two are numerical analysis. Often the answer to the first is what makes the third possible, so I work on both.

Membranes and films are thin enough to be modeled as surfaces, but then the geometry enters the equations in unexpected ways. To compute on a surface, you can mesh the surface itself (*parametric FEM*) or use a fixed mesh of the surrounding space and take traces of its functions on the surface (*TraceFEM*). I work with both.

Click on a topic below to read more.

<style>
details.topic { border-bottom: 1px solid rgba(127, 127, 127, 0.35); padding: 0.4em 0; }
details.topic[open] { padding-bottom: 1em; }
details.topic > summary { cursor: pointer; list-style: none; display: flex; align-items: center; gap: 0.5em; }
details.topic > summary::-webkit-details-marker { display: none; }
details.topic > summary::before { content: "\25B8"; font-size: 1.4em; line-height: 1; transition: transform 0.15s; }
details.topic[open] > summary::before { transform: rotate(90deg); }
details.topic > summary h2 { margin: 0; }
</style>

<details class="topic" markdown="1">
<summary><h2 id="surface-fluids-without-the-saddle-point">Surface fluids without the saddle point</h2></summary>

*With Ricardo H. Nochetto (University of Maryland).*

In the Stokes equations the pressure enforces incompressibility, which makes the problem a saddle point problem. Discretizations must then satisfy the discrete inf-sup condition, which rules out the most natural choice of equal-order elements. On a closed surface there is a way out. Taking the divergence of the momentum equation gives a Poisson equation for the pressure, and since the surface has no boundary, it needs no boundary condition. The geometry enters only through the Ricci curvature $$\mathbf{R}$$ (the Gauss curvature in 2D):

$$
-2\mu\,\Delta_S \mathbf{u} + \nabla_\Gamma p = \mathbf{f}, \qquad -\Delta_\Gamma p + 2\mu\,\mathrm{div}_\Gamma(\mathbf{R}\mathbf{u}) = -\mathrm{div}_\Gamma \mathbf{f} - 2\mu\,\Delta_\Gamma g.
$$

This system is elliptic, so **velocity and pressure can be discretized with any finite element spaces**, with no stabilization parameter to tune. We prove stability and optimal error estimates for this approach. In a follow-up paper we show that the reformulation is just one step of Gaussian elimination applied to the original system. As a result, it is well-posed if and only if the original problem is, for the stationary and time-dependent Stokes and Navier–Stokes equations.

![](movie1.gif){: loading="lazy"}
<figcaption>Tangential Navier–Stokes equations on a torus solved using a (non inf-sup stable) $P_k/P_k$ Lagrange velocity-pressure pair.</figcaption>

**Papers:**
- [Surface Stokes Without Inf-Sup Condition](https://arxiv.org/abs/2508.13342), SIAM Journal on Numerical Analysis (to appear).
- [Fluid Problems Posed on Closed Hypersurfaces: Circumventing the Saddle-Point Structure](https://arxiv.org/abs/2610.36641), preprint (2026).

</details>

<details class="topic" markdown="1">
<summary><h2 id="how-stable-can-tracefem-be">How stable can TraceFEM be?</h2></summary>

*With [Lucas Bouck](https://lbouck.github.io/) (Flatiron Institute), Ricardo H. Nochetto (University of Maryland) and [Vladimir Yushutin](https://web.math.utk.edu/~vyushuti/landing/index.html) (University of Tennessee, Knoxville).*

For time-dependent problems such as the heat equation, the strongest form of stability is *inf-sup stability*: the discrete problem is as well-posed as the continuous one, uniformly in the mesh size. We give necessary and sufficient conditions for inf-sup stability of TraceFEM, which hold no matter how the surface cuts through the mesh. Many results that were open for TraceFEM follow from this: best approximation, convergence for rough data, optimal error estimates and optimal conditioning. The project was motivated by the [liquid crystal model](#liquid-crystal-films) below.

**Paper:**
- [Inf-Sup Stability of Parabolic TraceFEM](https://doi.org/10.1007/s10208-026-09757-7), Foundations of Computational Mathematics (2026).

</details>

<details class="topic" markdown="1">
<summary><h2 id="analysis-on-surfaces-that-arent-so-smooth">Analysis on surfaces that aren't so smooth</h2></summary>

*With [Gonzalo A. Benavides](https://sites.google.com/view/gonzalobenavides) (University of Maryland) and Ricardo H. Nochetto (University of Maryland).*

If the data are in $$L^p$$, are the second derivatives of the solution in $$L^p$$ too? Classical answers on surfaces assume the surface is infinitely smooth, but real surfaces are not. We prove $$W^{k,p}$$ regularity for the Laplace–Beltrami, vector Laplace, Stokes and Navier–Stokes problems on surfaces that are only a few times differentiable, with sharp smoothness assumptions and elementary proofs. These results are used throughout my other work.

**Papers:**
- [$$L^p$$-based Sobolev theory on closed manifolds of minimal regularity: Scalar elliptic equations](https://doi.org/10.1016/j.jmaa.2026.130666), Journal of Mathematical Analysis and Applications (2026).
- [$$L^p$$-based Sobolev theory on closed manifolds of minimal regularity: Vector-valued problems](https://arxiv.org/abs/2508.11109), SIAM Journal on Mathematical Analysis (to appear).

</details>

<details class="topic" markdown="1">
<summary><h2 id="liquid-crystal-films">Liquid crystal films</h2></summary>

*With [Gonzalo A. Benavides](https://sites.google.com/view/gonzalobenavides) (University of Maryland) and Ricardo H. Nochetto (University of Maryland).*

Nematic liquid crystals are made of rod-like molecules that flow like a liquid but line up like a crystal. In thin curved shells, the curvature affects how their defects move and annihilate. We prove that the surface Beris–Edwards model, which couples surface Navier–Stokes flow to a tensor field describing the orientation of the molecules, **has weak solutions**. To our knowledge, this is the first solvability result for a hydrodynamic liquid crystal model on surfaces.

<!-- TODO: image or movie of a liquid crystal film / defects -->

**Paper:**
- [Existence of weak solutions of the surface Beris–Edwards model](https://arxiv.org/abs/2607.01638), preprint (2026).

</details>

<details class="topic" markdown="1">
<summary><h2 id="phase-separation-on-membranes">Phase separation on membranes</h2></summary>

*With [Maxim Olshanskii](https://www.math.uh.edu/~molshan/) (University of Houston).*

Membranes made of several kinds of lipids separate into domains, which are then carried by the flow in the membrane. We study the surface Stokes–Cahn–Hilliard model of this process. One twist has no counterpart in flat domains: some surfaces can rotate within themselves (think of a spinning sphere), and the fluid equations cannot see these *Killing fields*, even though they change how the phases move. We prove that the model is well-posed and design a TraceFEM that handles Killing fields, conserves mass and dissipates energy exactly. In a second paper we prove that this TraceFEM converges, with error estimates that required new $$L^p$$-based tools for TraceFEM.

<p align="center">
    <img src="../liposome.jpg">
</p>
<figcaption>Simulation of phase separation on a liposome produced with our method. Arrows describe the fluid flow and colormap indicates the phase.</figcaption>

**Papers:**
- [Surface Stokes–Cahn–Hilliard System: Analysis and Structure-Preserving Discretization](https://arxiv.org/abs/2610.06552), preprint (2026).
- [Analysis of TraceFEM for the Surface Stokes–Cahn–Hilliard Model](https://arxiv.org/abs/2611.15982), preprint (2026).

</details>

<details class="topic" markdown="1">
<summary><h2 id="a-detour-into-flat-land-ferrofluids">A detour into flat land: ferrofluids</h2></summary>

*With [Gonzalo A. Benavides](https://sites.google.com/view/gonzalobenavides) (University of Maryland) and Ricardo H. Nochetto (University of Maryland).*

Ferrofluids are liquids with tiny magnetic particles suspended in them. In the standard model, the magnetization is carried by the flow with no diffusion, which makes the magnetic force very hard to control. Previous convergence proofs added an artificial diffusion term, and their guarantees fall apart when that term is removed. We derive the model from first principles and design Galerkin schemes for it without any added diffusion. To the best of our knowledge, these schemes come with the first error estimates in this setting.

<!-- TODO: image or movie of the ferrofluid pumping simulation -->

**Paper:**
- [Ferrofluids: Modeling and Approximation](https://arxiv.org/abs/2606.01392), preprint (2026).

</details>

## Codes
- Stabilized TraceFEM codes for various PDEs on surfaces, implemented in the [`ngsxfem`](https://github.com/ngsxfem/ngsxfem) add-on to [`NGSolve`](https://ngsolve.org/); see [GitHub](https://github.com/chromomons/surf-pde).
- Companion code for *Surface Stokes Without Inf-Sup Condition*, implemented in [`NGSolve`](https://ngsolve.org/); see [GitHub](https://github.com/chromomons/surface-stokes-without-inf-sup-condition).

## Research profiles
- [Google Scholar](https://scholar.google.com/citations?user=DGNJK-QAAAAJ&hl=en)
- [ResearchGate](https://www.researchgate.net/profile/Mansur-Shakipov)

<script>
(function () {
  // Open the topic that contains the element named in the URL (e.g. /research/#liquid-crystal-films).
  function openTarget() {
    var id = decodeURIComponent(location.hash.slice(1));
    if (!id) return;
    var el = document.getElementById(id);
    if (!el) return;
    var d = el.closest("details");
    if (d && !d.open) { d.open = true; el.scrollIntoView(); }
  }
  window.addEventListener("hashchange", openTarget);
  document.addEventListener("DOMContentLoaded", function () {
    openTarget();
    // Math typeset while a topic was hidden can come out mis-sized; re-render it on opening.
    document.querySelectorAll("details.topic").forEach(function (d) {
      d.addEventListener("toggle", function () {
        if (d.open && window.MathJax && MathJax.Hub) MathJax.Hub.Queue(["Rerender", MathJax.Hub, d]);
      });
    });
  });
})();
</script>
