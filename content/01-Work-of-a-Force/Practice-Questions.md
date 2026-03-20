# 📝 Practice Questions — Work of a Force (§14.1)

> Test your understanding of work calculations. Fold open the callouts to reveal answers.
> **Tip:** Try each problem on paper before checking the solution.

---

## Q1: Constant Force at an Angle

A 20-kg crate is pulled 5 m along a horizontal floor by a rope with tension $T = 200$ N at $30°$ above the horizontal. The coefficient of kinetic friction is $\mu_k = 0.25$.

**Determine the work done by each force and the total work.**

> [!success]- Solution
> **FBD forces:** $T$, $W = 196.2$ N, $N$, $f_k = \mu_k N$
>
> **Normal force from equilibrium:**
> $N + T\sin30° - W = 0$
> $N = 196.2 - 200\sin30° = 96.2$ N
>
> **Work of each force:**
> - $U_T = T\cos30° \times 5 = 200(0.866)(5) = 866$ J ✅
> - $U_W = 0$ (no vertical displacement of crate)
> - $U_N = 0$ (⊥ to displacement)
> - $U_f = -\mu_k N \times 5 = -0.25(96.2)(5) = -120.3$ J
>
> **Total work:** $U_{\text{total}} = 866 - 120.3 = 745.7$ J

---

## Q2: Work of Weight

A 5-kg ball travels along a curved path from point $A$ (height 8 m) to point $B$ (height 3 m), then to point $C$ (height 6 m).

**(a)** Find the work done by weight from $A$ to $B$.
**(b)** Find the work done by weight from $A$ to $C$.
**(c)** Does the path shape matter?

> [!success]- Solution
> $W = 5(9.81) = 49.05$ N
>
> **(a)** $U_{A \to B} = -W(y_B - y_A) = -49.05(3 - 8) = +245.3$ J
> (Positive — ball moves down)
>
> **(b)** $U_{A \to C} = -W(y_C - y_A) = -49.05(6 - 8) = +98.1$ J
>
> **(c)** **No!** Work of weight depends only on vertical displacement $\Delta y$, regardless of the actual path. This is what makes weight a conservative force (see [[04-Conservative-Forces-Potential-Energy/Concept-Notes]]).

---

## Q3: Spring Work — Initially Compressed

A spring with $k = 500$ N/m is compressed 0.3 m from its natural length. A block is then pushed, further compressing the spring to 0.5 m from natural length.

**Find the work done by the spring force on the block.**

> [!success]- Solution
> Here $s_1 = 0.3$ m and $s_2 = 0.5$ m (both measured from natural length).
>
> $U_{1-2} = -\left(\frac{1}{2}ks_2^2 - \frac{1}{2}ks_1^2\right)$
>
> $= -\left[\frac{1}{2}(500)(0.5)^2 - \frac{1}{2}(500)(0.3)^2\right]$
>
> $= -(62.5 - 22.5) = -40$ J
>
> The work is **negative** because the spring force opposes the compression (spring pushes back while block moves further in).

---

## Q4: Variable Force

A force $F = (6s^2)$ N, where $s$ is in meters, acts on a particle. Calculate the work done as the particle moves from $s = 1$ m to $s = 3$ m.

> [!success]- Solution
> Since $F$ varies with $s$ and acts along the displacement ($\theta = 0$):
>
> $U_{1-2} = \int_1^3 6s^2 \, ds = 6 \cdot \frac{s^3}{3}\Big|_1^3 = 2(27 - 1) = 52$ J

---

## Q5: Spring — Stretch to Compression

A spring ($k = 200$ N/m, natural length = 0.4 m) is initially stretched to a total length of 0.6 m. The attached block then moves so the spring is compressed to a total length of 0.3 m.

**Find the work done by the spring on the block.**

> [!success]- Solution
> Convert to stretch/compression from natural length:
> - Initial: stretched by $s_1 = 0.6 - 0.4 = 0.2$ m
> - Final: compressed by $s_2 = 0.4 - 0.3 = 0.1$ m
>
> $U_{1-2} = -\left(\frac{1}{2}ks_2^2 - \frac{1}{2}ks_1^2\right)$
>
> $= -\left[\frac{1}{2}(200)(0.1)^2 - \frac{1}{2}(200)(0.2)^2\right]$
>
> $= -(1 - 4) = +3$ J
>
> **Positive** — the spring goes from more deformed to less deformed, so the spring force aids the motion.

---

## Q6: Inclined Plane with Multiple Forces

A 15-kg block slides 4 m down a smooth $45°$ incline under gravity alone (no applied force, no friction, no spring).

**(a)** What is the work done by weight?
**(b)** What is the work done by the normal force?
**(c)** What is the total work?

> [!success]- Solution
> **(a)** Vertical drop: $\Delta y = -4\sin45° = -2.83$ m (downward)
> $U_W = -W\Delta y = -(15 \times 9.81)(-2.83) = +416.3$ J ✅
>
> **(b)** $U_N = 0$ (normal force is ⊥ to displacement — always!)
>
> **(c)** $U_{\text{total}} = 416.3$ J
>
> Alternatively: $U_W = W\sin45° \times 4 = 147.15(0.707)(4) = 416.3$ J ✓

---

## Q7: Work from a Force–Displacement Graph

A force acting on a particle varies linearly from $F = 0$ at $s = 0$ to $F = 600$ N at $s = 3$ m, then remains constant at $600$ N from $s = 3$ m to $s = 5$ m. The force acts in the direction of displacement.

**Find the total work from $s = 0$ to $s = 5$ m.**

> [!success]- Solution
> The work is the **area under the $F$-$s$ curve**:
>
> **Region 1** ($s = 0$ to $3$ m): Triangle
> $U_1 = \frac{1}{2}(3)(600) = 900$ J
>
> **Region 2** ($s = 3$ to $5$ m): Rectangle
> $U_2 = 600 \times 2 = 1200$ J
>
> **Total:** $U = 900 + 1200 = 2100$ J

---

## Q8: Block on Incline with Spring (Hibbeler-Type)

A 5-kg block rests on a smooth $30°$ incline. A spring ($k = 100$ N/m) parallel to the incline is initially compressed 0.2 m. The block slides down the incline 0.8 m as the spring returns to its natural length and then stretches.

**(a)** Find the spring stretch/compression at the final position.
**(b)** Find the total work done by all forces.

> [!success]- Solution
> **(a)** Initial compression: $s_1 = 0.2$ m.
> Block moves 0.8 m down → spring goes from 0.2 m compression to $0.8 - 0.2 = 0.6$ m stretch.
> So $s_2 = 0.6$ m.
>
> **(b)** Work of each force:
> - **Weight:** $U_W = -W\Delta y = -(5 \times 9.81)(-0.8\sin30°) = +19.62$ J
> - **Spring:** $U_s = -[\frac{1}{2}(100)(0.6)^2 - \frac{1}{2}(100)(0.2)^2] = -(18 - 2) = -16$ J
> - **Normal:** $U_N = 0$
>
> **Total:** $U_{\text{total}} = 19.62 - 16 = 3.62$ J

---

## Q9: Conceptual — Zero Work Situations

Which of the following forces do **zero work**? Explain why.

(a) Normal force on a block sliding along a flat surface
(b) Tension in a string attached to a ball in circular motion (horizontal plane)
(c) A person pushing a wall that doesn't move
(d) Gravitational force on a satellite in a circular orbit

> [!success]- Solution
> **All of them do zero work!**
>
> (a) $N$ ⊥ to displacement → $\cos90° = 0$
> (b) Tension always points toward center, velocity is tangential → $\mathbf{T} \perp \mathbf{v}$
> (c) Zero displacement → $ds = 0$
> (d) Gravity points toward center, velocity is tangential → $\mathbf{F} \perp \mathbf{v}$

---

## Q10: Conceptual — Positive vs. Negative Work

For a block being pulled **up** a rough incline by a rope:

Classify the work of each force as positive, negative, or zero:
1. Tension $T$ (along incline, upward)
2. Weight $W$
3. Friction $f_k$
4. Normal force $N$

> [!success]- Solution
> 1. **Tension: Positive** — same direction as displacement (up the incline)
> 2. **Weight: Negative** — has a component opposing the upward displacement ($W\sin\theta$ acts down the incline)
> 3. **Friction: Negative** — always opposes direction of motion
> 4. **Normal: Zero** — perpendicular to displacement

---

*Back to:* [[01-Work-of-a-Force/Concept-Notes]] | [[00-Dashboard/Map-of-Content]]
