# ⚡ Principle of Work and Energy (§14.2–14.3)

> **Section:** 14.2–14.3 | **Key Equations:** 14-5 through 14-8
> **Prerequisites:** [[01-Work-of-a-Force/Concept-Notes]], Free-body diagrams, Kinematics

---

## The Big Equation

$$\boxed{T_1 + \sum U_{1-2} = T_2}$$

where $T = \frac{1}{2}mv^2$ is the **kinetic energy** of the particle.

> **In words:** The particle's initial kinetic energy **plus** the work done by all forces equals the particle's final kinetic energy.

This is an **integrated form** of Newton's second law ($F_t = ma_t$) using the kinematic relation $a_t = v\,dv/ds$.

---

## Kinetic Energy

$$T = \frac{1}{2}mv^2$$

| Property | Value |
|----------|-------|
| **Scalar or vector?** | Scalar |
| **Always positive?** | Yes (or zero) |
| **Units** | J (SI), ft·lb (FPS) |
| **Depends on direction?** | No — only speed $v$ matters |

---

## When to Use Work-Energy

This principle is the go-to method when a problem involves:

| Given | Find |
|-------|------|
| Forces + displacement | Final velocity |
| Forces + velocities | Displacement |
| Velocities + displacement | Unknown force |

> [!tip] Advantage over Newton's 2nd Law
> - No need to find acceleration as an intermediate step
> - Works directly with **velocity and displacement**
> - Especially useful when force varies with position

---

## Procedure for Analysis

### Step 1: Work (Free-Body Diagram)
1. Establish an inertial coordinate system
2. Draw a FBD to identify **all forces** acting on the particle
3. Determine which forces do work (eliminate those ⊥ to path)

### Step 2: Principle of Work and Energy
1. Write $T_1 + \sum U_{1-2} = T_2$
2. Compute $T_1 = \frac{1}{2}mv_1^2$ and $T_2 = \frac{1}{2}mv_2^2$
3. Compute work of each force using the appropriate formula from [[01-Work-of-a-Force/Concept-Notes]]

![Particle on path with resultant force](../images/ch14_pg209_img0.png)

---

## System of Particles (§14.3)

For a **system of particles**, the same equation applies:

$$\sum T_1 + \sum U_{1-2} = \sum T_2 \qquad \text{(Eq. 14-8)}$$

> [!note] Internal Forces
> - For a **rigid body** in translation: internal forces cancel in equal/opposite pairs → no net internal work
> - For **nonrigid bodies**: internal forces may do work (deformation, heat)

### Pulley/Cable Systems

When blocks are connected by cables:
1. Treat the **entire system** as one — cable tension becomes internal and cancels
2. Use kinematics to relate displacements and velocities: $s_A + n\,s_B = l$ → $\Delta s_A = -n\,\Delta s_B$ and $v_A = -n\,v_B$

---

## Work of Friction (Important!)

> [!warning] Friction is NOT Simply $-\mu_k N s$
> When a block slides distance $s$ on a rough surface:
> - $\mu_k N \cdot s$ accounts for **both** external friction work **and** internal energy (heat)
> - This is why friction is a **nonconservative** force
> - Use $\mu_k N \cdot s$ in the work-energy equation, but know it includes thermal losses

---

## Worked Examples from Hibbeler

### Example 14.2 — Car Braking on Incline

**Problem:** 3500-lb car going 20 ft/s down a 10° incline. Wheels lock ($\mu_k = 0.5$). Find skid distance $s$.

![Car on incline](../images/ch14_pg212_img0.png)

**Solution:**
$$T_1 + \sum U_{1-2} = T_2$$
$$\frac{1}{2}\left(\frac{3500}{32.2}\right)(20)^2 + 3500\sin10°\cdot s - 1723.4\,s = 0$$
$$s = 19.5 \text{ ft}$$

> **Key insight:** $T_2 = 0$ since the car stops. Weight does positive work (downhill). Friction does negative work.

### Example 14.3 — Variable Lifting Force

**Problem:** 2.50-Mg beam lifted by $F = (28 + 3s^2)$ kN. Find speed at $s = 3$ m from rest.

![Crane lifting beam](../images/ch14_pg213_img0.png)

**Solution:**
$$0 + \int_0^3 (28 + 3s^2)(10^3)\,ds - 2500(9.81)(3) = \frac{1}{2}(2500)v^2$$
$$v = 5.47 \text{ m/s}$$

### Example 14.5 — Water Slide

**Problem:** 40-kg boy starts from rest at height 7.5 m. Find speed at bottom and normal force.

**Solution:** Using $T_A + U_{A-B} = T_B$:
$$0 + 40(9.81)(7.5) = \frac{1}{2}(40)v_B^2 \implies v_B = 12.1 \text{ m/s}$$

Then use $\sum F_n = ma_n$ with $\rho = 6.667$ m to find $N_B = 1.28$ kN.

### Example 14.6 — Pulley System

**Problem:** Block A (10 kg) and Block B (100 kg) connected by cable. Find distance B travels to reach 2 m/s.

**Key steps:**
1. Treat as system → cable tension is internal
2. Kinematics: $s_A + 4s_B = l$ → $v_A = -4v_B$
3. Both weights do positive work (both move downward in assumed direction)

**Result:** $s_B = 0.883$ m

---

## Comparison: Work-Energy vs. Newton's 2nd Law

| Aspect | Work-Energy | Newton's 2nd Law |
|--------|------------|-----------------|
| **Variables** | Force, velocity, displacement | Force, acceleration |
| **Scalar or vector?** | Scalar | Vector |
| **Need acceleration?** | No | Yes |
| **Handles variable forces?** | Via integration | Also via integration |
| **Finds time?** | No (must combine with kinematics) | Yes (directly) |
| **Best for** | Finding $v$ given $F$ and $s$ | Finding $a$ or forces at a point |

---

## Related Topics

- [[01-Work-of-a-Force/Concept-Notes]] — How to calculate work of each force type
- [[03-Power-and-Efficiency/Concept-Notes]] — Rate of doing work
- [[05-Conservation-of-Energy/Concept-Notes]] — Special case when only conservative forces act
- [[00-Dashboard/Quick-Reference]] — All formulas

---

*Practice these concepts:* [[02-Principle-of-Work-and-Energy/Practice-Questions]]
