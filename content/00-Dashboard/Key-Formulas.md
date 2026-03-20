# 🔢 Key Formulas — Chapter 14 (Detailed)

> Derivations, sign conventions, and guidance on when to apply each formula.

---

## 14.1 — Work of a Force

### General Definition

The work done by force $\mathbf{F}$ as a particle moves along path $s$ from position 1 to position 2:

$$U_{1-2} = \int_{\mathbf{r}_1}^{\mathbf{r}_2} \mathbf{F} \cdot d\mathbf{r} = \int_{s_1}^{s_2} F\cos\theta \, ds \qquad \text{(Eq. 14-1)}$$

- $\theta$ = angle between force $\mathbf{F}$ and displacement $d\mathbf{r}$
- $0 \leq \theta < 90°$ → **positive work** (force aids motion)
- $90° < \theta \leq 180°$ → **negative work** (force opposes motion)
- $\theta = 90°$ → **zero work** (force ⊥ to displacement)

### Work of a Constant Force

$$U_{1-2} = F_c \cos\theta\,(s_2 - s_1) \qquad \text{(Eq. 14-2)}$$

> [!example] Towing a crate at angle $\phi$ up an incline
> $U_T = (T\cos\phi)\,s$, where $s$ is displacement along the incline.

### Work of Weight

$$U_{1-2} = -W\,\Delta y = -W(y_2 - y_1) \qquad \text{(Eq. 14-3)}$$

| Direction of Motion | $\Delta y$ | Work $U_W$ |
|--------------------|----|---------|
| Particle moves **up** | $+$ | **Negative** |
| Particle moves **down** | $-$ | **Positive** |

> **Key insight:** Work of weight depends ONLY on vertical displacement — path doesn't matter.

### Work of a Spring Force

$$U_{1-2} = -\left(\frac{1}{2}ks_2^2 - \frac{1}{2}ks_1^2\right) \qquad \text{(Eq. 14-4)}$$

where $s_1$, $s_2$ = stretch or compression measured from the spring's **natural (unstretched) length**.

> [!warning] Sign Check
> If the spring force and displacement are in the **same** direction → positive work.
> If **opposite** → negative work.
> The formula automatically handles this through $s_1$ and $s_2$ values.

![Spring force diagram](../images/ch14_pg206_img0.png)

---

## 14.2 — Kinetic Energy and the Work-Energy Theorem

### Kinetic Energy

$$T = \frac{1}{2}mv^2$$

- Always **positive** (or zero)
- Units: J (SI) or ft·lb (FPS)
- Depends on **speed** $v$, not velocity direction

### Principle of Work and Energy

$$T_1 + \sum U_{1-2} = T_2 \qquad \text{(Eq. 14-7)}$$

> [!tip] Procedure
> 1. Draw FBD at positions 1 and 2
> 2. Identify all forces that do work along the path
> 3. Calculate work of each force ($+$ or $-$)
> 4. Apply $T_1 + \sum U_{1-2} = T_2$

### For a System of Particles (§14.3)

Same equation applies:

$$\sum T_1 + \sum U_{1-2} = \sum T_2 \qquad \text{(Eq. 14-8)}$$

For rigid body translation, internal forces cancel in pairs.

> [!warning] Work of Friction
> When a block slides distance $s$ against kinetic friction $\mu_k N$:
> - The term $\mu_k N \cdot s$ represents **both** external work and internal energy (heat)
> - Use it in the work-energy equation, but understand it's not purely mechanical work

---

## 14.4 — Power and Efficiency

### Power

$$P = \frac{dU}{dt} = \mathbf{F} \cdot \mathbf{v} = Fv\cos\theta \qquad \text{(Eqs. 14-9, 14-10)}$$

### Efficiency

$$\varepsilon = \frac{P_{\text{output}}}{P_{\text{input}}} = \frac{\text{energy output}}{\text{energy input}} \qquad \text{(Eqs. 14-11, 14-12)}$$

Always $\varepsilon < 1$ due to friction and other losses.

**Rearranged:** $P_{\text{input}} = \dfrac{P_{\text{output}}}{\varepsilon}$

### Unit Conversions

| Quantity | SI | FPS |
|----------|-----|------|
| Work | J = N·m | ft·lb |
| Power | W = J/s | hp = 550 ft·lb/s |
| Conversion | 1 hp = 746 W | — |

---

## 14.5 — Potential Energy

### Gravitational Potential Energy

$$V_g = Wy \qquad \text{(Eq. 14-13)}$$

- $y$ = height above chosen datum (positive upward)
- Above datum → $V_g > 0$
- Below datum → $V_g < 0$

### Elastic Potential Energy

$$V_e = \frac{1}{2}ks^2 \qquad \text{(Eq. 14-14)}$$

- $s$ = stretch or compression from natural length
- **Always positive** (spring always has capacity to do work when returning to natural length)

### Total Potential Energy

$$V = V_g + V_e \qquad \text{(Eq. 14-15)}$$

### Work by Conservative Forces

$$U_{1-2} = V_1 - V_2 \qquad \text{(Eq. 14-16)}$$

> This is the key that bridges work-energy and conservation of energy.

---

## 14.6 — Conservation of Energy

### General Form (with nonconservative forces)

$$T_1 + V_1 + (U_{1-2})_{\text{noncons.}} = T_2 + V_2 \qquad \text{(Eq. 14-20)}$$

### Pure Conservation (only conservative forces)

$$\boxed{T_1 + V_1 = T_2 + V_2} \qquad \text{(Eq. 14-21)}$$

Equivalently: $E = T + V = \text{constant}$

> [!tip] When to Use Conservation of Energy vs. Work-Energy
> - **Conservation of Energy** is simpler — you only need positions 1 and 2 (no path integration)
> - But it **only works** when all forces doing work are conservative
> - If friction is present → must use **Work-Energy** principle instead

---

## 🧮 Comparison Table

| Method | Equation | When to Use | Handles Friction? |
|--------|----------|-------------|-------------------|
| Work-Energy | $T_1 + \sum U_{1-2} = T_2$ | Force, velocity, displacement problems | ✅ Yes |
| Conservation of Energy | $T_1 + V_1 = T_2 + V_2$ | Only conservative forces | ❌ No |
| Power | $P = \mathbf{F} \cdot \mathbf{v}$ | Rate of doing work | N/A |

---

*See also:* [[00-Dashboard/Quick-Reference]] for a condensed formula sheet | [[00-Dashboard/Map-of-Content]]
