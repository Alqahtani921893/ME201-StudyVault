# 📝 Practice Questions — Power and Efficiency (§14.4)

> Apply $P = \mathbf{F} \cdot \mathbf{v}$ and $\varepsilon = P_{\text{out}}/P_{\text{in}}$.
> Fold open callouts to reveal answers.

---

## Q1: Car on Incline at Constant Speed

A 2000-kg car travels up a $10°$ slope at a constant speed of $v = 25$ m/s. Neglecting air resistance and friction, determine the power developed by the engine.

> [!success]- Solution
> At constant speed, $a = 0$. From FBD along incline:
>
> $F - mg\sin10° = 0$
>
> $F = 2000(9.81)\sin10° = 3406$ N
>
> $P = Fv = 3406 \times 25 = 85{,}150$ W $= 85.2$ kW
>
> In horsepower: $P = 85{,}150/746 = 114$ hp

---

## Q2: Elevator Hoist with Efficiency

A motor hoists a 500-kg elevator at a constant speed of 3 m/s using a cable. The motor has an efficiency of $\varepsilon = 0.75$.

**(a)** Determine the power output of the motor.
**(b)** Determine the power that must be supplied (input) to the motor.

> [!success]- Solution
> **(a)** At constant speed, cable tension = weight:
>
> $T = mg = 500(9.81) = 4905$ N
>
> $P_{\text{out}} = Tv = 4905(3) = 14{,}715$ W $= 14.7$ kW
>
> **(b)** $P_{\text{in}} = P_{\text{out}}/\varepsilon = 14{,}715/0.75 = 19{,}620$ W $= 19.6$ kW

---

## Q3: Accelerating Vehicle

A 1500-kg truck starts from rest on a level road and reaches 20 m/s in 10 s (constant acceleration). Neglecting friction and drag, determine the power required at $t = 10$ s.

> [!success]- Solution
> $a = \frac{v - v_0}{t} = \frac{20 - 0}{10} = 2$ m/s²
>
> Driving force: $F = ma = 1500(2) = 3000$ N
>
> At $t = 10$ s: $v = 20$ m/s
>
> $P = Fv = 3000 \times 20 = 60{,}000$ W $= 60$ kW $= 80.4$ hp
>
> **Note:** Power increases linearly with velocity. At $t = 5$ s ($v = 10$ m/s), $P = 30$ kW.

---

## Q4: Pulley System with Motor

A motor draws in a cable to lift a 200-lb crate using a single pulley (mechanical advantage = 2). The crate rises at a constant velocity of 2 ft/s. The motor efficiency is $\varepsilon = 0.80$.

**(a)** What is the cable tension?
**(b)** What is the cable speed at the motor?
**(c)** What power input does the motor need?

> [!success]- Solution
> **(a)** With a single pulley (two cable segments supporting the load):
> $2T = W \implies T = 200/2 = 100$ lb
>
> **(b)** Cable speed at motor = $2 \times$ crate speed = $2(2) = 4$ ft/s
>
> **(c)** $P_{\text{out}} = T \times v_{\text{cable}} = 100 \times 4 = 400$ ft·lb/s $= 0.727$ hp
>
> $P_{\text{in}} = P_{\text{out}}/\varepsilon = 0.727/0.80 = 0.909$ hp
>
> **Check:** Alternatively, $P_{\text{out}} = W \times v_{\text{crate}} = 200(2) = 400$ ft·lb/s ✓

---

## Q5: Climbing Stairs

A 75-kg person runs up a flight of stairs (vertical height 4 m) in 5 seconds.

**(a)** Determine the average power output.
**(b)** Express in horsepower.
**(c)** How long would a 100-W bulb need to burn to use the same energy?

> [!success]- Solution
> **(a)** Work done against gravity: $U = mgh = 75(9.81)(4) = 2943$ J
>
> $P_{\text{avg}} = U/\Delta t = 2943/5 = 588.6$ W
>
> **(b)** $P = 588.6/746 = 0.789$ hp
>
> **(c)** Time for 100-W bulb: $t = U/P = 2943/100 = 29.4$ s
>
> **Takeaway:** Running upstairs generates ~6× the power of a light bulb!

---

## Q6: Sports Car with Drag

A 2300-kg sports car travels at $v = 28$ m/s and accelerates at $5$ m/s². Wind drag is $F_D = 0.3v^2$ N. The engine efficiency is $\varepsilon = 0.68$.

**Find the power supplied to the engine at this instant.**

> [!success]- Solution
> **Driving force (from EOM):**
>
> $F - F_D = ma$
>
> $F = ma + F_D = 2300(5) + 0.3(28)^2 = 11{,}500 + 235.2 = 11{,}735.2$ N
>
> **Power output:**
> $P_{\text{out}} = Fv = 11{,}735.2(28) = 328{,}586$ W $= 328.6$ kW
>
> **Power input:**
> $P_{\text{in}} = P_{\text{out}}/\varepsilon = 328{,}586/0.68 = 483{,}214$ W $= 483.2$ kW $= 648$ hp

---

## Q7: Escalator Power

An escalator has steps 125 mm high and 250 mm long, moving at a constant speed of 0.6 m/s. There are 32 steps, each carrying an average mass of 150 kg.

**Determine the power needed by the motor.**

> [!success]- Solution
> **Total height of escalator:**
> Step rise angle: $\tan\alpha = 125/250 = 0.5$, so vertical component of velocity:
>
> $v_y = v\sin\alpha = 0.6 \times \frac{125}{\sqrt{125^2 + 250^2}} = 0.6 \times \frac{125}{279.5} = 0.268$ m/s
>
> **Total weight on escalator:**
> $W = 32 \times 150 \times 9.81 = 47{,}088$ N
>
> **Power:**
> $P = W \times v_y = 47{,}088 \times 0.268 = 12{,}620$ W $= 12.6$ kW $= 16.9$ hp

---

## Q8: Maximum Incline for Jeep

A 2500-lb jeep has an engine that delivers 100 hp to all wheels. Determine the steepest incline it can climb at a constant speed of $v = 30$ ft/s.

> [!success]- Solution
> At constant speed, no acceleration:
>
> $F = W\sin\theta = 2500\sin\theta$
>
> Power available:
> $P = Fv \implies 100 \text{ hp} = 2500\sin\theta \times 30$
>
> Convert: $100 \text{ hp} = 100 \times 550 = 55{,}000$ ft·lb/s
>
> $55{,}000 = 75{,}000\sin\theta$
>
> $\sin\theta = 0.733$
>
> $\theta = 47.2°$

---

## Q9: Instantaneous vs. Average Power

A 50-kg crate is pulled from rest along a rough horizontal surface ($\mu_k = 0.3$) by a constant horizontal force $F = 300$ N. After 6 seconds:

**(a)** What is the instantaneous power at $t = 6$ s?
**(b)** What is the average power over the 6 s?

> [!success]- Solution
> **Acceleration:**
> $F - \mu_k mg = ma$
> $300 - 0.3(50)(9.81) = 50a$
> $a = 3.057$ m/s²
>
> **Velocity at $t = 6$ s:** $v = 0 + 3.057(6) = 18.34$ m/s
>
> **(a) Instantaneous power:**
> $P = Fv = 300(18.34) = 5502$ W $= 5.50$ kW
>
> **(b) Average power:**
> Displacement: $s = \frac{1}{2}(3.057)(6)^2 = 55.03$ m
> Total work: $U = Fs - \mu_k mg \cdot s = 300(55.03) - 147.15(55.03) = 8413$ J
> $P_{\text{avg}} = 8413/6 = 1402$ W $= 1.40$ kW
>
> **Note:** Instantaneous power at the end ($5.50$ kW) is much larger than average ($1.40$ kW) because velocity increases linearly.

---

## Q10: Conceptual Questions

**(a)** Can a machine have an efficiency greater than 1? Why or why not?

**(b)** A car travels at constant speed on a level road. Is the engine power zero? Explain.

**(c)** Two motors lift the same load the same height. Motor A takes 5 s, Motor B takes 10 s. Which has more power? Which does more work?

> [!success]- Solution
> **(a)** **No.** Efficiency $\varepsilon = P_{\text{out}}/P_{\text{in}} < 1$ always, because friction and other losses convert some input energy to heat. This would violate the second law of thermodynamics.
>
> **(b)** **No, the power is NOT zero.** Even at constant speed, the engine must overcome friction and drag. The driving force equals the resistive forces ($\sum F = 0$ for constant speed), so $P = F_{\text{drive}} \times v > 0$.
>
> **(c)** Both do the **same work** ($W = mgh$). Motor A has **twice the power** since $P = W/t$ and it completes the work in half the time.

---

*Back to:* [[03-Power-and-Efficiency/Concept-Notes]] | [[00-Dashboard/Map-of-Content]]
