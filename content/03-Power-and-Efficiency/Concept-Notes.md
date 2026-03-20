# ⚙️ Power and Efficiency (§14.4)

> **Section:** 14.4 | **Key Equations:** 14-9 through 14-12
> **Prerequisites:** [[01-Work-of-a-Force/Concept-Notes]], [[02-Principle-of-Work-and-Energy/Concept-Notes]]

---

## Power — Definition

**Power** is the rate of doing work. It answers: *how fast* is energy being transferred?

$$P = \frac{dU}{dt} \qquad \text{(Eq. 14-9)}$$

Since $dU = \mathbf{F} \cdot d\mathbf{r}$:

$$\boxed{P = \mathbf{F} \cdot \mathbf{v} = Fv\cos\theta} \qquad \text{(Eq. 14-10)}$$

where $\mathbf{v}$ is the velocity of the point where force $\mathbf{F}$ is applied.

> [!note] Power is a scalar
> Power can be positive (force adds energy) or negative (force removes energy).

---

## Units of Power

| System | Unit | Definition |
|--------|------|------------|
| SI | **watt (W)** | $1 \text{ W} = 1 \text{ J/s} = 1 \text{ N·m/s}$ |
| FPS | **horsepower (hp)** | $1 \text{ hp} = 550 \text{ ft·lb/s}$ |
| Conversion | | $1 \text{ hp} = 746 \text{ W}$ |

> **Average power:** $P_{\text{avg}} = \frac{\Delta U}{\Delta t} = \frac{U}{\Delta t}$
>
> **Instantaneous power:** $P = \mathbf{F} \cdot \mathbf{v}$ at a specific instant

---

## Efficiency

$$\boxed{\varepsilon = \frac{P_{\text{output}}}{P_{\text{input}}} = \frac{\text{energy output}}{\text{energy input}}} \qquad \text{(Eqs. 14-11, 14-12)}$$

| Property | Value |
|----------|-------|
| Range | $0 < \varepsilon < 1$ |
| Why always < 1? | Friction losses in machine components |
| Typical motor | 0.60 – 0.95 |

**Rearranged forms:**
- $P_{\text{input}} = \dfrac{P_{\text{output}}}{\varepsilon}$
- $P_{\text{output}} = \varepsilon \cdot P_{\text{input}}$

---

## Procedure for Analysis

1. **Identify the external force** $\mathbf{F}$ causing the motion (developed by motor/engine)
2. **If accelerating:** Draw FBD and apply $\mathbf{F} = m\mathbf{a}$ to find $F$
3. **Find velocity** $\mathbf{v}$ at the point where $F$ is applied
4. **Calculate power:** $P = \mathbf{F} \cdot \mathbf{v} = Fv\cos\theta$
5. **Apply efficiency** if motor/engine is involved: $P_{\text{input}} = P_{\text{output}} / \varepsilon$

![Power of a force — force and velocity](../images/ch14_pg229_img0.png)

---

## Worked Examples from Hibbeler

### Example 14.7 — Man Pushing Crate

**Problem:** A man pushes a 50-kg crate with $F = 150$ N at an angle (3-4-5 triangle). Find power at $t = 4$ s. $\mu_k = 0.2$, starts from rest.

**Solution:**
1. From FBD: $N = 580.5$ N, $a = 0.078$ m/s²
2. At $t = 4$ s: $v = 0 + 0.078(4) = 0.312$ m/s
3. Power: $P = F_x \cdot v = \frac{4}{5}(150)(0.312) = 37.4$ W

> **Key:** Must find velocity first using equation of motion, then multiply by force component in direction of velocity.

### Example 14.8 — Hoist Motor with Efficiency

**Problem:** Motor lifts 75-lb crate. Point P accelerates at 4 ft/s² with velocity 2 ft/s. $\varepsilon = 0.85$.

![Hoist motor system](../images/ch14_pg231_img0.png)

**Solution:**
1. **Kinematics:** $2s_C + s_P = l$ → $a_C = -a_P/2 = -2$ ft/s²
2. **EOM:** $T = 39.83$ lb
3. **Power output:** $P = T \cdot v = 39.83(2) = 79.66$ ft·lb/s = 0.1448 hp
4. **Power input:** $P_{\text{input}} = 0.1448/0.85 = 0.170$ hp

---

## Common Problem Types

### Type 1: Constant Velocity (Equilibrium)

When $v = \text{const}$, acceleration = 0, so $\sum F = 0$.
Find the driving force from equilibrium, then $P = Fv$.

> **Example:** Car at constant speed up an incline
> $F - mg\sin\theta - \mu_k mg\cos\theta = 0$
> $P = Fv$

### Type 2: Accelerating Body

Must use $F = ma$ to find the net force or driving force, then $P = Fv$.

> **Example:** Car accelerating up an incline
> $F - mg\sin\theta - \mu_k mg\cos\theta = ma$
> $P = Fv$ (instantaneous — changes with $v$)

### Type 3: Pulley Systems with Motor

1. Find cable tension using FBD + EOM
2. Relate cable speed to load speed using kinematics
3. $P_{\text{output}} = T \cdot v_{\text{cable}}$
4. $P_{\text{input}} = P_{\text{output}} / \varepsilon$

---

## Comparison: Average vs. Instantaneous Power

| | Average Power | Instantaneous Power |
|-|--------------|-------------------|
| **Formula** | $P_{\text{avg}} = U / \Delta t$ | $P = \mathbf{F} \cdot \mathbf{v}$ |
| **When to use** | Total work and time known | Force and velocity at an instant known |
| **Constant?** | Over time interval | At a specific moment |

---

## Quick Conversions

| From | To | Multiply by |
|------|----|------------|
| W | hp | $\div 746$ |
| hp | W | $\times 746$ |
| ft·lb/s | hp | $\div 550$ |
| hp | ft·lb/s | $\times 550$ |
| km/h | m/s | $\div 3.6$ |
| mi/h | ft/s | $\times \frac{5280}{3600} = 1.467$ |

---

## Related Topics

- [[02-Principle-of-Work-and-Energy/Concept-Notes]] — Work-energy equation (what power is based on)
- [[04-Conservative-Forces-Potential-Energy/Concept-Notes]] — Energy stored in position
- [[00-Dashboard/Quick-Reference]] — All formulas

---

*Practice these concepts:* [[03-Power-and-Efficiency/Practice-Questions]]
