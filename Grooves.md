# Groove Mapping via Monotonic Time Distortion in openDAW

## Abstract
We introduce a generalized model for groove manipulation in DAWs based on a time-warping function that transforms normalized rhythmic positions using monotonic curves. This model enables pattern-based feel variations such as shuffle and swing, and works for arbitrary input positions, not limited to grid-bound steps, as long as there is a strictly monotone inverse function. The method is lightweight and precisely implemented in openDAW using TypeScript.

---

## 1. Introduction

Classic groove implementations shift fixed rhythmic positions to achieve a more "human" or musical feel. However, they typically lack an efficient method for locating grooved events in time. With traditional systems, one would begin searching for events from the start of each groove cycle, which is inefficient. By introducing an inverse function, we can directly compute the exact seek window for any given input, enabling accurate event lookup and quantization.

Any strictly increasing function on a normalized interval \([0, 1]\) can serve as a groove function, as such functions are inherently monotonic and invertible.

---

## 2. Groove Example: Semiquaver Distortion

The diagram below demonstrates how a groove function with strength \(s = 0.5\) alters semiquaver (16th note) timing. Every second semiquaver is shifted forward in time, creating a shuffle-like feel. The original time positions are marked in gray at integer fractions \(x/16\), while the grooved positions are shown in black.

**Figure: Groove Effect on Semiquaver Grid (\(s = 0.5\))**

![groove_sequencer_diagram](https://github.com/user-attachments/assets/df855f17-9aa8-481d-82f4-d16f4b379a76)

**Figure: Function Plot**

![desmos-graph](https://github.com/user-attachments/assets/65923418-4488-44fd-8317-b3719e3866e1)(https://www.desmos.com/calculator/u2jspkinut)

Let x in [0, 1] represent the normalized position within a pattern cycle (e.g., 8th notes), and let s be the strength of the groove.

```math
f(x, s) =
\begin{cases}
\frac{sx + x}{sx + 1}, & s < 0 \\
\frac{x}{sx - s + 1}, & s \geq 0
\end{cases}
\quad \text{for } 0 \le x \le 1
```

The inverse function \(f^{-1}(y, s)\) is defined to reverse the transformation:

```math
f^{-1}(y, s) =
\begin{cases}
\frac{y}{1 + s - s y}, & s < 0 \\
\frac{s y - y}{s y - y + 1}, & s \geq 0
\end{cases}
```

---

## 3. Repeating the Groove Pattern

To repeat the pattern across the timeline:

```math
y = \frac{f(Fx - \lfloor Fx \rfloor) + \lfloor Fx \rfloor}{F}
```

Where:
- \(F\) is the pattern frequency (e.g., 2 for 8th notes)

---

## 4. Applications

- **Flexible Sequencing**: Any position in time can be grooved, not just quantized grid steps.
- **Inverse Mapping**: Critical for real-time tools, e.g., snapping user clicks or note positions.
- **Visualization**: UI elements can show warped or unwarped note positions depending on view context.
- **Extended Feel**: Using non-linear mappings or custom hand-tuned functions allows deep groove shaping.

---

## 5. Purpose of the Inverse Function

The inverse function is essential for locating original input positions within the grooved time domain. This is particularly useful when searching for events or quantized steps in a grooved grid. For example, when mapping a real-time position to the closest semiquaver in a drumcomputer, the input time must first be transformed back into the uniform domain using the inverse function. Once located, the forward groove can be applied again for final rendering or playback. The guarantee that the function is monotonically ascending ensures that each grooved value maps to one and only one input value — making real-time quantization and lookup reliable and deterministic.

**Pseudo Code: Drumcomputer Sequencing**

```pseudo
// a, b: current render block in musical time
// groove: provides forward() and inverse() functions

a', b' = groove.inverse(a), groove.inverse(b)

// Step through all semiquaver triggers within the seek window
for each x' in [a', b'] with step 1/16:
    x = groove.forward(x')
    process_trigger_at(x)
```

---

## 6. Why Monotonicity Matters

Monotonic ascending functions are bijective on \([0,1]\) — they map inputs to outputs in a one-to-one fashion. This ensures:

- The existence of an **inverse function**
- Predictable, continuous deformation
- No overlapping or backward movement in time

This allows openDAW to support both:

- Forward mapping (for rendering and playback)
- Inverse mapping (for quantization and selection)

---

## 7. Chaining Groove Functions

Grooves can be chained to create more complex timing patterns. This is achieved by composing multiple monotonic groove functions. For example, if two groove functions \(A(x)\) and \(B(x)\) are applied in sequence, the result is:

```math
Y = A(B(X))
```

To reverse the effect and retrieve the original input, the corresponding inverse functions must be applied in reverse order:

```math
X = B^{-1}(A^{-1}(Y))
```

Since each function in the chain is strictly monotonic, the composition remains monotonic and thus invertible. This allows for flexible, layered groove processing while maintaining full control over both forward transformation and reverse lookup.

---

## 8. Typescript Implementation in openDAW

```ts
// Definitions
export interface GrooveFunction extends Bijective<unitValue, unitValue> {}

export interface GroovePatternFunction extends GrooveFunction {
    duration(): ppqn
}

export interface Groove {
    warp(position: ppqn): ppqn
    unwarp(position: ppqn): ppqn
}

export class GroovePattern implements Groove {
    readonly #func: GroovePatternFunction

    constructor(func: GroovePatternFunction) {this.#func = func}

    warp(position: ppqn): ppqn {return this.#transform(true, position)}
    unwarp(position: ppqn): ppqn {return this.#transform(false, position)}

    #transform(forward: boolean, position: ppqn): ppqn {
        const groove = this.#func
        const duration = groove.duration()
        const start = quantizeFloor(position, duration)
        const normalized = (position - start) / duration
        const transformed = forward ? groove.fx(normalized) : groove.fy(normalized)
        return start + transformed * duration
    }
}
```
```ts
// Example Implementation
// Möbius-Ease Curve: https://www.desmos.com/calculator/xivrmjqutt
const meCurve = (x: number, s: number) => s < 0.0 ? (s * x + x) / (s * x + 1.0) : x / (s * x - s + 1.0)
const s = 0.5 // creates a light shuffle
const groove: GroovePattern = new GroovePattern({
    duration: (): ppqn => PPQN.SemiQuaver * 2,
    fx: x => meCurve(x, s),
    fy: y => meCurve(y, -s)
} satisfies GroovePatternFunction)
```

---

## 9. Conclusion

By abstracting groove into a mathematical function with an inverse, we decouple it from fixed patterns and bring precision to groove-based timing. The approach is extensible, real-time capable, and composable with standard tooling like TypeScript. It forms a core building block for expressive sequencing in openDAW.

---

*André Michelle – May 29, 2025*