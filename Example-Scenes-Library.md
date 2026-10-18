
Welcome to the AEB Example Scenes Library. This page provides a curated collection of simple, focused scenes, each designed to demonstrate a specific feature or architectural pattern within the Audio E-stim Bridge.

Reading the technical specification is important, but the best way to learn is to experience these concepts in action. Load these scenes to feel how different components work together to create dynamic and interactive sensations.

**How to Use These Examples:**
1.  Click the "Click to view JSON" dropdown below the scene you want to try.
2.  Copy the entire `.json` code block.
3.  Paste it into a new plain text file and save it with a `.json` extension (e.g., `rhythmic-pulse.json`).
4.  In AEB, go to the **Waveforms & Oscilloscope** tab and click `[ Load Scene ]` to load the file.

---

## 1. The Rhythmic Pulse

This scene demonstrates the most fundamental concept in AEB: creating a rhythmic pulse using a System LFO.

*   **Concept Demonstrated:** `System LFO` -> `Modulation Matrix` -> `Amplitude`
*   **Core Principle:** To create a pulse that goes from silent to full, the wave's base `amplitude` is set to `0.0` and the modulation `mode` is set to `additive`. This scene also requires a **Primary Motion Source** to be active for any sound to be heard. The wave is on the **Ambient Channel** so the motion itself is not felt.

### How It Works
A sine wave is placed on the **Ambient Channel** with a base `amplitude` of `0.0`. A **System LFO** named "Pulse" creates the rhythm. A modulation rule `add`s the LFO's value to the amplitude, causing it to sweep cleanly from `0.0` to `1.0`.

### How to Use
1.  Load the scene.
2.  Go to the **Looping & Motor** tab and click **`[ Start Motor Looping ]`**. This is required to make the system audible.
3.  You will feel a smooth, pulsing sensation without any back-and-forth movement.
4.  Go to the **Source Tuning** tab. Find the "Pulse" LFO and change its **Frequency** to alter the rhythm.

<details>
<summary>Click to view JSON for "The Rhythmic Pulse"</summary>

```json
{
  "preset_metadata": {
    "preset_name": "Example 1: The Rhythmic Pulse",
    "author": "AEB Systems Architect",
    "description": "Demonstrates the correct architectural pattern for a rhythmic pulse. The wave's base amplitude is 0.0 and the LFO is applied additively.",
    "key_features": [
      "System LFO modulating Amplitude",
      "Additive modulation from a base of 0.0"
    ]
  },
  "sound_waves": {
    "left": [], "right": [],
    "ambient": [
      {
        "type": "sine",
        "frequency": 800.0,
        "amplitude": 0.0,
        "pan": 0.0
      }
    ]
  },
  "system_lfos": [
    { "name": "Pulse", "frequency": 1.5, "waveform": "sine" }
  ],
  "modulation_matrix": [
    {
      "enabled": true,
      "source": "System LFO: Pulse (Unipolar)",
      "target": "ambient.0.amplitude",
      "amount": 1.0,
      "mode": "additive"
    }
  ]
}
```

</details>

---

## 2. Interactive Mode Toggle

This scene demonstrates the basics of user interactivity using a Scene Hotkey for a non-motion effect.

*   **Concept Demonstrated:** `Scene Hotkey` -> `Modulation Matrix` -> `Gate`
*   **Core Principle:** This shows how a key press can trigger an effect. It uses the **Ambient Channel** and requires the **Internal Loop** to be active to produce sound.

### How It Works
Two sine waves are on the **Ambient Channel**. The first ("Base") is always on. The second ("Effect") is controlled by a **Scene Hotkey** (`G` key), which toggles its `gate` (on/off switch).

### How to Use
1.  Load the scene.
2.  Go to the **Looping & Motor** tab and click **`[ Start Motor Looping ]`**. You will feel a constant, gentle sensation.
3.  Press and hold the **`G`** key on your keyboard to activate the second layer.
4.  Release the **`G`** key to turn it off.

<details>
<summary>Click to view JSON for "Interactive Mode Toggle"</summary>

```json
{
  "preset_metadata": {
    "preset_name": "Example 2: Interactive Mode Toggle",
    "author": "AEB Systems Architect",
    "description": "Demonstrates a Scene Hotkey on the Ambient channel. The Internal Loop must be active for audio to play.",
    "key_features": [ "Scene Hotkey control", "Using the Ambient Channel" ]
  },
  "sound_waves": {
    "left": [], "right": [],
    "ambient": [
      { "type": "sine", "frequency": 400.0, "amplitude": 0.7, "pan": 0.0 },
      { "type": "sine", "frequency": 1200.0, "amplitude": 0.6, "pan": 0.0 }
    ]
  },
  "hotkeys": [
    { "name": "Toggle Effect", "key_combo": "g" }
  ],
  "modulation_matrix": [
    {
      "enabled": true,
      "source": "Hotkey: Toggle Effect",
      "target": "ambient.1.gate",
      "amount": 1.0,
      "mode": "set"
    }
  ]
}
```

</details>

---

## 3. Dynamic Speed Response

This scene demonstrates how to create a sensation that responds to the *character* of your motion.

*   **Concept Demonstrated:** `Primary Motion: Speed` -> `Modulation Matrix` -> `Frequency` & `Filter Cutoff`
*   **Core Principle:** This utilizes instantaneous motion analysis. Because this scene is fundamentally about motion, the waves are on the **Action Channels** and the `Internal: Loop` provides the motion.

### How It Works
This scene uses the `Internal: Loop` as its **Primary Motion Source**. Modulation rules use `Primary Motion: Speed` to analyze this motion. The rules link speed to the wave's frequency and filter cutoff, making the sound higher-pitched and brighter at higher speeds.

### How to Use
1.  Load the scene and click **Start Motor Looping** on the **Looping & Motor** tab.
2.  You will feel a basic back-and-forth motion.
3.  Decrease the **Static Loop Time** to make the motion faster.
4.  Notice how the sensation becomes higher-pitched and "buzzier" at higher speeds.

<details>
<summary>Click to view JSON for "Dynamic Speed Response"</summary>

```json
{
  "preset_metadata": {
    "preset_name": "Example 3: Dynamic Speed Response",
    "author": "AEB Systems Architect",
    "description": "Demonstrates using an Analytical Motion Source ('Primary Motion: Speed') to make a scene's texture and tone react to the speed of the user's input.",
    "key_features": [ "Primary Motion Source active", "Speed modulating Frequency & Filter" ]
  },
  "sound_waves": {
    "left": [ { "type": "sawtooth", "frequency": 300.0, "amplitude": 1.0, "filter_enabled": true } ],
    "right": [ { "type": "sawtooth", "frequency": 300.0, "amplitude": 1.0, "filter_enabled": true } ],
    "ambient": []
  },
  "modulation_matrix": [
    { "enabled": true, "source": "Primary Motion: Speed", "target": "left.0.frequency", "amount": 800.0, "mode": "additive" },
    { "enabled": true, "source": "Primary Motion: Speed", "target": "right.0.frequency", "amount": 800.0, "mode": "additive" },
    { "enabled": true, "source": "Primary Motion: Speed", "target": "left.0.filter_cutoff_frequency", "amount": 4000.0, "mode": "additive" },
    { "enabled": true, "source": "Primary Motion: Speed", "target": "right.0.filter_cutoff_frequency", "amount": 4000.0, "mode": "additive" }
  ]
}
```

</details>

---

## 4. Multi-Stage Intensity Ramp

This scene demonstrates how to create a simple state machine using a State Variable to evolve a scene through different phases.

*   **Concept Demonstrated:** `State Variable` -> `Hotkey (add)` -> `Conditional Rules`
*   **Core Principle:** This requires the **Internal Loop** to be active to hear the base sensation on the **Ambient Channel**. The pulsing effects use the correct `additive` mode pattern.

### How It Works
A base wave is placed on the **Ambient Channel**. The scene defines a variable called `Intensity`.
*   A hotkey (`H`) adds `0.25` to the `State.Intensity` variable.
*   Another hotkey (`R`) resets `State.Intensity` to `0.0`.
*   Conditional rules check the value of `Intensity` and activate different pulsing LFOs by `add`ing to the wave's base amplitude.

### How to Use
1.  Load the scene and **start the Internal Loop**. You will feel a constant base sensation.
2.  Press the **`H`** key twice. Notice the slow pulse begins.
3.  Press the **`H`** key two more times. Notice the faster pulse begins.
4.  Press the **`R`** key to reset the scene.

<details>
<summary>Click to view JSON for "Multi-Stage Intensity Ramp"</summary>

```json
{
    "preset_metadata": {
        "preset_name": "Example 4: Multi-Stage Intensity Ramp",
        "author": "AEB Systems Architect",
        "description": "Demonstrates a State Variable as a simple state machine on the Ambient channel. The Internal Loop must be active to hear the audio.",
        "key_features": [ "State Variables", "Conditional Modulation Rules" ]
    },
    "sound_waves": {
        "left": [], "right": [],
        "ambient": [
            { "type": "sine", "frequency": 500, "amplitude": 0.5, "pan": 0.0, "comment": "Base amplitude is 0.5" }
        ]
    },
    "hotkeys": [
        { "name": "Increase Intensity", "key_combo": "h" },
        { "name": "Reset Intensity", "key_combo": "r" }
    ],
    "system_lfos": [
        { "name": "Slow Pulse", "frequency": 1.0 },
        { "name": "Fast Pulse", "frequency": 4.0 }
    ],
    "modulation_matrix": [
        { "enabled": true, "source": "Hotkey: Increase Intensity", "target": "State.Intensity.add", "amount": 0.25, "clamp_max": 1.0 },
        { "enabled": true, "source": "Hotkey: Reset Intensity", "target": "State.Intensity.set", "amount": 0.0 },
        {
            "enabled": true, "source": "System LFO: Slow Pulse (Unipolar)", "target": "ambient.0.amplitude", "amount": 0.4, "mode": "additive",
            "conditions": [
                { "source": "State.Intensity", "operator": ">", "threshold": 0.4 },
                { "source": "State.Intensity", "operator": "<", "threshold": 0.8 }
            ]
        },
        {
            "enabled": true, "source": "System LFO: Fast Pulse (Unipolar)", "target": "ambient.0.amplitude", "amount": 0.5, "mode": "additive",
            "conditions": [ { "source": "State.Intensity", "operator": ">", "threshold": 0.8 } ]
        }
    ]
}
```

</details>

---

## 5. Advanced Generative Motion

This scene demonstrates using a System LFO to create a custom, autonomous motion pattern, bypassing the standard `Internal: Loop`.

*   **Concept Demonstrated:** `System LFO` -> `Modulation Matrix` -> `Internal: Primary Motion Driver`
*   **Core Principle:** Because this LFO acts as a **Primary Motion Source**, the waves are on the **Action Channels** and Volume Ramping is automatically active.

### How It Works
The `Internal: Loop` is off. A `sawtooth` **System LFO** is created. A modulation rule targets the special `Internal: Primary Motion Driver.value`, which has the highest priority for controlling the main panner. Feeding the sawtooth LFO into this driver creates a "sweeping" motion that slowly pans one way and instantly resets.

### How to Use
1.  Load the scene. The motion will start automatically.
2.  Observe the panning sensation: a slow "push" from left to right, which then resets.
3.  Go to the **Source Tuning** tab and change the "Movement" LFO's **Waveform** to `triangle` for a classic back-and-forth.

<details>
<summary>Click to view JSON for "Advanced Generative Motion"</summary>

```json
{
    "preset_metadata": {
        "preset_name": "Example 5: Advanced Generative Motion",
        "author": "AEB Systems Architect",
        "description": "Demonstrates using a System LFO to drive the 'Internal: Primary Motion Driver' to create custom, non-sinusoidal motion patterns like sweeping.",
        "key_features": [ "Internal: Primary Motion Driver", "LFO-driven Panning" ]
    },
    "sound_waves": {
        "left": [ { "type": "sine", "frequency": 600 } ],
        "right": [ { "type": "sine", "frequency": 600 } ],
        "ambient": []
    },
    "system_lfos": [
        { "name": "Movement", "frequency": 0.5, "waveform": "sawtooth" }
    ],
    "modulation_matrix": [
        { "enabled": true, "source": "System LFO: Movement (Unipolar)", "target": "Internal: Primary Motion Driver.value", "amount": 1.0, "mode": "additive" }
    ]
}
```

</details>

---

## 6. The Logic Gate

This scene provides an unambiguous demonstration of meta-modulation, where one modulation rule controls the state of another.

*   **Concept Demonstrated:** `Hotkey` -> `Modulation Matrix` -> `modulation_matrix.X.enabled`
*   **Core Principle:** This showcases the matrix as a true logic engine. It uses a clean, binary hotkey input to make the effect obvious. This scene requires an active **Primary Motion Source** for any sound to be heard.

### How It Works
A constant, smooth `sine` wave provides the base sensation on the Action Channels.
*   **Rule 1 (The Effect):** This rule is disabled by default. It links a rhythmic "Rhythm" LFO to the waves' amplitude, creating a pulse.
*   **Rule 2 (The Switch):** This rule is driven by a `Hotkey` (`G` key). When the hotkey is pressed, this rule `set`s `modulation_matrix.0.enabled` to `1.0`, turning the pulsing effect ON. When the hotkey is released, the source value becomes `0.0`, and the rule automatically sets the target back to `0.0`, turning the effect OFF.

### How to Use
1.  Load the scene.
2.  Go to the **Looping & Motor** tab and click **`[ Start Motor Looping ]`**. You will feel a constant, smooth sensation.
3.  Press and **hold** the **`G`** key. You will feel a distinct, rapid pulse layer on top of the base sensation.
4.  **Release** the **`G`** key. The pulse will immediately stop, and you will return to the smooth base sensation.

<details>
<summary>Click to view JSON for "The Logic Gate"</summary>

```json
{
    "preset_metadata": {
        "preset_name": "Example 6: The Logic Gate",
        "author": "AEB Systems Architect",
        "description": "An unambiguous demonstration of meta-modulation. A hotkey directly controls the 'enabled' state of another rule, turning a rhythmic effect on and off. The Internal Loop MUST be active to hear any sensation.",
        "key_features": [
            "Meta-Modulation",
            "Direct Hotkey Control",
            "Clean, binary state switching"
        ]
    },
    "sound_waves": {
        "left": [
            {
                "type": "sine",
                "frequency": 700,
                "amplitude": 0.8,
                "comment": "This is the base tone you will always feel."
            }
        ],
        "right": [
            {
                "type": "sine",
                "frequency": 700,
                "amplitude": 0.8,
                "comment": "This is the base tone you will always feel."
            }
        ],
        "ambient": []
    },
    "hotkeys": [
        {
            "name": "Logic Gate",
            "key_combo": "g"
        }
    ],
    "system_lfos": [
        {
            "name": "Rhythm",
            "frequency": 4.0
        }
    ],
    "modulation_matrix": [
        {
            "enabled": false,
            "source": "System LFO: Rhythm (Unipolar)",
            "target": "left.0.amplitude",
            "amount": -0.6,
            "mode": "multiplicative",
            "comment": "THE EFFECT. This rule starts disabled. It creates the pulse."
        },
        {
            "enabled": true,
            "source": "Hotkey: Logic Gate",
            "target": "modulation_matrix.0.enabled",
            "amount": 1.0,
            "mode": "set",
            "comment": "THE SWITCH. When the hotkey is pressed, this rule enables Rule 1."
        }
    ]
}
```

</details>

---

## 7. Hybrid Layered Rendering

This scene demonstrates the powerful `"layered"` `panning_law`, which separates waves into **Moving Layers** and stationary **Zonal Layers**.

*   **Concept Demonstrated:** `"layered"` `panning_law`, Moving vs. Zonal Layers, `spatial_mapping`
*   **Core Principle:** Waves *without* `spatial_mapping` are panned by the main motion source. Waves *with* `spatial_mapping` enabled bypass the panner and have their volume controlled by positional curves, creating stationary effects.

### How It Works
The `panning_law` is set to `"layered"`.
*   **Moving Layer:** A sharp `sawtooth` wave on the Right channel has no `spatial_mapping`. This creates a distinct, moving point of contact.
*   **Zonal Layer:** A smooth `sine` wave on the Left channel has `spatial_mapping` enabled. Its curves are shaped like a bell, making it fade in only when the Moving Layer is in the center of its path.

### How to Use
1.  Load the scene and **start the Internal Loop**.
2.  Focus on the sensation. You will feel a sharp, frictional texture moving back and forth.
3.  Pay attention to what happens when the sharp texture reaches the *middle* of its path. A deep, smooth, foundational pressure will swell up and then fade away as the sharp point moves on.

<details>
<summary>Click to view JSON for "Hybrid Layered Rendering"</summary>

```json
{
    "preset_metadata": {
        "preset_name": "Example 7: Hybrid Layered Rendering",
        "author": "AEB Systems Architect",
        "description": "Demonstrates the 'layered' panning law, where a moving wave reveals a stationary zonal wave. This is the core of creating complex, physically-modeled sensations.",
        "key_features": [
            "panning_law: layered",
            "Moving Layer (no spatial_mapping)",
            "Zonal Layer (spatial_mapping enabled)"
        ]
    },
    "panning_law": "layered",
    "sound_waves": {
        "left": [
            {
                "type": "sine",
                "frequency": 600,
                "amplitude": 0.7,
                "pan": 0.0,
                "comment": "ZONAL LAYER ('The Interior'): This smooth wave only appears in the center.",
                "spatial_mapping": {
                    "enabled": true,
                    "left_curve": [
                        [0.0, 0.0],
                        [0.2, 0.0],
                        [0.5, 1.0],
                        [0.8, 0.0],
                        [1.0, 0.0]
                    ],
                    "right_curve": [
                        [0.0, 0.0],
                        [0.2, 0.0],
                        [0.5, 1.0],
                        [0.8, 0.0],
                        [1.0, 0.0]
                    ]
                }
            }
        ],
        "right": [
            {
                "type": "sawtooth",
                "frequency": 900,
                "amplitude": 0.8,
                "comment": "MOVING LAYER ('The Point'): This sharp wave moves back and forth.",
                "spatial_mapping": null
            }
        ],
        "ambient": []
    },
    "modulation_matrix": []
}
```

</details>

---

## 8. Pneumatic Compression (Velocity)

This scene demonstrates the **"Pneumatic"** effect using the continuous `Primary Motion: Velocity` source. It simulates the feeling of pushing against resistance.

*   **Concept Demonstrated:** `Primary Motion: Velocity` -> `Modulation Matrix` -> `Filter Cutoff`
*   **Core Principle:** Velocity is **Negative** during insertion (1.0 -> 0.0) and **Positive** during withdrawal (0.0 -> 1.0). By modulating the filter cutoff, we can make the sound "muffle" (darken) when pushing in, and "open up" (brighten) when pulling out.

### How It Works
A `sawtooth` wave with a `lowpass` filter is used.
*   **Base Cutoff:** Set to `2000 Hz`.
*   **Rule:** `Primary Motion: Velocity` modulates the cutoff by `+1500.0 Hz` (Additive).
*   **Result:**
    *   **Insertion (Vel -1.0):** Cutoff drops to ~500Hz (Muffled/Dark).
    *   **Withdrawal (Vel +1.0):** Cutoff rises to ~3500Hz (Bright/Sharp).

### How to Use
1.  Load the scene and **start the Internal Loop**.
2.  Focus on the tone of the sensation.
3.  Notice how the texture feels heavier and smoother when the motion moves "in," and sharper/lighter when moving "out."

<details>
<summary>Click to view JSON for "Pneumatic Compression"</summary>

```json
{
    "preset_metadata": {
        "preset_name": "Example 8: Pneumatic Compression",
        "author": "AEB Systems Architect",
        "description": "Uses Velocity to modulate filter cutoff. Creates a muffled, compressed sensation on insertion (negative velocity) and a bright, open sensation on withdrawal (positive velocity).",
        "key_features": [
            "Primary Motion: Velocity",
            "Direction-dependent texture",
            "Pneumatic feel"
        ]
    },
    "sound_waves": {
        "left": [
            {
                "type": "sawtooth",
                "frequency": 400.0,
                "amplitude": 0.8,
                "filter_enabled": true,
                "filter_cutoff_frequency": 2000.0,
                "filter_resonance_q": 2.0
            }
        ],
        "right": [
            {
                "type": "sawtooth",
                "frequency": 400.0,
                "amplitude": 0.8,
                "filter_enabled": true,
                "filter_cutoff_frequency": 2000.0,
                "filter_resonance_q": 2.0
            }
        ],
        "ambient": []
    },
    "modulation_matrix": [
        {
            "enabled": true,
            "source": "Primary Motion: Velocity",
            "target": "left.0.filter_cutoff_frequency",
            "amount": 1500.0,
            "mode": "additive"
        },
        {
            "enabled": true,
            "source": "Primary Motion: Velocity",
            "target": "right.0.filter_cutoff_frequency",
            "amount": 1500.0,
            "mode": "additive"
        }
    ]
}
```

</details>

---

## 9. The Seal (One-Way Texture)

This scene demonstrates how to use `Clamp Min` with Velocity to create a **One-Way Effect** that only activates during withdrawal.

*   **Concept Demonstrated:** `Primary Motion: Velocity` -> `Clamp Min`
*   **Core Principle:** By clamping the Velocity signal to a minimum of `0.0`, we ignore the negative (insertion) path entirely. The effect only "hears" the positive (withdrawal) path.

### How It Works
A base `sine` wave provides movement. A `pink_noise` wave is added to the **Ambient Channel** with `0.0` amplitude.
*   **Rule:** `Primary Motion: Velocity` adds to the noise amplitude.
*   **Clamp:** `Clamp Min` is set to `0.0`.
*   **Result:**
    *   **Insertion (Vel -1.0):** Signal is clamped to 0. Noise remains silent.
    *   **Withdrawal (Vel +1.0):** Signal is passed. Noise swells to full volume.

### How to Use
1.  Load the scene and **start the Internal Loop**.
2.  You will feel the smooth sine wave moving back and forth.
3.  Notice that a distinct "whoosh" of static appears *only* when the motion is pulling "out" (away from base), and silence when pushing "in".

<details>
<summary>Click to view JSON for "The Seal"</summary>

```json
{
    "preset_metadata": {
        "preset_name": "Example 9: The Seal",
        "author": "AEB Systems Architect",
        "description": "Uses Velocity with 'Clamp Min' to create a one-way effect. A noise layer swells only during the withdrawal path.",
        "key_features": [
            "One-Way Texture",
            "Clamp Min logic"
        ]
    },
    "sound_waves": {
        "left": [ { "type": "sine", "frequency": 600.0, "amplitude": 0.7 } ],
        "right": [ { "type": "sine", "frequency": 600.0, "amplitude": 0.7 } ],
        "ambient": [
            {
                "type": "pink_noise",
                "frequency": 1000.0,
                "amplitude": 0.0,
                "comment": "Withdraw Noise (Starts Silent)"
            }
        ]
    },
    "modulation_matrix": [
        {
            "enabled": true,
            "source": "Primary Motion: Velocity",
            "target": "ambient.0.amplitude",
            "amount": 1.0,
            "mode": "additive",
            "clamp_min": 0.0,
            "comment": "Adds volume only when Velocity is POSITIVE (Withdrawal)"
        }
    ]
}
```

</details>

---

## 10. Somatic Excitation (Thermodynamic Build-up)

This scene demonstrates the **System Excitation** source, which mimics biological arousal. It fills up slowly when motion is fast and "holds its breath" when motion pauses.

*   **Concept Demonstrated:** `Internal: System Excitation` -> `Modulation Matrix` -> `LFO Depth`
*   **Core Principle:** This allows a scene to evolve naturally over a session without a pre-programmed script. The scene becomes "wilder" the longer and faster you play.

### How It Works
A base `sine` wave provides the main sensation.
*   **The Effect:** Each wave has a **per-wave LFO** (`6 Hz`) enabled, but its `lfo_depth` starts at `0.0`, so it has no effect.
*   **The Logic:** As you increase the motion speed, `System Excitation` charges up. This value modulates the `lfo_depth` from `0.0` to `0.8`.
*   **The Physics:** We configure a fast buildup (30s) and a specific **Cooldown Hold** (5s).

### How to Use
1.  Load the scene and **start the Internal Loop** at a slow speed. It feels steady.
2.  **Speed Up:** Lower the `Static Loop Time` to `0.2s`.
3.  **Wait:** You will feel the wobble slowly fade in over about 30 seconds as the "heat" builds.
4.  **Pause:** Stop the loop. The wobble will **hold** for 5 seconds (simulating lingering intensity) before fading out.

<details>
<summary>Click to view JSON for "Somatic Excitation"</summary>

```json
{
    "preset_metadata": {
        "preset_name": "Example 10: Somatic Excitation",
        "author": "AEB Systems Architect",
        "description": "Demonstrates the 'Thermodynamic' engine. As you move faster, 'System Excitation' builds up, introducing a wobble LFO. When you stop, the effect lingers before cooling down.",
        "key_features": [
            "Internal: System Excitation",
            "Dynamic LFO Depth",
            "Thermodynamic Cooldown Hold"
        ]
    },
    "sound_waves": {
    "left": [ { "type": "sine", "frequency": 600.0, "amplitude": 0.8, "lfo_enabled": true, "lfo_frequency": 6.0, "lfo_depth": 0.0 } ],
    "right": [ { "type": "sine", "frequency": 600.0, "amplitude": 0.8, "lfo_enabled": true, "lfo_frequency": 6.0, "lfo_depth": 0.0 } ],
    "ambient": []
  },
  "somatic_excitation_buildup_s": 30.0,
    "somatic_excitation_decay_s": 10.0,
    "somatic_excitation_cooldown_s": 5.0,
    "modulation_matrix": [
        {
            "enabled": true,
            "source": "Internal: System Excitation",
            "target": "left.0.lfo_depth",
            "amount": 0.8,
            "mode": "additive",
            "comment": "Additive from a base of 0.0 so the wobble depth tracks the Excitation level instead of jumping to a fixed value."
        },
        {
            "enabled": true,
            "source": "Internal: System Excitation",
            "target": "right.0.lfo_depth",
            "amount": 0.8,
            "mode": "additive",
            "comment": "Same as the left channel so both channels wobble together."
        }
    ]
}
```

</details>

---

## 11. Kinetic Stress (Reactive Texture)

This scene demonstrates **Kinetic Stress**, a source that reacts to mechanical "jolt" or harsh acceleration.

*   **Concept Demonstrated:** `Internal: Kinetic Stress` -> `Modulation Matrix` -> `Noise Amplitude`
*   **Core Principle:** This simulates friction or mechanical stress. Smooth motions feel lubricated/clean. Jerky, sudden motions generate "heat" or "grit."

### How It Works
A smooth `sine` wave provides the base motion. A `white_noise` layer sits silently on top (`amplitude: 0.0`).
*   **The Logic:** The `Kinetic Stress` source monitors the *acceleration* of the input.
*   **The Trigger:** Smooth sine-wave motion generates very little stress. Sharp direction changes (Square wave) or rapid start/stops generate high stress.
*   **The Result:** High stress boosts the noise amplitude, creating a burst of static on impact.

### How to Use
1.  Load the scene and **start the Internal Loop** with `Motion Waveform: sine`. It feels smooth.
2.  Change **Motion Waveform** to `square`.
3.  **Feel the Impact:** Every time the position "snaps" to a new location, you will feel a sharp burst of static texture, simulating a hard physical impact.

<details>
<summary>Click to view JSON for "Kinetic Stress"</summary>

```json
{
    "preset_metadata": {
        "preset_name": "Example 11: Kinetic Stress",
        "author": "AEB Systems Architect",
        "description": "Demonstrates 'Kinetic Stress', which detects harsh acceleration. Smooth sine motion is clean. Square wave motion triggers bursts of noise, simulating friction or impact.",
        "key_features": [
            "Internal: Kinetic Stress",
            "Reactive Texture",
            "Impact Simulation"
        ]
    },
    "sound_waves": {
        "left": [
            { "type": "sine", "frequency": 500.0, "amplitude": 0.8 },
            { "type": "white_noise", "amplitude": 0.0, "comment": "Friction Layer" }
        ],
        "right": [
            { "type": "sine", "frequency": 500.0, "amplitude": 0.8 },
            { "type": "white_noise", "amplitude": 0.0, "comment": "Friction Layer" }
        ],
        "ambient": []
    },
    "somatic_stress_attack_s": 0.05,
    "somatic_stress_release_s": 0.3,
    "modulation_matrix": [
        {
            "enabled": true,
            "source": "Internal: Kinetic Stress",
            "target": "left.1.amplitude",
            "amount": 1.0,
            "mode": "additive"
        },
        {
            "enabled": true,
            "source": "Internal: Kinetic Stress",
            "target": "right.1.amplitude",
            "amount": 1.0,
            "mode": "additive"
        }
    ]
}
```

</details>

---

## 12. The Doppler Siren (Shear)

This scene uses **Internal: Shear** to create a directional pitch shift. It proves that the system tracks *direction* (Shear) differently than *position*.

*   **Concept Demonstrated:** `Internal: Shear` -> `Frequency`
*   **Motion:** Continuous Sine Wave.
*   **The Effect:**
    *   **Shear** is directional. It goes Positive when moving one way, and Negative when moving the other.
    *   Unlike Position (which sweeps Low -> High -> Low), Shear stays **High** for the entire time in one direction, then flips to **Low** for the entire time back.
    *   **Result:** It sounds like a siren or a doppler effect. High pitch for half the cycle, Low pitch for half the cycle.

### How to Use
1.  Load the scene and **start the Internal Loop**.
2.  **Listen:** You will hear the pitch flip-flop.
    *   **Going Right:** Pitch shifts UP and stays there.
    *   **Going Left:** Pitch shifts DOWN and stays there.
3.  This confirms the physics engine is tracking the drag force directionally.

<details>
<summary>Click to view JSON for "The Doppler Siren"</summary>

```json
{
    "preset_metadata": {
        "preset_name": "Example 12: The Doppler Siren",
        "author": "AEB Systems Architect",
        "description": "Demonstrates Shear (Directional Drag). Pitch shifts UP during the forward cycle and DOWN during the return cycle, creating a distinct two-tone siren effect distinct from position.",
        "key_features": [
            "Internal: Shear",
            "Directional Pitch Shifting",
            "Doppler Effect"
        ]
    },
    "loop_motion_type": "sine",
    "static_loop_time_s": 1.0,
    "sound_waves": {
        "left": [ { "type": "sine", "frequency": 500.0, "amplitude": 0.8 } ],
        "right": [ { "type": "sine", "frequency": 500.0, "amplitude": 0.8 } ],
        "ambient": []
    },
    "internal_tension_limit": 0.1,
    "internal_tension_release_rate": 0.1,
    "modulation_matrix": [
        {
            "enabled": true,
            "source": "Internal: Shear",
            "target": "left.0.frequency",
            "amount": 300.0,
            "mode": "additive"
        },
        {
            "enabled": true,
            "source": "Internal: Shear",
            "target": "right.0.frequency",
            "amount": 300.0,
            "mode": "additive"
        }
    ]
}
```

</details>

---

## 13. The Concrete Scraper (Tension)

This scene uses **Internal: Tension** to simulate dragging a heavy object.

*   **Concept Demonstrated:** `Internal: Tension` -> `Noise Amplitude`
*   **Motion:** Triangle Wave (Constant speed).
*   **The Effect:**
    *   **Tension** measures the magnitude of the drag.
    *   During the cycle, tension saturates (hits the limit) and stays high.
    *   **The Turnaround:** When the direction reverses, tension *must* cross through zero.
    *   **Result:** You hear constant static noise (dragging) that briefly **ducks to silence** exactly when the direction changes. This "dip" proves the physics model is calculating the moment of zero-tension during the turnaround.

### How to Use
1.  Load the scene and **start the Internal Loop**.
2.  **Listen:** You will hear a constant "shhhh" noise.
3.  **Focus on the Turnaround:** Listen for the brief "gap" or "dip" in the noise every time the sound bounces from one ear to the other. That gap is the tension resetting as the direction flips.

<details>
<summary>Click to view JSON for "The Concrete Scraper"</summary>

```json
{
    "preset_metadata": {
        "preset_name": "Example 13: The Concrete Scraper",
        "author": "AEB Systems Architect",
        "description": "Demonstrates Tension (Drag Magnitude). Noise is audible during the cycle (high tension) but dips to silence momentarily at the turnaround points, simulating the loss of friction when reversing direction.",
        "key_features": [
            "Internal: Tension",
            "Turnaround Detection",
            "Friction Simulation"
        ]
    },
    "loop_motion_type": "triangle",
    "static_loop_time_s": 1.0,
    "sound_waves": {
        "left": [
            { "type": "sine", "frequency": 200.0, "amplitude": 0.5 },
            { "type": "pink_noise", "amplitude": 0.0, "comment": "Friction Layer" }
        ],
        "right": [
            { "type": "sine", "frequency": 200.0, "amplitude": 0.5 },
            { "type": "pink_noise", "amplitude": 0.0, "comment": "Friction Layer" }
        ],
        "ambient": []
    },
    "internal_tension_limit": 0.05,
    "internal_tension_release_rate": 0.1,
    "modulation_matrix": [
        {
            "enabled": true,
            "source": "Internal: Tension",
            "target": "left.1.amplitude",
            "amount": 1.0,
            "mode": "additive",
            "comment": "Additive from a base of 0.0 so the friction layer swells with Tension and dips to silence at the turnarounds."
        },
        {
            "enabled": true,
            "source": "Internal: Tension",
            "target": "right.1.amplitude",
            "amount": 1.0,
            "mode": "additive",
            "comment": "Same as the left channel."
        }
    ]
}
```

</details>

---

## 14. Manual Pneumatics (Bipolar Splitting)

This scene demonstrates how to manually utilize the **Bipolar** nature of the `V-A0` (Pneumatics) axis. It shows how to split a single source into two distinct effects based on direction.

*   **Concept Demonstrated:** `TCode: V-A0` -> `Modulation Matrix` -> Bipolar Splitting
*   **Core Principle:** `V-A0` is **Negative** on insertion and **Positive** on withdrawal. We use this to drive two different parameters simultaneously.

### How It Works
A textured `sawtooth` wave is used with a Lowpass filter enabled.
*   **Rule 1 (The Filter):** Targets `filter_cutoff`. Since `V-A0` goes negative on insertion, adding it to the cutoff *subtracts* frequency, creating a muffling effect as you push in.
*   **Rule 2 (The Boost):** Targets `amplitude`. We set `clamp_min` to `0.5` (the wave's base amplitude). This ignores the negative insertion path entirely, and only boosts the volume during the positive withdrawal path. Clamping to the base (rather than `0.0`) keeps the wave at its normal level on insertion instead of canceling it.

### How to Use
1.  Load the scene and **start the Internal Loop**.
2.  **Listen:**
    *   **Push In:** The sound gets duller and darker (Muffled).
    *   **Pull Out:** The sound gets brighter and louder.
3.  This manual approach allows you to map these forces to *any* parameter (e.g., Pitch, Distortion) instead of just volume/filter.

<details>
<summary>Click to view JSON for "Manual Pneumatics"</summary>

```json
{
    "preset_metadata": {
        "preset_name": "Example 14: Manual Pneumatics",
        "author": "AEB Systems Architect",
        "description": "Demonstrates manual handling of the Bipolar V-A0 axis. It maps Negative values (Insertion) to Filter Cutoff for muffling, and Positive values (Withdrawal) to Amplitude for withdraw.",
        "key_features": [
            "TCode: V-A0 (Pneumatics)",
            "Bipolar Signal Splitting",
            "Physics-driven Sound Design"
        ]
    },
    "sound_waves": {
        "left": [
            {
                "type": "sawtooth",
                "frequency": 600.0,
                "amplitude": 0.5,
                "filter_enabled": true,
                "filter_cutoff_frequency": 4000.0,
                "filter_resonance_q": 2.0,
                "comment": "Textured wave with headroom for boosting."
            }
        ],
        "right": [
            {
                "type": "sawtooth",
                "frequency": 600.0,
                "amplitude": 0.5,
                "filter_enabled": true,
                "filter_cutoff_frequency": 4000.0,
                "filter_resonance_q": 2.0,
                "comment": "Textured wave with headroom for boosting."
            }
        ],
        "ambient": []
    },
    "vas_va0_smoothing": 0.1,
    "modulation_matrix": [
        {
            "enabled": true,
            "source": "TCode: V-A0",
            "target": "left.0.filter_cutoff_frequency",
            "amount": 3000.0,
            "mode": "additive",
            "comment": "BIPOLAR: Negative V-A0 subtracts from cutoff (Muffle). Positive adds (Brighten)."
        },
        {
            "enabled": true,
            "source": "TCode: V-A0",
            "target": "right.0.filter_cutoff_frequency",
            "amount": 3000.0,
            "mode": "additive",
            "comment": "BIPOLAR: Negative V-A0 subtracts from cutoff (Muffle). Positive adds (Brighten)."
        },
        {
            "enabled": true,
            "source": "TCode: V-A0",
            "target": "left.0.amplitude",
            "amount": 0.5,
            "mode": "additive",
            "clamp_min": 0.5,
            "comment": "Clamp Min = base amplitude (0.5) so insertion keeps the base level; only Withdrawal (Positive) boosts volume."
        },
        {
            "enabled": true,
            "source": "TCode: V-A0",
            "target": "right.0.amplitude",
            "amount": 0.5,
            "mode": "additive",
            "clamp_min": 0.5,
            "comment": "Same as the left channel."
        }
    ]
}
```

</details>

---

## 15. Physics Demo: Elasticity & Impact

This scene demonstrates the two physics engines working in tandem to simulate a heavy, elastic object.

*   **Concept Demonstrated:** `Transient Impulse` (Impact) + `Spatial Phase Displacement` (Elasticity).
*   **Core Principle:**
    *   **Elasticity:** We modulate `spatial_phase_offset` with `Speed` using a **Negative** amount. This causes the sensation to "tear apart" or gap in the middle where speed is highest, and fuse back together at the ends where speed is zero.
    *   **Impact:** We use `Transient Impulse` to drive a sub-bass thud on the Ambient channel. This triggers only on **Jolt** (direction change/acceleration spike).

### How It Works
*   **Motion:** A `sine` wave loop. Speed is highest in the center, zero at the ends.
*   **The Tear:** As the motion accelerates toward the center, the Phase Offset goes negative, creating a momentary gap in sensation (stretching to the breaking point).
*   **The Thud:** As the motion slows and reverses at the ends, the "stretch" relaxes (solidifying the sensation), immediately followed by a physics-based "Thud" from the Ambient channel as the direction changes.

### How to Use
1.  Load the scene and **start the Internal Loop**.
2.  **Feel the Middle:** Notice how the sensation feels "thin" or broken in the fast center of the cycle.
3.  **Feel the Ends:** Notice how it becomes "solid" at the turnaround, accompanied by a deep, resonant thud.
4.  **Experiment:** Go to **Modulation Matrix**. Change the `spatial_phase_offset` amount from `-0.4` (Tear) to `0.4` (Smear). Now the object will feel "fat" or wide in the middle instead of broken.

<details>
<summary>Click to view JSON for "Physics Demo: Elasticity & Impact"</summary>

```json
{
    "preset_metadata": {
        "preset_name": "Example 15: Physics Demo (Elasticity & Impact)",
        "author": "AEB Systems Architect",
        "description": "Demonstrates the Physics Engine. 1. Speed causes the sensation to 'tear' apart (Elasticity). 2. Direction changes trigger a sub-bass thud (Transient Impulse).",
        "key_features": [
            "Internal: Transient Impulse",
            "Dynamic Phase Displacement",
            "Mass-Spring-Damper Physics"
        ]
    },
    "loop_motion_type": "sine",
    "static_loop_time_s": 0.8,
    "impulse_mass": 0.5,
    "impulse_spring": 80.0,
    "impulse_damping": 5.0,
    "sound_waves": {
        "left": [
            { "type": "sine", "frequency": 600.0, "amplitude": 0.8, "pan": -1.0 }
        ],
        "right": [
            { "type": "sine", "frequency": 600.0, "amplitude": 0.8, "pan": 1.0 }
        ],
        "ambient": [
            {
                "type": "sine",
                "frequency": 100.0,
                "amplitude": 0.0,
                "pan": 0.0,
                "comment": "THE CHASSIS: This low wave only rings on impact."
            }
        ]
    },
    "modulation_matrix": [
        {
            "enabled": true,
            "source": "Internal: Transient Impulse",
            "target": "ambient.0.amplitude",
            "amount": 1.0,
            "mode": "additive",
            "comment": "Additive from a base of 0.0 so the chassis rings in proportion to the impact instead of a fixed level."
        },
        {
            "enabled": true,
            "source": "Primary Motion: Speed",
            "target": "Master.spatial_phase_offset",
            "amount": -0.4,
            "mode": "additive",
            "comment": "Additive from a base of 0.0 so the tear scales with speed (negative offset = anti-phase pulling apart)."
        }
    ]
}
```

</details>

---

## 16. The Living Drone (Organic Drift)

This scene demonstrates the **"Drift"** engine. Unlike an LFO which repeats perfectly, Drift wanders aimlessly like wind or tide. This is essential for long sessions to prevent the brain from filtering out the sensation ("habituation").

*   **Concept Demonstrated:** `Internal: Drift` -> `Filter Cutoff` & `Pan`
*   **Core Principle:** We use Drift to subtly shift the **texture** (Filter) and **location** (Pan) of a sound. This makes the sensation feel "alive" and unscripted, as if it is shifting its weight or breathing.

### How It Works
A `pink_noise` wave is placed on the **Ambient Channel**.
*   **Drift -> Filter:** The Drift signal slowly opens and closes the lowpass filter. The sound "breathes" (gets brighter and darker).
*   **Drift -> Pan:** The wave starts panned Hard Left (`-1.0`). The Drift signal adds up to `2.0` to the pan. This causes the sound to wander slowly across the entire stereo field, sometimes lingering on the left, sometimes drifting to the right.

### How to Use
1.  Load the scene and **start the Internal Loop**.
2.  **Close your eyes.** Focus on the "shhh" texture.
3.  Notice how it doesn't just pulse up and down. It wanders. It gets brighter, then darker. It drifts slightly left, then holds, then drifts right.
4.  Go to **Source Tuning**. Try increasing **Drift Speed** to see it become "nervous," or decrease it to make it "sleepy."

<details>
<summary>Click to view JSON for "The Living Drone"</summary>

```json
{
    "preset_metadata": {
        "preset_name": "Example 16: The Living Drone",
        "author": "AEB Systems Architect",
        "description": "Demonstrates 'Internal: Drift'. A Pink Noise drone is modulated by the organic Drift signal. It slowly shifts tone (Filter) and position (Pan), mimicking a living, breathing entity.",
        "key_features": [
            "Internal: Drift",
            "Organic Modulation",
            "Anti-Habituation"
        ]
    },
    "internal_drift_speed": 0.3,
    "internal_drift_octaves": 3,
    "static_loop_time_s": 2.0,
    "sound_waves": {
        "left": [],
        "right": [],
        "ambient": [
            {
                "type": "pink_noise",
                "frequency": 100.0,
                "amplitude": 0.6,
                "pan": -1.0,
                "filter_enabled": true,
                "filter_type": "lowpass",
                "filter_cutoff_frequency": 600.0,
                "filter_resonance_q": 1.0,
                "comment": "Base Pan is -1.0 (Left). Drift adds +2.0 to sweep full width."
            }
        ]
    },
    "modulation_matrix": [
        {
            "enabled": true,
            "source": "Internal: Drift",
            "target": "ambient.0.filter_cutoff_frequency",
            "amount": 1500.0,
            "mode": "additive",
            "comment": "Drift opens the filter (breath in)"
        },
        {
            "enabled": true,
            "source": "Internal: Drift",
            "target": "ambient.0.pan",
            "amount": 2.0,
            "mode": "additive",
            "comment": "Drift shifts the stereo image from Left (-1.0) to Right (1.0)"
        }
    ]
}
```

</details>