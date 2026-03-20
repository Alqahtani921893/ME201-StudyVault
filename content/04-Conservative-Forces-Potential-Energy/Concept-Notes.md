# 🔋 Conservative Forces and Potential Energy (§14.5)

> **Section:** 14.5 | **Key Equations:** 14-13 through 14-19
> **Prerequisites:** [[01-Work-of-a-Force/Concept-Notes]], [[02-Principle-of-Work-and-Energy/Concept-Notes]]

---

## Conservative vs. Nonconservative Forces

### Conservative Force
A force whose work is **independent of the path** — it depends only on the initial and final positions.

| Conservative Forces | Why? |
|-------------------|------|
| **Weight (gravity)** | Work = $-W\Delta y$, depends only on vertical displacement |
| **Spring force** | Work depends only on initial and final stretch/compression |
| **Gravitational attraction** ($F = GMm/r^2$) | Depends only on radial distance $r$ |

### Nonconservative Force
A force whose work **depends on the path** taken.

| Nonconservative Forces | Why? |
|----------------------|------|
| **Friction** | Longer path → more work dissipated as heat |
| **Applied forces** (in general) | Work depends on actual displacement path |
| **Air resistance** | Path-dependent energy dissipation |

> [!tip] Quick Test for Conservative Force
> If a force can be written as $\mathbf{F} = -\nabla V$ for some scalar function $V$, it's conservative.
> Equivalently: the work done around any closed path is zero.

---

## Energy — The Capacity for Doing Work

| Energy Type | Source | Formula |
|-------------|--------|---------|
| **Kinetic** ($T$) | Motion of particle | $T = \frac{1}{2}mv^2$ |
| **Potential** ($V$) | Position of particle | $V = V_g + V_e$ |
| **Gravitational Potential** ($V_g$) | Height above datum | $V_g = Wy$ |
| **Elastic Potential** ($V_e$) | Spring deformation | $V_e = \frac{1}{2}ks^2$ |

---

## Gravitational Potential Energy

$$\boxed{V_g = Wy} \qquad \text{(Eq. 14-13)}$$

![Gravitational potential energy diagram](../images/ch14_pg237_img0.png)

| Position | $y$ | $V_g$ |
|----------|-----|-------|
| Above datum | $+$ | $+$ (capacity to do positive work falling to datum) |
| At datum | $0$ | $0$ |
| Below datum | $-$ | $-$ (must do work to bring back up to datum) |

> [!warning] Datum Choice
> The datum is **arbitrary** — choose it to simplify calculations. Common choices:
> - Ground level
> - Lowest point on the path
> - Initial or final position of the particle

---

## Elastic Potential Energy

$$\boxed{V_e = \frac{1}{2}ks^2} \qquad \text{(Eq. 14-14)}$$

![Elastic potential energy diagram](../images/ch14_pg238_img0.png)

| Property | Value |
|----------|-------|
| **Always positive** | Yes — whether stretched or compressed |
| **$s$ measured from** | Unstretched (natural) length |
| **At natural length** | $V_e = 0$ |

> **Physical meaning:** A deformed spring always has the capacity to do positive work when returning to its natural length.

---

## Total Potential Energy (Potential Function)

$$V = V_g + V_e = Wy + \frac{1}{2}ks^2 \qquad \text{(Eq. 14-15)}$$

### Work of Conservative Forces

$$U_{1-2} = V_1 - V_2 \qquad \text{(Eq. 14-16)}$$

> [!note] Sign Logic
> - If $V_1 > V_2$ (potential decreases) → positive work done by conservative forces
> - If $V_1 < V_2$ (potential increases) → negative work done by conservative forces
> - This is the **bridge** between work-energy and conservation of energy!

---

## The Gradient Relationship (Advanced)

A conservative force can be expressed as the negative gradient of its potential function:

$$\mathbf{F} = -\nabla V = -\frac{\partial V}{\partial x}\mathbf{i} - \frac{\partial V}{\partial y}\mathbf{j} - \frac{\partial V}{\partial z}\mathbf{k} \qquad \text{(Eq. 14-19)}$$

### Verification for Weight
$V_g = Wy$, so:
$$F_y = -\frac{\partial}{\partial y}(Wy) = -W$$

The negative sign confirms $W$ acts **downward** (opposite to positive $y$). ✓

### Verification for Spring
$V_e = \frac{1}{2}ks^2$, so:
$$F_s = -\frac{\partial}{\partial s}\left(\frac{1}{2}ks^2\right) = -ks$$

The negative sign confirms the spring force opposes deformation. ✓

---

## Comparison Table: Work Calculation Methods

| Method | Formula | When to Use |
|--------|---------|-------------|
| **Direct work** (§14.1) | $U = \int F\cos\theta\,ds$ | Any force |
| **Potential energy** (§14.5) | $U = V_1 - V_2$ | Only conservative forces |

> Using potential energy is often **easier** because you only need the positions at points 1 and 2 — no path integration needed!

---

## Key Insight: Why This Matters

The concept of potential energy leads directly to **conservation of energy** (§14.6). Since:
$$\sum U_{1-2} = V_1 - V_2 \quad \text{(for conservative forces)}$$

Substituting into the work-energy principle $T_1 + \sum U_{1-2} = T_2$:

$$T_1 + V_1 - V_2 = T_2$$

$$\boxed{T_1 + V_1 = T_2 + V_2}$$

This is the [[05-Conservation-of-Energy/Concept-Notes|conservation of energy equation]].

---

## Common Mistakes

> [!danger] Watch Out!
> 1. **Confusing $s$ (spring deformation) with displacement** — $s$ is always from the natural length
> 2. **Forgetting the datum** — $V_g$ depends on datum choice; always state your datum
> 3. **Assuming all forces are conservative** — friction is NOT conservative
> 4. **Double-counting** — don't include both the work of a spring AND its potential energy; use one method or the other
> 5. **Wrong sign on $V_g$** — if the particle is below the datum, $y < 0$, so $V_g < 0$

---

## Related Topics

- [[01-Work-of-a-Force/Concept-Notes]] — Direct work calculations (alternative to potential energy)
- [[05-Conservation-of-Energy/Concept-Notes]] — Applying $T_1 + V_1 = T_2 + V_2$
- [[00-Dashboard/Key-Formulas]] — All formulas

---

*Practice these concepts:* [[04-Conservative-Forces-Potential-Energy/Practice-Questions]]
