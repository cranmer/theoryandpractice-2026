Title:  Moire Patterns
date: 2026-06-24
Slug: moire-patterns
Category: Blog
Tags:  physics, math
Authors: Kyle Cranmer
Summary: Moire patterns are cool
Status: draft


Here's a first-pass blog-post outline/draft that follows the arc of your exploration, including the initial conceptual tension, the beat-frequency derivation, the binary-fence model, the role of coarse-graining, and the surprising connection to continued fractions and Diophantine approximation.

# Moiré Patterns, Beat Frequencies, and Continued Fractions

## Introduction

I've been thinking about moiré patterns for a long time, but only recently realized that several ideas I had previously considered separately are actually manifestations of the same underlying phenomenon.

The story begins with a puzzle.

In music, when two nearby frequencies are played simultaneously, we hear a beat frequency equal to the difference of the frequencies. Mathematically,

[
\sin(\omega_1 t)+\sin(\omega_2 t)
=================================

2\cos\left(\frac{\omega_1-\omega_2}{2}t\right)
\sin\left(\frac{\omega_1+\omega_2}{2}t\right).
]

The slow envelope is controlled by the difference frequency.

However, when I think about polyrhythms or repeating discrete patterns, the natural quantity seems to be the least common multiple. The full pattern repeats when the constituent cycles realign, which is a fundamentally number-theoretic notion.

How can both viewpoints be correct?

This question eventually led me to a surprisingly rich connection between moiré patterns, Fourier analysis, low-pass filtering, and continued fractions.

---

## Beat Frequencies and Moiré Patterns

The standard beat-frequency formula shows that adding two nearby frequencies produces a slow modulation.

The spatial analogue occurs when two periodic patterns are multiplied rather than added.

Suppose we have two gratings with slightly different periods. The transmitted light is proportional to the product of their transmission functions.

The resulting pattern contains both the original fine-scale structure and a slowly varying envelope.

This envelope is what we perceive as the moiré pattern.

### Figure

**[Figure: Two nearby sinusoids and their beat-frequency envelope]**

### Interactive widget

**[Interactive slider showing beat frequency as a function of frequency difference]**

---

## A Binary Fence Model

To make the discussion concrete, consider a fence.

Each fence either transmits light or blocks it:

[
f(x)\in{0,1}.
]

A simple model is a periodic pulse train with period (T) and slit width (\tau):

[
d=\frac{\tau}{T}.
]

The parameter (d) is the duty cycle.

Now introduce a second fence with a slightly different scale:

[
f_2(x)=f_1(sx).
]

The transmitted light is

[
M(x)=f_1(x)f_2(x).
]

Since the functions are binary-valued, multiplication is exactly the logical AND operation.

This immediately produces an interesting observation:

[
M(x)^2=M(x).
]

The moiré transmission pattern is idempotent under squaring.

This differs from the sinusoidal case, where intensity and amplitude are different objects.

---

## Fourier Analysis of the Fence

The pulse train has Fourier expansion

[
f(x)
====

d
+
\sum_{n\neq 0}
\frac{\sin(\pi n d)}{\pi n}
e^{2\pi i n x/T}.
]

Multiplying the two fences gives

[
M(x)
====

\sum_{n,m}
c_n c_m
e^{2\pi i(n+ms)x/T}.
]

The frequencies present in the product are

[
k_{n,m}
=======

\frac{n+ms}{T}.
]

The slow modes arise whenever

[
n+ms \approx 0.
]

For (s\approx 1), the dominant contribution comes from

[
(n,m)=(1,-1).
]

This produces the familiar moiré scale

[
T_{\text{moire}}
================

\frac{T}{|1-s|}.
]

---

## The First Surprise: The Moiré Pattern Is Not Just a Sinusoid

The dominant slow mode is

[
d^2
+
2\left(\frac{\sin(\pi d)}{\pi}\right)^2
\cos\left(2\pi\frac{1-s}{T}x\right).
]

At first glance this looks exactly like the beat-frequency formula.

However, the actual moiré pattern is much sharper than a sinusoid.

The reason is that all harmonics

[
(n,m)=(k,-k)
]

also contribute.

The complete slow component is

[
M_{\text{slow}}
===============

d^2
+
2
\sum_{k=1}^{\infty}
\left(
\frac{\sin(\pi k d)}
{\pi k}
\right)^2
\cos\left(
2\pi k
\frac{1-s}{T}
x
\right).
]

The higher harmonics sharpen the envelope into something that resembles a scaled-up version of the original pulse train.

This mirrors what happens in two dimensions.

---

## Coarse-Graining and Perception

At this point another question emerged.

What do we actually perceive?

The raw transmission function contains fine fence-post structure.

The visible moiré pattern appears only after averaging over many fence posts.

Mathematically this corresponds to a running-window average:

[
\bar M(x)
=========

(M*h_W)(x),
]

where (h_W) is a top-hat kernel.

In signal-processing language, this is simply a low-pass filter.

The moiré pattern is therefore not a new pattern appearing in the transmission function.

It is the slowly varying local overlap density revealed after coarse-graining.

### Figure

**[Plot showing raw transmission pattern and running-window average]**

---

## Contrast and Visibility

The baseline transmission is

[
B=d^2.
]

The dominant moiré amplitude is

[
A
=

2\left(\frac{\sin(\pi d)}{\pi}\right)^2.
]

The relative contrast is

[
C(d)
====

2
\left(
\frac{\sin(\pi d)}
{\pi d}
\right)^2.
]

Several qualitative facts immediately follow:

* (C\to 2) as (d\to 0)
* (C\to 0) as (d\to 1)
* Narrow slits produce stronger moiré contrast
* Wide slits wash out the modulation

### Figure

**[Plot of contrast ratio versus duty cycle]**

---

## Counting Fence Posts Inside a Moiré Band

The bright moiré band has width

[
W_{\rm bright}
==============

\frac{\tau}{|1-s|}.
]

Therefore the number of fence periods contained within a bright band is

[
N_{\rm bright}
==============

\frac{d}{|1-s|}.
]

This gives a simple visibility criterion.

If

[
d < |1-s|,
]

then a bright moiré band contains fewer than one fence period.

The overlaps become isolated events rather than broad bands.

This observation turns out to connect directly to number theory.

---

## Rational Scale Factors and Least Common Multiples

Suppose

[
s=\frac{p}{q}.
]

If (p) and (q) are coprime, exact realignment occurs every

[
L=qT.
]

This is the least-common-multiple picture.

For sufficiently small slit widths, the only overlaps occur at these exact alignments.

As the slits widen, additional approximate alignments become visible.

---

## Continued Fractions and Hierarchical Moiré Patterns

This is where the story becomes unexpectedly rich.

Suppose

[
s
=

1.001001001\ldots
]

The first visible moiré scale may occur around (10^3) periods.

However, if the slit width is reduced, that overlap may disappear and only a larger-scale alignment around (10^6) periods remains.

Reducing the slit width further may reveal a still larger scale around (10^9) periods.

The hierarchy is determined by the continued-fraction expansion of (s).

If

[
\frac{p_k}{q_k}
]

is the (k)-th convergent, then each convergent generates a characteristic moiré scale

[
L_k\sim q_k.
]

The slit width acts as a resolution parameter that determines which scales are visible.

The result is not a single beat frequency but a hierarchy of nested envelopes:

[
\text{fine structure}
\rightarrow
10^3
\rightarrow
10^6
\rightarrow
10^9
\rightarrow
\cdots
]

Each level modulates the previous one.

### Figure

**[Visualization of nested moiré envelopes associated with successive continued-fraction convergents]**

---

## Contrast of Higher-Order Moiré Scales

The (k)-th convergent contributes a slow mode with amplitude approximately

[
A_k
\sim
2
\left|
\frac{\sin(\pi p_k d)}{\pi p_k}
\frac{\sin(\pi q_k d)}{\pi q_k}
\right|.
]

Thus the contrast scales roughly like

[
C_k
\sim
2
\left|
\operatorname{sinc}(p_k d)
\operatorname{sinc}(q_k d)
\right|.
]

This predicts that higher-order moiré scales become rapidly suppressed.

Only when

[
d \lesssim \frac{1}{q_k}
]

does the corresponding scale become visible.

This provides a quantitative connection between visibility, slit width, and continued fractions.

---

## Two-Dimensional Generalization

For a two-dimensional periodic pattern

[
f(x,y),
]

the same mechanism applies.

Scaling by (s) generates a moiré pattern with characteristic scale

[
T_{\text{moire}}
================

\frac{T}{|1-s|}.
]

Rotating by a small angle (\theta) generates a moiré pattern with scale

[
T_{\text{moire}}
================

\frac{T}{2\sin(\theta/2)}
\approx
\frac{T}{\theta}.
]

The resulting large-scale pattern inherits the symmetry of the original lattice but appears on a much larger scale.

### Interactive widget

**[Rotation angle slider with square and hexagonal lattices]**

---

## Open Questions

Several questions remain open:

1. Is there a clean renormalization-group description of the hierarchy of continued-fraction moiré scales?

2. Can the visibility thresholds be derived geometrically rather than through Fourier coefficients?

3. Is there a direct connection to quasicrystals and cut-and-project constructions?

4. Can the hierarchy be interpreted as a multiscale envelope decomposition analogous to wavelets?

5. Is there a natural information-theoretic interpretation of the coarse-graining process?

---

## Conclusion

The original question was simple:

Why do beat frequencies emphasize differences while repeating patterns emphasize least common multiples?

The answer appears to be that these are not competing viewpoints but different resolutions of the same phenomenon.

The beat-frequency picture captures the leading slow mode.

The least-common-multiple picture captures exact recurrence.

Between them lies an entire hierarchy of approximate recurrences governed by continued fractions.

Moiré patterns provide a visual bridge connecting Fourier analysis, signal processing, geometry, and number theory.

I think the most novel part of this story is not the standard beat-frequency derivation, but the realization that **slit width acts as a scale-selection parameter on the continued-fraction hierarchy of rational approximations**. That feels like the conceptual centerpiece of the post.
