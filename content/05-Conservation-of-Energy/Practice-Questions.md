# 📝 Practice Questions — Conservation of Energy (§14.6)

> Practice applying $T_1 + V_1 = T_2 + V_2$ to gravity, springs, and combined systems.
> Fold open callouts to reveal answers.

---

## Q1: Free Fall — Speed from Height

A 3-kg ball is dropped from rest at a height of 8 m above the ground.

**(a)** Find its speed just before hitting the ground.
**(b)** At what height is its speed 10 m/s?

> [!success]- Solution
> Datum at ground level.
>
> **(a)** $T_1 + V_1 = T_2 + V_2$
>
> $0 + mgh = \frac{1}{2}mv^2 + 0$
>
> $v = \sqrt{2gh} = \sqrt{2(9.81)(8)} = 12.53$ m/s
>
> **(b)** $0 + mg(8) = \frac{1}{2}m(10)^2 + mg\,y_2$
>
> $9.81(8) = \frac{1}{2}(100) + 9.81\,y_2$
>
> $y_2 = \frac{78.48 - 50}{9.81} = 2.90$ m above ground
>
> **Note:** Mass cancels in both parts — the answer is independent of mass!

---

## Q2: Pendulum — Speed at Lowest Point

A simple pendulum has length $L = 1.2$ m. It is released from rest when the cord makes $\theta = 60°$ with the vertical.

**Find the speed of the bob at the lowest point of the swing.**

> [!success]- Solution
> Datum at the lowest point.
>
> Height of bob above datum at release: $h = L - L\cos\theta = L(1 - \cos 60°) = 1.2(1 - 0.5) = 0.6$ m
>
> $T_1 + V_1 = T_2 + V_2$
>
> $0 + mg(0.6) = \frac{1}{2}mv_2^2 + 0$
>
> $v_2 = \sqrt{2(9.81)(0.6)} = 3.43$ m/s
>
> **Key:** The height is $L(1 - \cos\theta)$, not $L\sin\theta$. Sketch the geometry to verify!

---

## Q3: Spring-Block on a Smooth Floor

A 4-kg block slides on a smooth horizontal surface with a speed of 5 m/s and strikes a spring ($k = 800$ N/m) that is attached to a wall.

**(a)** Find the maximum compression of the spring.
**(b)** Find the block's speed when the spring is compressed by 0.2 m.

> [!success]- Solution
> No gravity change (horizontal), so $V_g$ cancels. Only elastic PE changes.
>
> **(a)** At max compression, $v_2 = 0$:
>
> $\frac{1}{2}mv_1^2 + 0 = 0 + \frac{1}{2}ks_{\max}^2$
>
> $\frac{1}{2}(4)(5)^2 = \frac{1}{2}(800)s_{\max}^2$
>
> $s_{\max} = \sqrt{\frac{4 \times 25}{800}} = 0.354$ m
>
> **(b)** At $s = 0.2$ m:
>
> $\frac{1}{2}(4)(5)^2 = \frac{1}{2}(4)v_2^2 + \frac{1}{2}(800)(0.2)^2$
>
> $50 = 2v_2^2 + 16$
>
> $v_2 = \sqrt{\frac{34}{2}} = 4.12$ m/s

---

## Q4: Roller Coaster Loop — Minimum Speed

A cart ($m = 500$ kg) travels on a frictionless track with a circular loop of radius $r = 10$ m. The cart starts from rest at height $h$ above the bottom of the loop.

**(a)** What minimum speed must the cart have at the **top** of the loop to maintain contact?
**(b)** What minimum starting height $h$ is required?

> [!success]- Solution
> **(a)** At the top of the loop, the centripetal acceleration must be at least $g$ (when $N = 0$):
>
> $mg = \frac{mv_{\text{top}}^2}{r} \implies v_{\text{top, min}} = \sqrt{gr} = \sqrt{9.81 \times 10} = 9.90$ m/s
>
> **(b)** Datum at bottom of loop. Top of loop is at height $2r = 20$ m.
>
> $T_1 + V_1 = T_{\text{top}} + V_{\text{top}}$
>
> $0 + mgh = \frac{1}{2}mv_{\text{top}}^2 + mg(2r)$
>
> $gh = \frac{1}{2}gr + 2gr = \frac{5}{2}gr$
>
> $h = \frac{5}{2}r = \frac{5}{2}(10) = 25$ m
>
> **Physical meaning:** You need to start at $2.5r$, not just $2r$, because you need kinetic energy at the top to maintain contact. This is why real roller coasters start well above the loop height.

---

## Q5: Inclined Plane with Spring at Bottom

A 5-kg block starts from rest and slides down a smooth 30° incline. It travels 2 m along the incline before contacting a spring ($k = 1000$ N/m) at the base. Find the maximum compression of the spring.

> [!success]- Solution
> Datum at the spring's natural length position. The block descends a total distance of $(2 + s)$ along the incline, so vertical drop = $(2 + s)\sin 30°$.
>
> $T_1 + V_1 = T_2 + V_2$
>
> $0 + mg(2 + s)\sin 30° = 0 + \frac{1}{2}ks^2$
>
> $5(9.81)(2 + s)(0.5) = \frac{1}{2}(1000)s^2$
>
> $24.525(2 + s) = 500s^2$
>
> $500s^2 - 24.525s - 49.05 = 0$
>
> Using the quadratic formula:
>
> $s = \frac{24.525 + \sqrt{24.525^2 + 4(500)(49.05)}}{2(500)} = \frac{24.525 + \sqrt{601.48 + 98100}}{1000}$
>
> $s = \frac{24.525 + 314.0}{1000} = 0.339$ m
>
> **Key insight:** Don't forget the extra height $(s\sin 30°)$ the block descends while compressing the spring!

---

## Q6: Bungee Jump — Maximum Extension

A 60-kg person steps off a platform. A bungee cord of natural length 15 m and stiffness $k = 80$ N/m is attached to their ankles.

**(a)** How far below the platform does the person fall before momentarily stopping?
**(b)** What is their maximum speed and where does it occur?

> [!success]- Solution
> Datum at the platform. The person free-falls 15 m, then the cord stretches by $s$.
>
> **(a)** Total fall distance = $15 + s$. At the lowest point, $v = 0$:
>
> $0 + 0 = 0 + mg(-(15 + s)) + \frac{1}{2}ks^2$
>
> $mg(15 + s) = \frac{1}{2}ks^2$
>
> $60(9.81)(15 + s) = \frac{1}{2}(80)s^2$
>
> $40s^2 - 588.6s - 8829 = 0$
>
> $s = \frac{588.6 + \sqrt{588.6^2 + 4(40)(8829)}}{80} = \frac{588.6 + \sqrt{346530 + 1412640}}{80}$
>
> $s = \frac{588.6 + 1326.2}{80} = 23.94$ m
>
> Total distance below platform = $15 + 23.94 = 38.9$ m
>
> **(b)** Maximum speed occurs where acceleration = 0, i.e., where the net force is zero. Once the cord engages ($s > 0$):
>
> $mg = ks \implies s = \frac{mg}{k} = \frac{60(9.81)}{80} = 7.36$ m (below cord engagement)
>
> At this point, total fall = $15 + 7.36 = 22.36$ m below platform:
>
> $0 + 0 = \frac{1}{2}mv_{\max}^2 + mg(-22.36) + \frac{1}{2}k(7.36)^2$
>
> $\frac{1}{2}(60)v_{\max}^2 = 60(9.81)(22.36) - \frac{1}{2}(80)(7.36)^2$
>
> $30v_{\max}^2 = 13159 - 2164 = 10995$
>
> $v_{\max} = 19.14$ m/s (≈ 69 km/h)

---

## Q7: Two-Spring System

A 1-kg block is placed between two horizontal springs on a smooth surface. Spring A ($k_A = 500$ N/m) is compressed by 0.1 m. Spring B ($k_B = 300$ N/m) is at its natural length. The block is released.

**Find the maximum compression of spring B.**

> [!success]- Solution
> Horizontal surface → no change in $V_g$.
>
> Position 1: Block at rest, spring A compressed by $s_A = 0.1$ m, spring B undeformed.
> Position 2: Block at rest (max compression of B), spring A at natural length, spring B compressed by $s_B$.
>
> $T_1 + V_1 = T_2 + V_2$
>
> $0 + \frac{1}{2}k_A s_A^2 = 0 + \frac{1}{2}k_B s_B^2$
>
> $\frac{1}{2}(500)(0.1)^2 = \frac{1}{2}(300)s_B^2$
>
> $2.5 = 150\,s_B^2$
>
> $s_B = \sqrt{\frac{2.5}{150}} = 0.129$ m
>
> **Note:** The stiffer spring stores the same energy in a smaller deformation. Energy transfers completely because the surface is frictionless.

---

## Q8: Conceptual — Energy Conservation Applicability

For each scenario, state whether you should use **Conservation of Energy** ($T_1 + V_1 = T_2 + V_2$) or the **Work-Energy Principle** ($T_1 + \sum U_{1-2} = T_2$). Briefly explain.

**(a)** A ball slides down a frictionless ramp.
**(b)** A crate is pushed across a rough floor by a constant force.
**(c)** A block oscillates on a smooth surface attached to a spring.
**(d)** A car brakes to a stop on level road.
**(e)** A pendulum swings with negligible air resistance.

> [!success]- Solution
> **(a)** **Conservation of Energy.** Only gravity does work; the ramp normal force is ⊥ to motion.
>
> **(b)** **Work-Energy Principle.** The applied force and friction are both nonconservative. Must include work of all forces.
>
> **(c)** **Conservation of Energy.** Only the spring (conservative) does work. The normal force and weight cancel vertically.
>
> **(d)** **Work-Energy Principle.** Braking force (friction) is nonconservative. $T_1 + U_{\text{friction}} = 0$.
>
> **(e)** **Conservation of Energy.** Only gravity does work; the cord tension is ⊥ to the path.

---

## Q9: Vertical Spring — Block Dropped onto Spring

A 2-kg block is held at rest and then **dropped** from a height of 0.5 m above the top of a vertical spring ($k = 1500$ N/m). Find the maximum compression of the spring.

> [!success]- Solution
> Datum at the top of the uncompressed spring.
>
> Position 1: Block at rest, $y_1 = 0.5$ m, spring undeformed.
> Position 2: Block momentarily at rest, $y_2 = -s$ (below datum), spring compressed by $s$.
>
> $T_1 + V_1 = T_2 + V_2$
>
> $0 + mg(0.5) + 0 = 0 + mg(-s) + \frac{1}{2}ks^2$
>
> $mg(0.5 + s) = \frac{1}{2}ks^2$
>
> $2(9.81)(0.5 + s) = \frac{1}{2}(1500)s^2$
>
> $750s^2 - 19.62s - 9.81 = 0$
>
> $s = \frac{19.62 + \sqrt{19.62^2 + 4(750)(9.81)}}{2(750)} = \frac{19.62 + \sqrt{384.9 + 29430}}{1500}$
>
> $s = \frac{19.62 + 172.6}{1500} = 0.128$ m
>
> **Common error:** Students often forget that the block continues to descend by $s$ after contacting the spring, gaining additional $mgs$ of gravitational PE.

---

## Q10: Modified Conservation — Rough Surface with Spring

A 3-kg block has a speed of 6 m/s on a horizontal surface. It encounters a rough patch ($\mu_k = 0.3$, length $d = 1$ m) before hitting a spring ($k = 900$ N/m). The surface is smooth everywhere except the rough patch.

**Find the maximum compression of the spring.**

> [!success]- Solution
> Since friction is present, use the **modified** form:
>
> $T_1 + V_1 + (U_{1-2})_{\text{friction}} = T_2 + V_2$
>
> Friction work: $U_f = -\mu_k m g \cdot d = -0.3(3)(9.81)(1) = -8.829$ J
>
> Note: the rough patch ends before the spring, so friction does not act during compression.
>
> $\frac{1}{2}(3)(6)^2 + 0 + (-8.829) = 0 + \frac{1}{2}(900)s^2$
>
> $54 - 8.829 = 450s^2$
>
> $s = \sqrt{\frac{45.17}{450}} = 0.317$ m
>
> **Comparison:** Without friction, $s = \sqrt{54/450} = 0.346$ m. Friction reduces the maximum compression by about 8%.

---

## Q11: Conceptual Multiple Choice

A ball swings on a string from point $A$ to point $B$ along a circular arc. No friction. Which statement is **TRUE**?

**(a)** The tension in the string does positive work
**(b)** The speed at $B$ depends on the mass of the ball
**(c)** The total mechanical energy at $A$ equals the total mechanical energy at $B$
**(d)** The ball's kinetic energy is the same at $A$ and $B$

> [!success]- Solution
> **(c) is TRUE.** Only gravity (conservative) does work. Tension is perpendicular to the path and does zero work. Therefore $T_A + V_A = T_B + V_B$.
>
> - **(a)** False — tension ⊥ velocity → zero work
> - **(b)** False — mass cancels in the conservation equation
> - **(d)** False — KE changes as PE changes (unless $A$ and $B$ are at the same height)

---

*Back to:* [[05-Conservation-of-Energy/Concept-Notes]] | [[00-Dashboard/Map-of-Content]]
