# 📝 Practice Questions — Principle of Work and Energy (§14.2–14.3)

> Apply $T_1 + \sum U_{1-2} = T_2$ to solve for velocities, displacements, and forces.
> Fold open the callouts to reveal answers.

---

## Q1: Block with Constant Applied Force

A 20-kg crate on a smooth horizontal surface starts from rest. A constant force $F = 100$ N is applied at $30°$ below the horizontal. Determine the crate's speed after it has moved 10 m.

> [!success]- Solution
> **FBD:** Forces are $F$, $W$, $N$. Only $F$ does work (weight and normal are ⊥ to horizontal displacement on a flat surface).
>
> $T_1 + \sum U_{1-2} = T_2$
>
> $0 + F\cos30°(10) = \frac{1}{2}(20)v^2$
>
> $100(0.866)(10) = 10v^2$
>
> $v = \sqrt{86.6} = 9.31$ m/s

---

## Q2: Car Braking (Hibbeler-Type)

A 1500-kg car traveling at 90 km/h applies brakes on a level road. If $\mu_k = 0.7$, determine the distance required to stop.

> [!success]- Solution
> Convert: $v_1 = 90 \text{ km/h} = 25 \text{ m/s}$, $v_2 = 0$
>
> $T_1 + \sum U_{1-2} = T_2$
>
> $\frac{1}{2}(1500)(25)^2 - \mu_k m g \cdot d = 0$
>
> $468{,}750 - 0.7(1500)(9.81)\,d = 0$
>
> $d = \frac{468{,}750}{10{,}300.5} = 45.5$ m

---

## Q3: Spring Launcher

A 2-kg block is held against a spring ($k = 800$ N/m) compressed 0.15 m on a smooth horizontal surface. When released, find the block's speed as it leaves the spring.

> [!success]- Solution
> Initial: block at rest, spring compressed $s_1 = 0.15$ m
> Final: spring at natural length ($s_2 = 0$), block moving at $v$
>
> $T_1 + \sum U_{1-2} = T_2$
>
> $0 + \left[-\left(\frac{1}{2}(800)(0)^2 - \frac{1}{2}(800)(0.15)^2\right)\right] = \frac{1}{2}(2)v^2$
>
> $0 + 9 = v^2$
>
> $v = 3$ m/s
>
> **Note:** Spring work is positive here because the spring force and displacement are in the same direction (spring pushes block outward as it decompresses).

---

## Q4: Block Sliding Down Rough Incline

A 10-kg block starts from rest and slides 5 m down a $30°$ incline with $\mu_k = 0.3$. Find the speed at the bottom.

> [!success]- Solution
> **Normal force equilibrium:** $N = mg\cos30° = 10(9.81)(0.866) = 84.96$ N
>
> **Work of each force:**
> - Weight: $U_W = mg\sin30°(5) = 10(9.81)(0.5)(5) = 245.25$ J
> - Friction: $U_f = -\mu_k N(5) = -0.3(84.96)(5) = -127.44$ J
> - Normal: $U_N = 0$
>
> $T_1 + \sum U_{1-2} = T_2$
>
> $0 + 245.25 - 127.44 = \frac{1}{2}(10)v^2$
>
> $v = \sqrt{23.56} = 4.85$ m/s

---

## Q5: Variable Lifting Force (Crane)

A 500-kg crate is lifted vertically from rest by a cable with force $F = (5000 + 200s)$ N, where $s$ is the height in meters. Find the speed at $s = 4$ m.

> [!success]- Solution
> $T_1 + \sum U_{1-2} = T_2$
>
> $0 + \int_0^4 (5000 + 200s)\,ds - mg(4) = \frac{1}{2}(500)v^2$
>
> $\left[5000s + 100s^2\right]_0^4 - 500(9.81)(4) = 250v^2$
>
> $(20000 + 1600) - 19620 = 250v^2$
>
> $1980 = 250v^2$
>
> $v = \sqrt{7.92} = 2.81$ m/s

---

## Q6: Pulley System — Two Blocks

Block A (mass 15 kg) hangs vertically. Block B (mass 25 kg) sits on a smooth horizontal surface. They are connected by an inextensible cable over a frictionless pulley. Both start from rest.

**Find the speed of each block after A has descended 2 m.**

> [!success]- Solution
> **Kinematics:** Since the cable is inextensible, $v_A = v_B = v$ and $s_A = s_B = 2$ m.
>
> **System approach** (cable tension is internal):
>
> $T_1 + \sum U_{1-2} = T_2$
>
> $0 + W_A(2) - 0 = \frac{1}{2}m_A v^2 + \frac{1}{2}m_B v^2$
>
> (Only $W_A$ does work — $W_B$ and $N_B$ are ⊥ to $B$'s horizontal displacement)
>
> $15(9.81)(2) = \frac{1}{2}(15 + 25)v^2$
>
> $294.3 = 20v^2$
>
> $v = 3.84$ m/s (both blocks)

---

## Q7: Roller Coaster — Height and Speed

A 700-kg roller coaster car starts from rest at the top of a hill of height $h = 40$ m. At the bottom of the hill, the track curves upward with radius $\rho = 20$ m. Neglect friction.

**(a)** Find the car's speed at the bottom.
**(b)** Find the normal force on the car at the bottom.

> [!success]- Solution
> **(a)** Using work-energy (or conservation of energy since only gravity does work):
>
> $0 + mgh = \frac{1}{2}mv^2$
>
> $v = \sqrt{2gh} = \sqrt{2(9.81)(40)} = 28.0$ m/s
>
> **(b)** At the bottom, the car is in circular motion:
>
> $\sum F_n = ma_n: \quad N - mg = m\frac{v^2}{\rho}$
>
> $N = m\left(g + \frac{v^2}{\rho}\right) = 700\left(9.81 + \frac{(28.0)^2}{20}\right)$
>
> $N = 700(9.81 + 39.2) = 34{,}307$ N $= 34.3$ kN
>
> This is $N/(mg) = 5.0$ times the car's weight — hence the "5g" feeling!

---

## Q8: Block Hits Spring

A 3-kg block slides along a smooth horizontal surface at 4 m/s and hits a spring ($k = 600$ N/m). Determine the maximum compression of the spring.

> [!success]- Solution
> At maximum compression, the block's velocity is **zero** (momentarily stops).
>
> $T_1 + \sum U_{1-2} = T_2$
>
> $\frac{1}{2}(3)(4)^2 + \left[-\frac{1}{2}(600)s^2\right] = 0$
>
> $24 = 300s^2$
>
> $s = \sqrt{0.08} = 0.283$ m

---

## Q9: Block on Curved Surface

A 2-kg block is released from rest at the top of a smooth quarter-circle ramp of radius $R = 1.5$ m. Determine:
**(a)** The speed at the bottom
**(b)** The normal force at the bottom

> [!success]- Solution
> **(a)** Vertical drop = $R = 1.5$ m
>
> $0 + mg(R) = \frac{1}{2}mv^2$
>
> $v = \sqrt{2gR} = \sqrt{2(9.81)(1.5)} = 5.42$ m/s
>
> **(b)** At the bottom (circular path, radius $R$):
>
> $N - mg = m\frac{v^2}{R}$
>
> $N = m\left(g + \frac{v^2}{R}\right) = 2\left(9.81 + \frac{29.4}{1.5}\right) = 2(9.81 + 19.62) = 58.9$ N
>
> This is $3mg$ — the block feels 3 times its weight!

---

## Q10: System of Blocks on Inclines

Block A (60 lb) sits on a smooth $30°$ incline and Block B (40 lb) sits on a smooth $60°$ incline on the opposite side, connected by a cable over a pulley at the top. Both start from rest.

**Determine the speed of each block after moving 2 ft.**

> [!success]- Solution
> Since the cable is inextensible, both blocks move 2 ft and have the same speed $v$.
>
> **System approach:**
>
> $T_1 + \sum U_{1-2} = T_2$
>
> $0 + W_A\sin30°(2) - W_B\sin60°(2) = \frac{1}{2}\frac{W_A}{g}v^2 + \frac{1}{2}\frac{W_B}{g}v^2$
>
> Block A moves **down** its incline (positive work by gravity component), Block B moves **up** (negative work).
>
> $60\sin30°(2) - 40\sin60°(2) = \frac{1}{2}\frac{(60 + 40)}{32.2}v^2$
>
> $60 - 69.28 = 1.553v^2$
>
> Since the result is negative, Block A cannot move down — Block B's weight component is larger!
>
> **Reverse:** B moves down its incline, A moves up:
>
> $40\sin60°(2) - 60\sin30°(2) = 1.553v^2$
>
> $69.28 - 60 = 1.553v^2$
>
> $v = \sqrt{5.97} = 2.44$ ft/s

---

*Back to:* [[02-Principle-of-Work-and-Energy/Concept-Notes]] | [[00-Dashboard/Map-of-Content]]
