# 📝 Practice Questions — Conservative Forces & Potential Energy (§14.5)

> Practice identifying conservative forces and calculating potential energy.
> Fold open callouts to reveal answers.

---

## Q1: Gravitational Potential Energy at Different Datums

A 10-kg ball is at a height of 5 m above the ground. Calculate its gravitational potential energy if the datum is placed at:

**(a)** Ground level
**(b)** 2 m above the ground
**(c)** 8 m above the ground

> [!success]- Solution
> $W = 10(9.81) = 98.1$ N
>
> **(a)** $y = 5$ m → $V_g = 98.1(5) = 490.5$ J
>
> **(b)** $y = 5 - 2 = 3$ m → $V_g = 98.1(3) = 294.3$ J
>
> **(c)** $y = 5 - 8 = -3$ m → $V_g = 98.1(-3) = -294.3$ J
>
> **Key:** The datum choice changes $V_g$ at each point, but the **difference** $V_1 - V_2$ between any two points remains the same regardless of datum.

---

## Q2: Spring Potential Energy

A spring with $k = 400$ N/m has a natural length of 0.5 m.

Find the elastic potential energy when the spring's total length is:
**(a)** 0.8 m (stretched)
**(b)** 0.3 m (compressed)
**(c)** 0.5 m (natural length)

> [!success]- Solution
> **(a)** Stretch: $s = 0.8 - 0.5 = 0.3$ m
> $V_e = \frac{1}{2}(400)(0.3)^2 = 18$ J
>
> **(b)** Compression: $s = 0.5 - 0.3 = 0.2$ m
> $V_e = \frac{1}{2}(400)(0.2)^2 = 8$ J
>
> **(c)** $s = 0$ → $V_e = 0$ J
>
> **Note:** $V_e$ is always **positive** regardless of stretch or compression.

---

## Q3: Total Potential Energy

A 5-kg block is attached to a spring ($k = 200$ N/m, natural length = 0.4 m) and is located 3 m above the ground. The spring is stretched to a total length of 0.7 m. Use the ground as datum.

**Find the total potential energy $V = V_g + V_e$.**

> [!success]- Solution
> $V_g = Wy = 5(9.81)(3) = 147.15$ J
>
> $s = 0.7 - 0.4 = 0.3$ m
> $V_e = \frac{1}{2}(200)(0.3)^2 = 9$ J
>
> $V = V_g + V_e = 147.15 + 9 = 156.15$ J

---

## Q4: Work from Potential Energy Difference

Using the potential energy approach, find the work done by conservative forces as a 20-N weight moves from position 1 ($y_1 = 4$ m above datum) to position 2 ($y_2 = 1$ m above datum).

> [!success]- Solution
> $U_{1-2} = V_1 - V_2$
>
> $V_1 = Wy_1 = 20(4) = 80$ J
>
> $V_2 = Wy_2 = 20(1) = 20$ J
>
> $U_{1-2} = 80 - 20 = 60$ J
>
> **Positive work** — the weight moves downward, so gravity does positive work.
>
> **Verification:** $U = -W\Delta y = -20(1-4) = 60$ J ✓

---

## Q5: Spring — Work via Potential Energy

A spring ($k = 300$ N/m) goes from a stretch of 0.2 m to a stretch of 0.5 m. Using the potential energy method, find the work done by the spring force.

> [!success]- Solution
> $V_1 = \frac{1}{2}(300)(0.2)^2 = 6$ J
>
> $V_2 = \frac{1}{2}(300)(0.5)^2 = 37.5$ J
>
> $U_{1-2} = V_1 - V_2 = 6 - 37.5 = -31.5$ J
>
> **Negative work** — the spring is being stretched further, so the spring force opposes the displacement.
>
> **Verification:** $U = -(\frac{1}{2}ks_2^2 - \frac{1}{2}ks_1^2) = -(37.5 - 6) = -31.5$ J ✓

---

## Q6: Conservative or Nonconservative?

Classify each force and briefly explain:

**(a)** Weight of a particle
**(b)** Kinetic friction on a sliding block
**(c)** Force of a linear spring
**(d)** Applied force $\mathbf{F} = (3x)\mathbf{i} + (2y)\mathbf{j}$
**(e)** Air drag proportional to velocity

> [!success]- Solution
> **(a)** **Conservative.** Work depends only on $\Delta y$ (vertical displacement), not path.
>
> **(b)** **Nonconservative.** Work equals $\mu_k N \times (\text{path length})$. Longer path → more work dissipated as heat.
>
> **(c)** **Conservative.** Work depends only on initial and final deformation $s_1, s_2$.
>
> **(d)** **Conservative.** Check: $\partial F_x/\partial y = 0 = \partial F_y/\partial x$. This is the gradient of $V = -\frac{3}{2}x^2 - y^2$.
>
> **(e)** **Nonconservative.** Drag always opposes motion, so work around a closed path is not zero.

---

## Q7: Potential Function for a Suspended Mass on a Spring

A mass $m$ hangs from a spring of stiffness $k$. Using a datum at the unstretched spring position, with $s$ positive downward:

**(a)** Write the total potential function $V(s)$.
**(b)** Find the equilibrium position by setting $dV/ds = 0$.

> [!success]- Solution
> **(a)** Taking positive $s$ downward from the unstretched position:
> - Gravitational: $V_g = -Ws = -mgs$ (below datum → negative)
> - Elastic: $V_e = \frac{1}{2}ks^2$
>
> $$V(s) = -mgs + \frac{1}{2}ks^2$$
>
> **(b)** At equilibrium: $\frac{dV}{ds} = -mg + ks = 0$
>
> $$s_{\text{eq}} = \frac{mg}{k}$$
>
> This is the **static deflection** — exactly what you'd get from a statics analysis ($ks = mg$). The potential energy method elegantly gives the same result.

---

## Q8: Comparing Work Methods

A 2-kg collar slides down a smooth vertical rod from $A$ (height 3 m) to $B$ (height 1 m). A spring ($k = 50$ N/m) is attached horizontally; its natural length is 0.5 m, and the horizontal distance to the rod is 0.5 m (so the spring is unstretched when the collar is at the spring attachment height).

At position $A$: the spring length is $\sqrt{0.5^2 + 2^2} = 2.06$ m, stretch $= 2.06 - 0.5 = 1.56$ m
At position $B$: the spring length is $\sqrt{0.5^2 + 0^2} = 0.5$ m, stretch $= 0$ m

**Calculate the work done by all conservative forces using potential energy.**

> [!success]- Solution
> **Datum at $B$** ($y = 0$ at height 1 m):
>
> **Position A** ($y_A = 2$ m above datum):
> $V_1 = V_g + V_e = mg(2) + \frac{1}{2}k(1.56)^2 = 2(9.81)(2) + \frac{1}{2}(50)(1.56)^2$
> $V_1 = 39.24 + 60.84 = 100.08$ J
>
> **Position B** ($y_B = 0$):
> $V_2 = mg(0) + \frac{1}{2}k(0)^2 = 0$ J
>
> **Work by conservative forces:**
> $U_{1-2} = V_1 - V_2 = 100.08 - 0 = 100.08$ J
>
> Both gravity and the spring do positive work (potential energy decreases).

---

## Q9: Why Datum Choice Doesn't Matter

Prove that for a 5-kg object falling from height 10 m to height 3 m, the work done by gravity is the same regardless of whether the datum is at:
- The ground ($y = 0$)
- Height 10 m ($y = 0$ at top)

> [!success]- Solution
> **Datum at ground:**
> $V_1 = 5(9.81)(10) = 490.5$ J, $V_2 = 5(9.81)(3) = 147.15$ J
> $U = V_1 - V_2 = 490.5 - 147.15 = 343.35$ J
>
> **Datum at height 10 m:**
> $V_1 = 5(9.81)(0) = 0$ J, $V_2 = 5(9.81)(-7) = -343.35$ J
> $U = V_1 - V_2 = 0 - (-343.35) = 343.35$ J ✓
>
> **Same answer!** The choice of datum changes individual $V$ values but never the difference $V_1 - V_2$.

---

## Q10: Conceptual — Energy Bar Charts

A ball is thrown upward from height $h = 0$ with speed $v_0$. Sketch the energy bar chart ($T$, $V_g$, and $E = T + V_g$) at:
1. Launch point ($h = 0$)
2. Halfway up
3. Maximum height
4. Back at $h = 0$ (falling)

> [!success]- Solution
> Using datum at $h = 0$:
>
> | Position | $T$ | $V_g$ | $E = T + V_g$ |
> |----------|-----|-------|---------------|
> | 1. Launch | $\frac{1}{2}mv_0^2$ (max) | $0$ | $\frac{1}{2}mv_0^2$ |
> | 2. Halfway | Medium | Medium | $\frac{1}{2}mv_0^2$ |
> | 3. Top | $0$ | $mgh_{\max}$ (max) | $\frac{1}{2}mv_0^2$ |
> | 4. Return | $\frac{1}{2}mv_0^2$ (max) | $0$ | $\frac{1}{2}mv_0^2$ |
>
> **Key observations:**
> - $E = T + V$ is **constant** throughout (no friction)
> - $T$ and $V_g$ trade back and forth
> - Speed at return = launch speed (same height)
> - This is [[05-Conservation-of-Energy/Concept-Notes|conservation of energy]] in action!

---

*Back to:* [[04-Conservative-Forces-Potential-Energy/Concept-Notes]] | [[00-Dashboard/Map-of-Content]]
