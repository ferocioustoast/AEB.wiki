### **AEB Scene File: Technical Specification v2.15**

#### **I. Document Purpose**

This document provides a complete technical specification for the JSON-based scene format used by the Audio E-stim Bridge (AEB). It is intended for both advanced human users and for AI models tasked with generating valid scene files. The specification details the file structure, all available parameters, their valid ranges, and the logic governing their interaction.

#### **II. File Types: Single Scene vs. Scene Pack**

An AEB `.json` file can represent one of two structures:

1.  **Single Scene:** A standard JSON object containing parameters for a single sound design (e.g., `sound_waves`, `modulation_matrix`). This is the default format.
2.  **Scene Pack:** A special JSON object that contains a top-level key named `"scene_playlist"`. This key holds a dictionary where each value is a complete Single Scene definition. This allows a single file to contain an entire multi-scene experience.

When generating a Scene Pack, the AI should structure the file as described in **Section XXVII**.

#### **III. Control Hierarchy: Global vs. Scene**

AEB uses a strict control hierarchy to prevent conflicts between a user's personal setup and the logic within a loaded scene.

1.  **Global Layer (User's `config.yaml`):** The user defines **Global Hotkeys** and **Global Actions** (e.g., "Press F1 to transition to Scene 1"). These settings are personal, persistent, and are never included in a shareable `.json` file. Global Actions always have the highest priority.
2.  **Scene Layer (Loaded `.json` file):** A scene can contain its own **Scene Hotkeys** and a **Modulation Matrix**. A hotkey press will only be processed by the Modulation Matrix if it does **not** match a Global Action first.

An AI should focus on generating **Scene Hotkeys** and **Modulation Matrix** rules. It should not attempt to generate Global Actions.

#### **IV. The Hierarchy of Sensation: Primary Motion vs. Modulation**

This is the most critical concept to understand when designing a scene. AEB's engine makes a fundamental distinction between two types of control signals:

1.  **Primary Motion Sources:** These are the signals that create the core sensation of **movement and position**. There is only ever **one** active Primary Motion Source at a time, determined by a priority system. The active source signal passes through an **Inertial Mass Filter** before driving the main panner (crossfader or Motion Mapper) for the Left and Right Action Channels. The canonical Primary Motion Sources are:
    *   `TCode: L0` (from an external device)
    *   `Internal: Loop` (the built-in automatic generator)
    *   `Screen Flow: Position` (derived from video analysis)
    *   **`Internal: Primary Motion Driver`**: A special, high-priority modulation target that allows a scene's internal logic to temporarily override all other inputs and seize control of the main panner.

2.  **Modulating Sources:** These signals **do not create movement on their own**. Instead, they **modify the parameters** of the audio generators or other system components. Examples include:
    *   `System LFOs`: Provide rhythmic pulses (either at a fixed tempo or synchronized to physical motion) to modulate parameters like `amplitude` or `frequency`. They create a "beat" or "pulse" but not a sensation of directional travel.
    *   `Internal: Drift`: A smooth, organic, non-repeating signal (1D Gradient Noise). Ideal for modulating filters or panning to mimic natural, breathing motion.
    *   `Internal: Time`: A slow-moving ramp, perfect for gradually increasing the intensity or speed of an effect over a long period.
    *   `Internal: Tension`: A physics-derived value representing skin stretch (static friction).
    *   `Internal: Shear`: A physics-derived value representing directional drag.
    *   **`Internal: Adhesion Snap`**: A physics-derived transient representing "stiction" breakaway. Creates a sharp "pluck" or "crunch" when resuming motion after a pause.
    *   `Internal: System Excitation`: A physics-derived value representing the "heat" or intensity of the current session, used for long-term evolution.
    *   **`Internal: Spatial Heat`**: A localized memory value representing how much the *current specific position* on the device has been rubbed/stimulated recently. Simulates friction burn or soreness.
    *   `Internal: Kinetic Stress`: A fast-acting signal representing "friction" or mechanical load, spiking during sudden acceleration or rough handling.
    *   `Internal: Kinetic Impact`: A physics-derived signal representing the collision force when motion hits the mechanical limits (0.0 or 1.0) with velocity. Creates "thud" or "wall" sensations.
    *   `Internal: Transient Impulse`: A physics-derived ripple/impact signal that triggers on jolt/acceleration spikes.
    *   **`Internal: Rhythmic Trance`**: A behavioral signal that rises toward 1.0 when motion maintains a steady, predictable rhythm, and falls to 0.0 when erratic.
    *   **`Internal: Spatial Texture`**: A signal oscillating based on **distance traveled**, not time. It simulates physical surface topology (ridges, bumps) using either procedural waveforms or a custom-drawn map.
    *   `Primary Motion: Velocity`: A continuous signal representing the speed of the sweep, allowing for effects that react differently to going down vs. going up.
    *   `Primary Motion: Direction`: A stateful signal (Uni/Bi) indicating the *current direction of travel*. Perfect for simulating Anisotropic Haptics (textures that feel different when moving forward vs. reverse, even at very slow speeds).
    *   **`Internal: Directional Bias`**: A normalized (`0.0` to `1.0`) signal derived from velocity and a bias weight. Used to create asymmetrical sensations without manual velocity mapping.
    *   **`Internal: Differential Potential`**: A signal representing stereo spread (0.0 = Center, 1.0 = Edge). Useful for applying effects only at the physical extremes of a movement.
    *   `TCode: V-A0`: A bipolar "Pneumatics" signal representing air pressure (Suction/Compression) based on velocity and positional seal.
	
> 📝 **AEB is a completely solid-state device. "Motion" in this engine strictly refers to the mathematical audio panning signal across stationary electrodes, creating a phantom sensory illusion, not physical displacement.**

**The Law of Audibility: Activity is Required**
For any sound to be produced by the AEB engine, the **Volume Ramping** system must consider the application to be "active." This "active" state is triggered **exclusively** by an active **Primary Motion Source**.

> ⚠️ **If no Primary Motion Source is active, the master volume will ramp down to zero, and all channels (including the Ambient channel) will be silenced.**

### **Frequency-Compensated Amplitude**

Nerve sensitivity to electrical stimulation is non-linear and frequency-dependent. Lower frequencies (300Hz-1000Hz) possess a higher perceived "somatic weight" and can easily mask high-frequency detail (5000Hz-10000Hz). To achieve a balanced "Full-Spectrum" sensation where both the anchor and the detail are felt with equal presence, amplitude must be scaled inversely to frequency.

## **The Power Equivalence Formula**
To calculate the target amplitude ($A_t$) for a high-frequency wave based on a known comfortable low-frequency reference ($A_r$), use the **Square-Root Ratio**:

$$A_t = A_r \times \sqrt{\frac{F_t}{F_r}}$$

*   $F_r$: Reference (Lower) Frequency in Hz.
*   $A_r$: Reference Amplitude (0.0 - 1.0).
*   $F_t$: Target (Higher) Frequency in Hz.
*   $A_t$: Resulting Target Amplitude.

**Design Heuristic:**
This formula provides a baseline for "Harmonic Balance." In practice, frequencies above 8kHz may require an additional **10-15% amplitude boost** (Exponential Compensation) due to the precipitous drop in nerve recruitment at ultra-high ranges.

**Implementation Example:**
If a scene uses a **400Hz** anchor at **0.2** amplitude, a **6400Hz** detail layer should be set to **0.8** to maintain perceived power parity ($\sqrt{6400/400} = 4$; $0.2 \times 4 = 0.8$).

**Architectural Pattern: Creating an Ambient-Only Scene**
To create a scene that has a background sensation (like a pulse or throb) without any back-and-forth motion, you must use a specific two-part pattern:
1.  **Activate a Primary Motion Source:** The `Internal: Loop` must be running.
2.  **Use the Ambient Channel:** Place all of your audible waveforms on the **Ambient Channel**. By default, this channel is not affected by the main panner, so you will feel its sensation without feeling the back-and-forth motion from the `Internal: Loop`.

#### **V. Modulation Capabilities & Limitations**

The general principle of the AEB engine is that **all numerical, boolean, and specific string parameters are modulatable unless explicitly excluded.** This provides maximum creative flexibility. The Modulation Matrix is the tool used to control these parameters in real-time.

The following parameters are **intentionally excluded** from real-time modulation for critical safety and stability reasons. An attempt to modulate these will be ignored by the engine.

| Excluded Parameter(s) | Rationale for Exclusion |
| :--- | :--- |
| **Waveform `type`** | **Safety Critical.** Modulating a generator's core synthesis algorithm in the audio thread risks phase discontinuities, which can manifest as dangerous, high-voltage audio clicks. The safe method to switch textures is to use multiple waves and modulate their `gate` or `amplitude`. A generator's core algorithm is a static **definition** and is not modulatable. |
| **Complex Objects** (`positional_mapping`, `spatial_mapping`, `spatial_frequency_map`, `spatial_filter_map`, `spatial_morph_map`, `positional_ambient_mapping`, `loop_ranges`, `spatial_texture_map_custom`) | **Architectural Limitation.** The engine is not designed to safely modify the structure of complex objects (dictionaries, lists of lists) in a real-time loop. |
| **One-Shot Timer Triggers** (`delay_...` params) | **System Stability.** Modulating these parameters would risk spawning an uncontrollable number of `threading.Timer` objects, leading to resource exhaustion and critical application failure. |
| **File Paths** (`sampler_filepath`) | **Performance Critical.** Modulating a file path would require the real-time engine to perform blocking I/O operations (filesystem checks, cache lookups), which would cause catastrophic audio stuttering. |

#### **VI. Core Concepts & Sensation Design**

1.  **Nerve Activation (Frequency & Depth):** The *carrier frequency* of a waveform determines its texture and perceived depth.
    *   **Low Frequencies (< 400Hz):** Concentrate energy on the surface, creating sharp, detailed, and frictional textures.
    *   **High Frequencies (> 800Hz):** Penetrate deeper, creating smooth, full, and deep sensations of pressure.

2.  **Temporal Coding (Pulse Rate & Rhythm):** The frequency of a modulating signal (like an LFO) determines the perceived rhythm.
    *   **< 35Hz ("Rhythmic Zone"):** Perceived as distinct events, like taps or vibrations.
    *   **> 55Hz ("Smooth Zone"):** Pulses merge into a single, continuous, smooth sensation or hum.

3.  **Layering (Action vs. Ambience):** AEB features a three-channel audio architecture:
    *   **Action Channels (Left & Right):** Form a traditional stereo pair, panned by the active Primary Motion Source.
    *   **Ambient Channel:** A separate, independent stereo field for creating an environmental **"bed" of sensation**.

4.  **Data Synthesis (Virtual & Analytic Sources):** AEB analyzes the derivatives of a Primary Motion Source (Speed, Acceleration, Jolt) to synthesize virtual physical axes (Twist, Pressure, Texture, Pneumatics) and thermodynamic states (Excitation, Heat, Stress), allowing scenes to react physically to the character and quality of the input motion.

5.  **Signal Integrity & Clipping Prevention:** A multi-stage system unconditionally prevents audio clipping, which is a physical safety risk.

#### **VII. The Hybrid Layered Rendering Engine**

To create complex, multi-layered sensations, a scene designer should use the **`"layered"`** `panning_law`. This activates a powerful rendering model that treats each wave on the Action Channels as one of two types: a **Moving Layer** or a **Zonal Layer**.

1.  **Moving Layers (The Sensation of Motion):**
    *   **Definition:** A wave that does **not** have `spatial_mapping` enabled.
    *   **Behavior:** These waves are mixed together into a single stereo field based on their individual `pan` settings. This entire field is then panned left and right by the **Global Panner** (governed by `tactile_power`, `linear`, etc.).
    *   **Purpose:** To create the core sensation of a moving object or point of contact.

2.  **Zonal Layers (The Sensation of Place):**
    *   **Definition:** A wave that **does** have `spatial_mapping` enabled.
    *   **Behavior:** These waves **completely bypass the Global Panner**. Their volume on the Left and Right channels is determined *exclusively* by their `spatial_mapping` curves, which act as **positional volume gates**.
    *   **Purpose:** To create stationary textures that appear, disappear, or change character as the Moving Layers pass through their defined zones.

By combining one or more Moving Layers with any number of Zonal Layers, a designer can construct a complete, physically-modeled object with a distinct moving part and a detailed, stationary environment.

For the purposes of all positional calculations, the coordinate system is consistent:
*   `0.0`: Represents the Proximal End of the path, corresponding to Left Channel dominance.
*   `1.0`: Represents the Distal End of the path, corresponding to Right Channel dominance.

> **Note on Directionality:** A common physical interaction (like entry/insertion) often starts at the Distal End (`1.0`) and moves toward the Proximal End (`0.0`). The Primary Motion Source (e.g., an external script) is responsible for providing the position values in the correct order for the desired effect.

---

#### **VIII. Translating Sensation to Parameters: A Guide for Generation**

| Technical Parameter / Concept                  | Sensory Effect & Character           | Design Heuristics & Best Practices                                                                                                                                        |
| :--------------------------------------------- | :----------------------------------- | :------------------------------------------------------------------------------------------------------------------------------------------------------------------------ |
| **`frequency`** (Carrier)                      | **Texture & Depth.**                 | **Low (20-400 Hz):** Sharp, buzzy, frictional, surface-level. <br> **Mid (400-800 Hz):** Classic rumble. <br> **High (800-4000+ Hz):** Smooth, deep, pressurizing, penetrating. |
| **`type`** (Waveform)                          | **Sharpness & Character.**           | **`sine`:** Smoothest, purest pressure. **`square`:** Buzzy, electric. **`sawtooth`:** Sharp, frictional, rough. **`pink_noise`:** Full, static-like. **`pulsetrain`:** Percussive taps/heartbeat (windowed bursts of a carrier). |
| **`shape_morph`**                              | **Timbral Character.** Morph between Smooth (Sine) and Buzzy (Square). | **-1.0:** Pure Sine (Smooth, Deep Pressure). <br> **0.0:** Base waveform (e.g., Sawtooth). <br> **+1.0:** Pure Square (Buzzy, Electric Edge). |
| **`phase_jitter_amount`**                      | **Micro-chaos / Friction.**          | **0.0:** Clean, digital, sterile. <br> **0.2:** Matte, dry, realistic drag. <br> **1.0:** Rough, sandy, heavy friction (or granular scrubbing on Samplers). |
| **`phase_offset`** / **`channel_phase_blend`** | **Phase / Strength Blend.** | **`phase_offset`**: a single wave's own start phase, 0.00-1.00 of a turn (0.50 = 180°). **`channel_phase_blend`** (Master): Right relative to Left. **0.00:** in-phase — both loops push together (full strength). **1.00:** fully anti-phase — the channels cancel in the shared return, so overall strength drops. Modulate `Master.channel_phase_blend` to make the sensation swell and fade. **Test at reduced amplitude.** |
| **`pulse_rate_hz`** (`pulsetrain`)             | **Burst Rhythm.**                    | **< 35 Hz:** Distinct taps/heartbeat. <br> **> 55 Hz:** Merged, smooth hum. <br> **100-200 Hz + jitter:** Anti-numbing "alive tingle". |
| **`pulse_jitter`** / **`pulse_omit`** (`pulsetrain`) | **Stochastic Timing / Crackle.**  | **Jitter (0.0-1.0):** Randomizes inter-pulse intervals - feels alive, slows nerve numbing, stings less during fast motion. <br> **Omit (0.0-0.95):** Randomly skips pulses - organic "crackle". |
| **`spectral_tilt`**                            | **Friction Heat / Edge.**            | **0.0:** Standard additive harmonic series. **1.0:** Adds a full high-freq sawtooth buzz. Use `Primary Motion: Speed` to map Tilt for dynamic "heat" during fast motion. |
| **`odd_even_bias`**                            | **Hollowness / Body.**               | **-1.0 (Odd):** Suppresses even harmonics (Square-like, hollow). **+1.0 (Even):** Suppresses odd harmonics (Octave shift). Modulate to morph timbre shape. |
| **`spatial_texture_density`**                  | **Surface Roughness/Detail.**        | Controls the number of "bumps" per unit of distance. **Low (1-10):** Large, distinct ridges. **High (40-100):** Fine, zipper-like texture. (Ignored if `custom` map is used). |
| **`Internal: Adhesion Snap`**                  | **Stiction / Pluck.**                | The sharp transient created by breaking static friction after a pause. Creates a "crunch" or "pop" at turnarounds. Modulate `adhesion_snap_magnitude` to control intensity. |
| **`Internal: Spatial Heat`**                   | **Localized Soreness / Burn.**       | Use `Additive` modulation to boost intensity or sharpness *only* at spots that have been rubbed repeatedly. |
| **`Internal: Spatial Heat` (Inverse)**         | **Localized Numbing.**               | Use `Multiplicative` modulation (negative amount) to reduce sensitivity at over-stimulated spots. |
| **`Internal: Rhythmic Trance`**                | **Entrainment / Flow State.**        | Modulate parameters to change upon reaching rhythmic consistency. Breaks (shatters) if the rhythm is lost. |
| **Beat Frequencies**<br>(`freq_1` vs `freq_2`) | **Vibration, Throbbing, Wobble.**    | **Primary method for creating vibration**. Use two `sine` waves with a small frequency difference (e.g., 400 Hz and 415 Hz).                                              |
| **Filter `type` & `cutoff_frequency`**         | **Tone, Brightness, Muffled/Sharp.** | **`lowpass`:** Duller, 'thumpier'. **`highpass`:** Thinner, 'hissier'. **`formant`:** Biological, hollow, wet. Modulating `cutoff_frequency` creates "wah-wah" (LP/HP) or changes "throat size" (Formant). |

##### **Sampler Modes: Time vs. Texture**

The Sampler supports multiple playback modes (`sampler_loop_mode`) that drastically change the sensation.

| Mode | Sensation | Use Case | Notes |
| :--- | :--- | :--- | :--- |
| **`Forward Loop`** | **Rhythmic / Musical.** Plays the sample over and over. | Creating a "heartbeat", "engine", or "pulse" that continues regardless of motion. | Pitch is controlled by `sampler_frequency`. |
| **`Scrub`** | **Physical Surface.** The audio file becomes a terrain map. Playback position is locked to `Primary Motion: Position`. | Simulating dragging a probe across a physical texture (e.g., sandpaper, ridges). | **Pitch is controlled by movement speed.** Fast = High Pitch. Slow = Low Pitch. <br> **Sting Warning:** Low frequency samples (<200Hz) will feel "stingy" or "biting" at slow speeds. Use **Highpass** filters or **Noise** samples for better texture. |
> 📝 **Nerves feel voltage, not audio. Just because an audio sample sounds like something, does not necessarily mean it will feel like that. It will feel like the shape of the audios waveform not the texture of what it sounds like.**
##### **Choosing a Panning Law: A Guide to Sensation**

The `panning_law` setting is a critical choice that defines the rendering model for the scene.

| Panning Law         | Sensory Character                                                                                                                                                     | Technical Reason                                                                                                                                             | Best For...                                                                                                                                                                |
| :------------------ | :-------------------------------------------------------------------------------------------------------------------------------------------------------------------- | :----------------------------------------------------------------------------------------------------------------------------------------------------------- | :------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| **`tactile_power`** | **(Default & Recommended for simple motion)** A consistent feeling of movement and a constant perceived intensity across the entire range. Lacks layering capabilities.   | A segmented linear curve with a mathematically compensated center point (`sqrt(0.5)`). Provides constant *electrical power* and a linear feel.               | Simple, single-layer motion scenes where all textures should move together as one object.                                                                                  |
| **`layered`**       | Enables the Hybrid Layered Rendering engine, allowing for a mix of moving and stationary/zonal sensations. Maximum creative power. | Separates waves into a "Moving Bus" (globally panned) and a "Stationary Bus" (spatially mapped), which are summed at the end.                                 | Creating complex, physically-modeled objects (like a moving "opening" and a stationary "interior"), or scenes with position-dependent textures.                        |
| **`linear`**        | A very distinct feeling of "travel," but with a noticeable drop in intensity in the center.                                                                         | The rate of change (slope) is constant, providing clear positional feedback. However, the total electrical power drops by 50% at the midpoint.               | Scenes where maximum positional detail at the ends is more important than a strong center presence.                                                                        |
| **`equal_power`**   | A strong sensation in the center, but a "numb" or "pressure" feeling with little sensation of movement at the extreme ends.                                             | A sinusoidal curve that maintains constant *perceived loudness for audio*. The rate of change is very slow at the ends, sacrificing tactile motion feedback. | Scenes designed to have distinct "hotspots" rather than a smooth, continuous glide.                                                                                      |
| **`custom`**        | User-defined via the Motion Mapper.                                                                                                                                   | The curve is defined by the `positional_mapping` object in the scene file.                                                                                   | Advanced designs requiring a single, asymmetrical, or non-linear panning curve for all moving layers.                                                                      |

##### **Formant Filter & Vowel Morphing**

The `formant` filter type allows the system to simulate biological resonance by modeling the human vocal tract. This changes the meaning of standard filter parameters.

| Formant Mode Parameter | Mapped Technical Parameter | Description |
| :--- | :--- | :--- |
| **Vowel Morph** | `filter_formant_vowel` (0.0 - 1.0) | Interpolates between vowel shapes. <br> **0.0:** Deep, hollow "U" / "O". <br> **0.5:** Open "A". <br> **1.0:** Tight, buzzy "E" / "I". |
| **Formant Shift** | `filter_cutoff_frequency` (Hz) | Scales the size of the vocal tract. <br> **< 1000Hz:** "Giant", deep throat, chesty resonance. <br> **1000Hz:** Neutral/Human. <br> **> 1000Hz:** "Chipmunk", small, tight resonance. |
| **Formant Intensity** | `filter_resonance_q` | Controls the "singing" quality of the filter. High values make the vowel distinct; low values make it subtle and muffled. |

##### **Comb Filter & Flanging**

The `comb` filter type is a short delay line that reinforces or cancels frequencies at regular spacings (the "teeth" of a comb). It is the tool for metallic, resonant, and phaser/flanger-style textures.

| Comb Mode Parameter | Mapped Technical Parameter | Description |
| :--- | :--- | :--- |
| **Comb Pitch** | `filter_cutoff_frequency` (Hz) | Sets the spacing of the comb teeth. The delay line length is derived from this value, so sweeping it slides the teeth across the spectrum. |
| **Delay Override** | `filter_delay_ms` (ms, 0-50) | Sets an explicit delay line length. When greater than `0.0`, it overrides the cutoff-derived delay; `0.0` uses `filter_cutoff_frequency`. |
| **Amount / Depth** | `filter_resonance_q` | Sets the feedback (or feed-forward) amount. Mapped and **hard-clamped to 0.95** for stability. Higher values ring longer and resonate harder. |
| **Character** | `comb_feedforward` | `false` = **feedback comb**: resonant, plucked-string/singing character. `true` = **feed-forward comb**: gentler, classic flanger/"jet" whoosh. |

*   **Flanging / Sweeping:** Because `filter_cutoff_frequency` sets the comb pitch, the `filter_cutoff` LFO target (see Section XVI) sweeps the teeth automatically for a flanger effect. A slow LFO gives a liquid sweep; a fast one gives a metallic warble.
*   **Mixing:** Use `filter_mix` (0.0-1.0) to blend the comb output with the dry signal. A partial mix (e.g. 0.5) is the classic flanger sound; a full mix (1.0) is the raw comb.

##### **Phase-Locked Modulation Patterns**
*   **Rhythmic Expansion (The "Lung" Effect):**
    Create a System LFO, set its mode to **"Sync to Motion"**, and set the **Multiplier** to `1.0`. In the Modulation Matrix, map this LFO's Unipolar output to the `amplitude` of a low-frequency (e.g., 200Hz) Sine wave. The base pressure will expand and contract in time with the motion.
*   **Dynamic Grip:**
    Using the same synced LFO, map its output to the `filter_cutoff_frequency` of a texture layer. This simulates a "squeezing" sensation that tightens and loosens in perfect sync with the rhythmic motion.
*   **Excitation Panting:**
    Set a Modulation Matrix rule: `Internal: System Excitation` -> `System LFO.<name>.sync_multiplier` (Amount: `2.0`). As the session continues, the "breathing" rhythm naturally doubles in speed relative to the sweep.

---

#### **IX. Advanced Design Principles & Heuristics**

1.  **The Principle of Elegance:** Always seek the simplest possible implementation. An elegant design is more robust and performant.
2.  **The Driver Principle:** A modulation rule's `conditions` only determine *if* it is active. The `source` value provides the raw energy that drives the effect.
3.  **The Reversibility Principle (for Meta-Modulation):** A rule that `set`s a parameter should have a corresponding rule to restore its default state.
4.  **The Law of Temporal Stability (for State Machines):** A rule to reset a state variable should trigger on the *next intended input*, not on the current state itself, to prevent race conditions.
5.  **Choosing the Right Autonomous Motion Engine:**
    *   **For Dynamic Speed:** Use the `Internal: Loop` and modulate `Loop.time_s`.
    *   **For Complex Patterns:** Use a `System LFO` as the source for the `Internal: Primary Motion Driver`.

---

#### **X. JSON File Structure**

The following sections detail all valid keys that can be included in a **Single Scene** definition.

##### **`preset_metadata` (object)**

| Key | Type | Description |
| :--- | :--- | :--- |
| `"preset_name"` | string | The display name of the scene. |
| `"author"` | string | The creator of the scene. |
| `"version"` | string | A version number for the scene (e.g., "1.0"). |
| `"control_type"`| string | The intended control method (e.g., "T-Code L0", "Internal Loop"). |
| `"description"` | string | A paragraph describing the scene's concept and feeling. |
| `"key_features"`| array of strings | A list of the most important effects or sensations. |
| `"usage_notes"` | string | Instructions or tips for using the scene effectively. |

##### **`sound_waves` (object)**
Contains `"left"`, `"right"`, and `"ambient"` keys, each holding an array of Waveform objects.

---

#### **XI. Waveform Parameters (for each object in a `sound_waves` array)**

| Parameter                   | Type    | Default                               | Modulatable | Description                                                                                                                                                                                                                                                                                                                                                                                                                       |
| :-------------------------- | :------ | :------------------------------------ | :---------- | :-------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `type`                      | string  | `"sine"`                              | No          | The fundamental shape of the oscillator.                                                                                                                                                                                                                                                                                                                                                                                          |
| `frequency`                 | float   | `987.0`                               | Yes         | The base pitch in Hertz (Hz). Determines the core texture.                                                                                                                                                                                                                                                                                                                                                                        |
| `amplitude`                 | float   | `1.0`                                 | Yes         | The volume or intensity of this specific wave.                                                                                                                                                                                                                                                                                                                                                                                    |
| `duty_cycle`                | float   | `1.0`                                 | Yes         | For `square` waves, the pulse width. For others, a 'stutter' effect.                                                                                                                                                                                                                                                                                                                                                              |
| `shape_morph`               | float   | `0.0`                                 | Yes         | Bipolar timbral morphing control (-1.0 to 1.0). At 0.0, the generator's `type` is produced. At -1.0, the output morphs to a pure sine wave. At +1.0, it morphs to a pure square wave. Affects `sine`, `square`, `sawtooth`, `triangle`, and `additive` types.                                                                                                                                                                         |
| `phase_jitter_amount`       | float   | `0.0`                                 | Yes         | Adds random phase noise (0.0-1.0). Simulates friction, grit, or granular textures on Samplers.                                                                                                                                                                                                                                                                                                                                    |
| `phase_offset`          | float   | `0.0`                                 | Yes         | A single wave's own start phase, `0.0`-`1.0` of a full turn (`0.5` = 180°; `0.0` and `1.0` are the same). On the Right channel the Master `channel_phase_blend` is added on top. Applies to `sine`, `square`, `sawtooth`, `triangle`, `additive`, and the `pulsetrain` carrier; ignored by noise and sampler. |
| `pulse_carrier`             | string  | `"sine"`                              | No          | For `pulsetrain` type. The waveform rendered inside each burst: `sine`, `square`, `sawtooth`, or `triangle`. `sine` is smoothest; avoid sharp carriers for sting-sensitive spots.                                                                                                                                                                                   |
| `pulse_window`              | string  | `"cosine"`                            | No          | For `pulsetrain` type. Burst envelope shape: `cosine` (softest), `triangle`, or `square` (percussive; safety edges are always applied).                                                                                                                                                                                                                             |
| `pulse_rate_hz`             | float   | `40.0`                                | Yes         | For `pulsetrain` type. Bursts per second (0.5-300). Below ~35 Hz = taps/heartbeat; above ~55 Hz = merged hum.                                                                                                                                                                                                                                                       |
| `pulse_width_ms`            | float   | `2.0`                                 | Yes         | For `pulsetrain` type. Duration of each burst in milliseconds (0.05-200). Short = crisp tick; long = fat thud.                                                                                                                                                                                                                                                      |
| `pulse_jitter`              | float   | `0.0`                                 | Yes         | For `pulsetrain` type. Stochastic timing (0.0-1.0). Randomizes each inter-pulse interval; anti-numbing, gentler on fast scripted motion.                                                                                                                                                                                                                            |
| `pulse_omit`                | float   | `0.0`                                 | Yes         | For `pulsetrain` type. Chance (0.0-0.95) that a scheduled pulse is randomly skipped. Adds organic crackle. Keep low when continuous sensation is needed.                                                                                                                                                                                                             |
| `gate`                      | boolean | `true`                                | Yes         | A switch to play/mute the wave instantly. Useful for logic gates. Modulate with `set`.                                                                                                                                                                                                                                                                                                                                            |
| `lfo_enabled`               | boolean | `false`                               | Yes         | Toggles the Low-Frequency Oscillator on or off for this wave.                                                                                                                                                                                                                                                                                                                                                                     |
| `lfo_target`                | string  | `"amplitude"`                         | Yes         | The parameter the LFO modulates: `amplitude`, `frequency`, `duty_cycle`, `pan`, `phase_jitter_amount`, or `filter_cutoff` (only when `filter_enabled`; sweeps any filter type, and a comb filter becomes a flanger). Pulsetrain waves also accept `pulse_rate`, `pulse_width_ms`, `pulse_jitter`, `pulse_omit`. |
| `lfo_waveform`              | string  | `"sine"`                              | Yes         | The shape of the modulating LFO wave.                                                                                                                                                                                                                                                                                                                                                                                             |
| `lfo_frequency`             | float   | `1.0`                                 | Yes         | The speed of the LFO in Hz, creating the rhythm.                                                                                                                                                                                                                                                                                                                                                                                  |
| `lfo_depth`                 | float   | `0.5`                                 | Yes         | How strongly the LFO affects its target parameter.                                                                                                                                                                                                                                                                                                                                                                                |
| `filter_enabled`            | boolean | `false`                               | Yes         | Toggles the resonant filter on or off for this wave.                                                                                                                                                                                                                                                                                                                                                                              |
| `filter_type`               | string  | `"lowpass"`                           | Yes         | The type of filter: `lowpass`, `highpass`, `bandpass`, `notch`, `formant`, or `comb`.                                                                                                                                                                                                                                                                                                                                             |
| `filter_cutoff_frequency`   | float   | `1000.0`                              | Yes         | The threshold frequency (Hz). In `formant` mode, acts as **Formant Shift** (scale). In `comb` mode, sets the comb pitch (delay), unless `filter_delay_ms` overrides it.                                                                                                                                                                                                                                                          |
| `filter_resonance_q`        | float   | `0.707`                               | Yes         | The 'peak' or 'sharpness' of the filter. In `formant` mode, acts as **Formant Intensity**. In `comb` mode, acts as the feedback/feed-forward amount (hard-clamped to 0.95).                                                                                                                                                                                                                                                      |
| `filter_formant_vowel`      | float   | `0.0`                                 | Yes         | Only used if `filter_type` is `formant`. Morph position (0.0-1.0) between vowel states (U -> O -> A -> E -> I).                                                                                                                                                                                                                                                                                                                   |
| `filter_mix`                | float   | `1.0`                                 | Yes         | Wet/dry blend for **all** filter types. `1.0` = fully filtered, `0.0` = dry bypass. Use it to dial back a strong filter without switching it off.                                                                                                                                                                                                                                                                                |
| `filter_delay_ms`           | float   | `0.0`                                 | Yes         | Only used if `filter_type` is `comb`. The delay line length in ms (0-50). When `> 0` it overrides the cutoff-derived delay; `0.0` derives the delay from `filter_cutoff_frequency`.                                                                                                                                                                                                                                              |
| `comb_feedforward`          | boolean | `false`                               | No          | Only used if `filter_type` is `comb`. `false` = feedback comb (resonant, plucked-string character); `true` = feed-forward comb (gentler, flanger/"jet" character).                                                                                                                                                                                                                                                              |
| `ads_attack_time`           | float   | `0.0`                                 | Yes         | Time in seconds for the sound to reach full volume. Use small values (e.g., 0.05) on Zonal Layers to prevent "thumping".                                                                                                                                                                                                                                                                                                          |
| `ads_decay_time`            | float   | `0.0`                                 | Yes         | Time in seconds to fall to the sustain level.                                                                                                                                                                                                                                                                                                                                                                                     |
| `ads_sustain_level`         | float   | `1.0`                                 | Yes         | The volume level (0.0-1.0) held while triggered.                                                                                                                                                                                                                                                                                                                                                                                  |
| `adsr_release_time`         | float   | `0.1`                                 | Yes         | Time in seconds for the sound to fade to silence. Use small values (e.g., 0.15) on Zonal Layers to prevent "thumping".                                                                                                                                                                                                                                                                                                            |
| `muted`                     | boolean | `false`                               | No          | If `true`, this wave produces no sound.                                                                                                                                                                                                                                                                                                                                                                                           |
| `soloed`                    | boolean | `false`                               | No          | If `true`, only soloed waves will be heard.                                                                                                                                                                                                                                                                                                                                                                                       |
| `pan`                       | float   | (Omitted; Hard-panned to its channel) | Yes         | For Moving Layers, sets the initial stereo position. For Zonal Layers, sets the stereo anchor point.<br><br>(OMITTED KEY): The wave is hard-panned to the channel it resides in. A wave in the "left" array will be 100% Left. A wave in the "right" array will be 100% Right.<br><br>**`pan`: -1.0 to 1.0:** Explicitly sets the pan position. pan: -1.0 is functionally identical to omitting the key on a `left` channel wave. |
| `spatial_mapping`           | object  | `null`                                | Yes         | If enabled, designates this wave as a Zonal Layer. See Section XII.                                                                                                                                                                                                                                                                                                                                                               |
| `spatial_frequency_map`     | object  | `null`                                | No          | A position-locked frequency curve. `{"enabled": true, "curve": [[position, hz], ...]}`. Curve Y is absolute Hz (20.0-20000.0), applied as a ratio to the wave's base frequency after matrix rules and the wave LFO. Works in any panning law. See Section XII. |
| `spatial_filter_map`        | object  | `null`                                | No          | A position-locked filter cutoff curve. Curve Y is absolute Hz (20.0-20000.0). Requires the wave's filter to be enabled. Applied after matrix rules and the wave LFO. See Section XII. |
| `spatial_morph_map`         | object  | `null`                                | No          | A position-locked bipolar `shape_morph` offset. Curve Y is -1.0 to 1.0; the value is added to the current `shape_morph` and clamped. Applied after matrix rules and the wave LFO. See Section XII. |
| `comment`                   | string  | `""`                                  | No          | A non-functional text field for notes.                                                                                                                                                                                                                                                                                                                                                                                            |
| `harmonics`                 | array   | `[1.0, 0.0...]`                       | Yes*        | For `additive` type only. A list of exactly 16 float values (0.0-1.0). **No objects/dictionaries.** Frequency is fixed integer multiples. Individual harmonics are targetable via h1_amp through h16_amp.                                                                                                                                                                                                                         |
| `additive_waveform`         | string  | `"sine"`                              | Yes         | For `additive` type only. The base shape for each harmonic.                                                                                                                                                                                                                                                                                                                                                                       |
| `spectral_tilt`             | float   | `0.0`                                 | Yes         | For `additive` type only. `0.0` to `1.0`. Injects high-frequency content (1/n series) for brightness/buzz.                                                                                                                                                                                                                                                                                                                        |
| `odd_even_bias`             | float   | `0.0`                                 | Yes         | For `additive` type only. `-1.0` to `1.0`. Attenuates harmonics by parity. -1.0=Odd (Hollow/Square), +1.0=Even (Octave shift).                                                                                                                                                                                                                                                                                                    |
| `sampler_filepath`          | string  | `""`                                  | No          | For `sampler` type. Path to the audio file.                                                                                                                                                                                                                                                                                                                                                                                       |
| `sampler_frequency`         | float   | `0.0`                                 | Yes         | For `sampler` type. The target pitch to play the sample at. (Ignored in Scrub mode).                                                                                                                                                                                                                                                                                                                                              |
| `sampler_force_pitch`       | boolean | `false`                               | No          | For `sampler` type. If `true`, forces the original pitch.                                                                                                                                                                                                                                                                                                                                                                         |
| `sampler_original_pitch`    | float   | `100.0`                               | No          | The manually-defined original pitch if `sampler_force_pitch` is `true`.                                                                                                                                                                                                                                                                                                                                                           |
| `sampler_loop_mode`         | string  | `"Forward Loop"`                      | No          | For `sampler` type. `"Forward Loop"`, `"Off (One-Shot)"`, or `"Scrub"`.                                                                                                                                                                                                                                                                                                                                                           |
| `sampler_loop_start`        | float   | `0.0`                                 | Yes         | The start point of the loop as a percentage (0.0-1.0).                                                                                                                                                                                                                                                                                                                                                                            |
| `sampler_loop_end`          | float   | `1.0`                                 | Yes         | The end point of the loop as a percentage (0.0-1.0).                                                                                                                                                                                                                                                                                                                                                                              |
| `sampler_loop_crossfade_ms` | float   | `10.0`                                | Yes         | Duration in milliseconds to crossfade the loop point.                                                                                                                                                                                                                                                                                                                                                                             |
| `sampler_scrub_speed_limit` | float   | `80000.0`                             | Yes         | For `sampler` type (Scrub mode). Limits the maximum scrubbing frequency (Hz) to prevent dangerous voltage spikes during rapid input changes.                                                                                                                                                                                                                                                                                      |

---

#### **XII. Zonal Layers & Spatial Mapping (`spatial_mapping`)**

When a wave has its `"spatial_mapping"` object enabled, it becomes a **Zonal Layer**. This is the key to creating stationary textures or complex interior sensations. When the `panning_law` is set to `"layered"`, these waves **bypass the Global Panner entirely**. Their volume on the Left and Right channels is determined exclusively by their `spatial_mapping` curves, which act as **positional volume gates**.

The `"spatial_mapping"` object contains the following keys:

| Key             | Type    | Description                                                                                 |
| :-------------- | :------ | :------------------------------------------------------------------------------------------ |
| `"enabled"`     | boolean | The master switch to activate this feature for the wave.                                    |
| `"left_curve"`  | array   | An array of `[position, channel_gain]` points defining the gain curve for the Left channel. |
| `"right_curve"` | array   | An array of `[position, channel_gain]` points for the Right channel.                        |

The format for the curve arrays is identical to the main Motion Mapper (see Section XIV).

##### **Position-Locked Maps (`spatial_frequency_map`, `spatial_filter_map`, `spatial_morph_map`)**

Independently of the volume curves above, every wave can carry up to three **Position-Locked Maps** that lock synthesis parameters to motion position. They apply to any wave (Moving or Zonal), ignore the panning law, and do **not** require `spatial_mapping` to be enabled. Edit them from the inspector's **Spatial Mapping / Position-Locked Maps** panel (one checkbox + edit button per mapping).

| Key                        | Type   | Description                                                                    |
| :------------------------- | :----- | :----------------------------------------------------------------------------- |
| `spatial_frequency_map`    | object | Locks `frequency` to position. Curve Y is absolute Hz (20.0-20000.0).          |
| `spatial_filter_map`       | object | Locks `filter_cutoff_frequency` to position. Curve Y is absolute Hz (20.0-20000.0). Requires `filter_enabled`. |
| `spatial_morph_map`        | object | Offsets `shape_morph` by position. Curve Y is bipolar (-1.0 to 1.0).            |

Each map object contains:

| Key           | Type    | Description                                                  |
| :------------ | :------ | :----------------------------------------------------------- |
| `"enabled"`   | boolean | Master switch for this map.                                  |
| `"curve"`     | array   | An array of `[position, value]` points (position 0.0-1.0).   |

Behavior notes:

*   The maps are the **final stage** of the parameter chain: they apply after matrix rules, motion-feel, and the wave LFO.
*   The frequency and filter maps are **multiplicative** against the already-modulated value. The curve stores absolute Hz, which is baked into a ratio against the wave's configured `frequency` (or `sampler_frequency` for samplers) / `filter_cutoff_frequency`. LUTs are rebuilt whenever the wave's settings change, so edits apply live.
*   The morph map is a **bipolar offset**: its curve value (-1.0 to 1.0) is added to the wave's current `shape_morph` (including the Shapes Mix slider and any matrix/LFO modulation) and the result is clamped to -1.0..1.0.
*   Scalar maps are indexed by the raw motion position. The `spatial_phase_offset` shear only affects the volume curves, not the parameter maps.
*   These objects cannot be Modulation Matrix targets (see Section V); edit them via the inspector's **Spatial Mapping / Position-Locked Maps** panel.
*   For samplers with `sampler_frequency: 0.0` (auto/scrub pitch), the frequency map sets an absolute effective playback frequency in Hz.

---

#### **XIII. Scene-Wide Parameters**

These top-level keys control the overall behavior of the application *for this scene*.

##### **Audio & Panning**

| Key | Type | Default | Modulatable | Description |
| :--- | :--- | :--- | :--- | :--- |
| **`left_max_vol`** | float | `1.0` | Yes | The maximum volume the left channel can reach. |
| **`left_min_vol`** | float | `0.0` | Yes | The minimum volume the left channel can reach. |
| **`right_max_vol`** | float | `1.0` | Yes | The maximum volume the right channel can reach. |
| **`right_min_vol`** | float | `0.0` | Yes | The minimum volume the right channel can reach. |
| **`left_amplitude`** | float | `1.0` | Yes | A final master volume multiplier for the entire Left channel's mix. |
| **`right_amplitude`** | float | `1.0` | Yes | A final master volume multiplier for the entire Right channel's mix. |
| **`ambient_amplitude`** | float | `1.0` | Yes | A final master volume multiplier for the entire Ambient channel's mix. If a `positional_ambient_mapping` is active, this acts as the maximum volume. |
| **`zonal_pressure`** | float | `1.0` | Yes | A master gain control for all Zonal/Stationary layers. |
| **`panning_law`** | string | `"tactile_power"` | Yes | The rendering model (`layered`, `tactile_power`, `equal_power`, `linear`, `custom`). |
| **`positional_mapping`** | object | `null` | No | A set of custom curves for the Global Panner when `panning_law` is `"custom"`. See Section XIV. |
| **`positional_ambient_mapping`** | array | `null` | No | A list of `[position, volume]` points defining a volume curve for the Ambient channel. See Section XV. |
| **`stereo_width`** | float | `1.0` | Yes | Controls the final stereo separation. `1.0` is full stereo, `0.0` is mono. |
| **`pan_offset`** | float | `0.0` | Yes | A final master pan control that shifts the entire stereo image. |
| **`ambient_panning_link_enabled`** | boolean | `false` | Yes | If `true`, the Ambient channel is affected by the main panner. |
| **`spatial_phase_offset`** | float | `0.0` | Yes | Offsets the lookup phase for Left vs. Right spatial maps. Positive values "smear/fatten" the object; negative values "tear/gap" it. |
| **`channel_phase_blend`** | float | `0.0` | Yes | Blends the Right channel out of phase with the Left (reference), `0.0`-`1.0`. `0.0` = in-phase (both loops push together, full strength); `1.0` = fully anti-phase (the two channels cancel in the shared return, so overall strength drops). Added to each Right wave's own `phase_offset`. Sweeping it makes the sensation swell and fade; drive it with Speed for a "clamp down as you move" feel. |
| **`channel_phase_slew_ms`** | float | `50.0` | No | How long (ms) a Channel Blend change takes to glide to its new value, so changes are smooth and click-free. Higher = gentler. |

##### **Signal Integrity & Limiting**

| Key | Type | Default | Modulatable | Description |
| :--- | :--- | :--- | :--- | :--- |
| **`safety_attack_time`** | float | `0.04` | Yes | The minimum time (seconds) for the master gain to travel from 0% to 100%. Prevents dangerous instantaneous jumps in volume or DC offset. |
| **`generator_headroom_limit`** | float | `1.0` | No | The max peak for an individual generator. |
| **`channel_safety_limit`** | float | `1.0` | No | The absolute safety ceiling for the final channel mix. |

##### **Volume Ramping**

The Volume Ramping system provides automatic fade-in and fade-out of the master volume. This system is fundamentally linked to the concept of "activity." The application is considered "active" only when a **Primary Motion Source** (like `T-Code: L0` or `Internal: Loop`) is providing input. If all motion sources stop, the system will become "idle" and automatically ramp the master volume down to zero, silencing all output. To create a scene that makes sound without motion, you must disable this behavior by setting `ramp_down_enabled` to `false`.

| Key | Type | Default | Modulatable | Description |
| :--- | :--- | :--- | :--- | :--- |
| **`ramp_up_enabled`** | boolean | `true` | Yes | Enables the master volume fade-in when activity starts. |
| **`ramp_up_time`** | float | `0.3` | Yes | The duration in seconds for the master volume to fade in. |
| **`ramp_up_steps`** | integer | `20` | Yes | The number of discrete steps in the fade-in. |
| **`ramp_down_enabled`** | boolean | `true` | Yes | Enables the master volume fade-out when activity stops. |
| **`ramp_down_time`** | float | `0.3` | Yes | The duration in seconds for the master volume to fade out. |
| **`ramp_down_steps`** | integer | `20` | Yes | The number of discrete steps in the fade-out. |
| **`idle_time_before_ramp_down`**| float | `0.5` | Yes | How long the input must be inactive before fade-out begins. |
| **`ramp_down_activity_threshold`**| float | `0.01` | Yes | The minimum change in motion value required to reset the idle timer. |
| **`long_idle_enabled`** | boolean | `true` | Yes | Enables the sensitivity reset feature after a long pause. |
| **`long_idle_trigger_time`**| float | `5.0` | Yes | How long the system must be idle before the sensitivity ramp is armed. |
| **`long_idle_initial_amp`** | float | `0.5` | Yes | The volume multiplier when activity resumes after a long idle. |
| **`long_idle_ramp_time`** | float | `8.0` | Yes | The time in seconds it takes to ramp back to full volume. |

##### **Internal Loop & Motor**

| Key | Type | Default | Modulatable | Description |
| :--- | :--- | :--- | :--- | :--- |
| **`loop_motion_type`** | string | `"sine"` | Yes | The waveform shape for the internal automatic panner. |
| **`static_loop_time_s`** | float | `0.5` | Yes | The time in seconds for one half-cycle of the loop. |
| **`randomize_loop_speed`** | boolean | `false` | Yes | Enables automatic randomization of the loop speed over time. |
| **`loop_speed_fastest`** | float | `0.05` | Yes | The fastest speed the loop will ramp up to. |
| **`loop_speed_ramp_time_min`**| float | `15.0` | Yes | Time in minutes for the loop speed to ramp from slowest to fastest. |
| **`loop_speed_interval_sec`**| float | `1.0` | Yes | How often a new random speed is chosen. |
| **`delay_loop_speed`** | boolean | `false` | No | If `true`, waits `loop_speed_delay` seconds before enabling randomization. |
| **`loop_speed_delay`** | integer | `60` | No | The delay in seconds for speed randomization. |
| **`randomize_loop_range`** | boolean | `false` | Yes | Enables automatic randomization of the loop's min/max range. |
| **`delay_loop_range`** | boolean | `false` | No | If `true`, waits `loop_range_delay_sec` seconds before enabling range randomization. |
| **`loop_range_delay_sec`** | integer | `60` | No | The delay in seconds for range randomization. |
| **`loop_range_interval_min_s`**| float | `10.0` | Yes | The minimum time to hold a randomized range. |
| **`loop_range_interval_max_s`**| float | `30.0` | Yes | The maximum time to hold a randomized range. |
| **`loop_range_transition_time_s`**| float | `1.0` | Yes | The time in seconds to smoothly transition between random ranges. |
| **`min_loop`** | integer | `1` | Yes | The static minimum value (1-255) for the loop range. |
| **`max_loop`** | integer | `255` | Yes | The static maximum value (1-255) for the loop range. |
| **`slowest_loop_speed`** | float | `2.0` | Yes | The slowest speed the loop can be. |
| **`loop_ranges`** | object | `{...}` | No | A dictionary of preset ranges for range randomization. |

---

#### **XIV. The Motion Mapper (`positional_mapping`)**

The Motion Mapper provides ultimate control over the **Global Panner** by replacing the simple `panning_law` with a set of user-defined curves. When a `"positional_mapping"` object is present in a scene file and `"panning_law"` is set to `"custom"`, the engine uses these curves to determine the exact volume of the Left and Right Action Channels for any given motion position. This allows for complex, asymmetrical, and highly textured sensations that are not possible with a simple crossfade.

The `"positional_mapping"` object contains two keys: `"left_curve"` and `"right_curve"`.

*   Each key holds an **array of data points**.
*   Each data point is a two-item array representing `[position, volume]`.
    *   `position`: A float between `0.0` (motion at minimum/start) and `1.0` (motion at maximum/end).
    *   `volume`: A float between `0.0` (silent) and `1.0` (full volume for that point).
*   **Data Point Requirements:**
    *   The points within each curve array **must be sorted** in ascending order by their `position` value.
    *   The first point in each curve **must** have a `position` of `0.0`.
    *   The last point in each curve **must** have a `position` of `1.0`.

The audio engine performs linear interpolation between these points to create a smooth volume curve.

##### **Example `positional_mapping` block:**
```json
"positional_mapping": {
  "left_curve": [
    [0.0, 1.0],
    [0.1, 1.0],
    [0.2, 0.0],
    [1.0, 0.0]
  ],
  "right_curve": [
    [0.0, 0.0],
    [0.1, 0.0],
    [0.2, 1.0],
    [1.0, 1.0]
  ]
}```

---

#### **XV. The Positional Ambient Mapper (`positional_ambient_mapping`)**

The Positional Ambient Mapper allows a scene designer to dynamically control the overall volume of the **Ambient Channel** based on the primary motion input. This decouples the ambient sensation from the main Action Channel panner, enabling advanced effects where a background sensation fades in or changes intensity as a function of depth.

If this key is present and not `null`, it overrides the static `ambient_amplitude` parameter, which then acts as a *maximum* volume for the curve.

The `"positional_ambient_mapping"` key holds a single **array of data points**.

*   Each data point is a two-item array representing `[position, volume]`.
    *   `position`: A float between `0.0` (motion at minimum/start) and `1.0` (motion at maximum/end).
    *   `volume`: A float between `0.0` (silent) and `1.0` (full volume for that point).
*   **Data Point Requirements:**
    *   The points **must be sorted** in ascending order by their `position` value.
    *   The first point **must** have a `position` of `0.0`.
    *   The last point **must** have a `position` of `1.0`.

##### **Example `positional_ambient_mapping` block:**
```json
"positional_ambient_mapping": [
  [0.0, 0.0],
  [0.5, 1.0],
  [1.0, 0.8]
]
```

---

#### **XVI. Internal Sources**

This section covers all built-in signal generators, from simple oscillators to complex physics models like Viscoelasticity, Thermodynamics, and Organic Drift.

| Key | Type | Default | Modulatable | Description |
| :--- | :--- | :--- | :--- | :--- |
| **`internal_time_period_s`**| float | `30.0` | Yes | The duration of one full cycle of the "Internal: Time" source. |
| **`internal_random_rate_hz`**| float | `1.0` | Yes | The rate at which the "Internal: Random" source generates a new value. |
| **`internal_drift_speed`**| float | `0.5` | Yes | How fast the "Internal: Drift" signal wanders through the noise field. Lower values = breathing, Higher = jitter. |
| **`internal_drift_octaves`**| integer | `2` | Yes | The complexity of the signal. 1 = Smooth/Simple, 4 = Complex/Fractal. |
| **`env_follower_attack_ms`** | float | `10.0` | Yes | Attack time for the "Internal: ... Output Level" sources. |
| **`env_follower_release_ms`**| float | `100.0`| Yes | Release time for the "Internal: ... Output Level" sources. |
| **`somatic_excitation_buildup_s`**| float | `60.0` | Yes | Time to reach full "Internal: System Excitation" at maximum speed. |
| **`somatic_excitation_decay_s`**  | float | `30.0` | Yes | Time for Excitation to cool down to zero when at rest. |
| **`somatic_excitation_cooldown_s`**| float | `3.0` | Yes | How long Excitation lingers before starting to decay after motion stops. |
| **`somatic_stress_attack_s`**     | float | `0.1` | Yes | How quickly "Internal: Kinetic Stress" spikes in response to sudden acceleration (jolts). |
| **`somatic_stress_release_s`**    | float | `0.5` | Yes | How quickly Stress fades after the impact. |
| **`internal_tension_limit`** | float | `0.1` | Yes | The normalized distance the skin stretches before "slipping". Lower values feel tighter/shorter. |
| **`internal_tension_release_rate`** | float | `0.5` | Yes | How fast (per second) the Tension/Shear values decay when motion stops. |
| **`adhesion_velocity_threshold`**| float | `0.02`| Yes | The speed threshold below which surfaces begin to stick. |
| **`adhesion_stick_duration`**| float | `0.1` | Yes | The time in seconds that motion must be below the threshold to form a bond. |
| **`adhesion_snap_magnitude`**| float | `1.0` | Yes | The master gain for the breakaway impulse transient. |
| **`adhesion_attack_s`**    | float | `0.01`| Yes | The attack time of the snap envelope. Safety feature to prevent audio clicks. |
| **`adhesion_decay_s`**     | float | `0.05`| Yes | The decay time of the snap envelope. |

##### **Spatial Thermodynamics (Heatmap)**
Used to tune the `Internal: Spatial Heat` source, which tracks localized sensitivity and friction burn across the device.
| Key | Type | Default | Modulatable | Description |
| :--- | :--- | :--- | :--- | :--- |
| **`spatial_heat_resolution`** | integer | `20` | Yes | The number of discrete thermal zones along the motion path. Higher values allow for smaller, more specific hotspots. |
| **`spatial_heat_attack`** | float | `0.1` | Yes | How quickly a zone heats up when rubbed. This is scaled by movement speed; no motion means no heat. |
| **`spatial_heat_decay`** | float | `0.037` | Yes | How quickly zones cool down globally when they are not being stimulated. |
| **`spatial_heat_smoothing`** | float | `0.1` | Yes | Output lag to prevent stepped modulation values as motion transitions between thermal zones. |

##### **Kinetic Impact (Collision Physics)**
Used to tune the `Internal: Kinetic Impact` source, which simulates the physical collision when hitting the top or bottom of the motion.

| Key | Type | Default | Modulatable | Description |
| :--- | :--- | :--- | :--- | :--- |
| **`impact_threshold`** | float | `0.2` | Yes | The minimum velocity required to trigger a collision impulse. |
| **`impact_decay_s`** | float | `0.25` | Yes | How fast the impact sensation fades out. |
| **`impact_zone_size`** | float | `0.05` | Yes | The size of the "wall" at the top and bottom of the motion range. |

##### **Spatial Texture (Distance-Based Physics)**
Used to tune the `Internal: Spatial Texture` source, which simulates physical surface features like ridges or bumps that are locked to position. This system can operate in two modes: **Procedural** (repeating wave based on density) or **Custom** (user-defined lookup map).

| Key | Type | Default | Modulatable | Description |
| :--- | :--- | :--- | :--- | :--- |
| **`spatial_texture_waveform`**| string| `'sine'`| Yes | The shape of the texture bumps. Options: `sine`, `triangle`, `square`, `sawtooth` (Procedural), or `custom` (Map-based). |
| **`spatial_texture_density`** | float | `20.0` | Yes | **Procedural Only.** The number of full waveform cycles that occur over the entire `0.0` to `1.0` motion range. Ignored if `waveform` is `custom`. |
| **`spatial_texture_map_custom`**| array | `[...]` | No | **Custom Only.** A list of `[position, value]` points defining the specific texture profile. Similar format to `positional_mapping`. Defaults to a flat line `[[0.0, 0.5], [1.0, 0.5]]`. |

##### **Transient Impulse (Virtual Ripple Physics)**
Used to tune the `Internal: Transient Impulse` source, which simulates a damped spring mass reacting to jolts.

| Key | Type | Default | Modulatable | Description |
| :--- | :--- | :--- | :--- | :--- |
| **`impulse_mass`** | float | `0.2` | Yes | Virtual mass of the object. Heavier objects ring slower and sustain longer. |
| **`impulse_spring`** | float | `50.0` | Yes | Spring stiffness. Controls the frequency of the ripple oscillation. |
| **`impulse_damping`** | float | `2.0` | Yes | Damping coefficient. Controls how fast the ripple fades out. |
| **`impulse_input_gain`** | float | `1.0` | Yes | Input sensitivity. How strongly the system reacts to Jolt/Impact. |

##### **Rhythmic Entrainment (Cadence Lock)**
Used to tune the `Internal: Rhythmic Trance` source, which monitors the temporal consistency of Primary Motion.

| Key | Type | Default | Modulatable | Description |
| :--- | :--- | :--- | :--- | :--- |
| **`trance_memory_sweeps`** | integer | `4` | Yes | Number of half-sweeps used to calculate variance. |
| **`trance_tolerance_pct`** | float | `0.15`| Yes | Allowed % deviation from mean duration to maintain lock. |
| **`trance_immersion_rate`** | float | `2.0` | Yes | Seconds of perfect lock required to reach 1.0 output. |
| **`trance_shatter_rate`** | float | `0.5` | Yes | Seconds required to return to 0.0 when rhythm is broken. |
| **`trance_timeout_factor`** | float | `1.5` | Yes | Multiplier of mean duration before a pause breaks the trance. |

---

#### **XVII. Primary Motion Analysis**

| Key | Type | Default | Modulatable | Description |
| :--- | :--- | :--- | :--- | :--- |
| **`motion_norm_window_s`** | float | `8.0` | Yes         | The time window in seconds for normalizing "Primary Motion" sources. |
| **`motion_speed_floor`** | float | `10.0` | Yes         | A minimum floor value for speed normalization. |
| **`motion_accel_floor`** | float | `50.0` | Yes         | A minimum floor value for acceleration normalization. |
| **`motion_jolt_floor`** | float | `2500.0` | Yes         | A minimum floor for jolt normalization, used by the Virtual Texture axis. |
| **`velocity_smoothing`** | float | `0.1` | Yes         | The smoothing factor (0.0-0.99) for the `Primary Motion: Velocity` signal. |
| **`motion_span_decay_s`** | float | `3.0` | Yes         | How long the `Internal: Motion Span` (Peak-to-Peak) signal holds its value before decaying. |
| **`input_inertia`** | float | `0.15` | Yes | Inertial Smoothing. Simulates physical mass by applying a low-pass filter to the raw input. Higher values (0.0-0.99) create a heavy, fluid sensation and smooth out jagged tracking data, but introduce latency and reduce the intensity of derivative-based effects (Friction, Jolt). |
| **`motion_direction_slew_s`** | float | `0.1` | Yes | Direction Smoothing. Time in seconds to interpolate the `Primary Motion: Direction` signal when reversing. Prevents click/pop artifacts on turnaround. |
| **`motion_direction_deadzone`** | float | `0.001` | Yes | The minimum velocity required to register a change in direction. |
| **`motion_cycle_hysteresis`** | float | `0.02` | Yes | The distance (0.0-1.0) the device must travel in the opposite direction to register a "Turnaround" event for the Motion Cycle Random source. |
| **`motion_directional_bias`** | float | `0.0` | Yes | Weights the intensity based on direction. Range `-1.0` to `1.0`. Positive (`+1.0`) amplifies Extension (0->1). Negative (`-1.0`) amplifies Return (1->0). Neutral at `0.0`. |

---

#### **XVIII. Virtual Axis Synthesis (VAS) Physics**

| Key | Type | Default | Modulatable | Description |
| :--- | :--- | :--- | :--- | :--- |
| **`vas_inertia_mass`** | float | `0.5` | Yes | V-L1 Physics. The virtual mass of the object. Heavier = more lag/wobble during acceleration. |
| **`vas_inertia_spring`** | float | `40.0` | Yes | V-L1 Physics. The stiffness of the centering spring. Higher = tighter wobble. |
| **`vas_inertia_damping`** | float | `4.0` | Yes | V-L1 Physics. The viscosity/damping to prevent infinite ringing. |
| **`vas_vr0_stiffness`** | float | `200.0` | Yes | Spring stiffness for V-R0 (Twist). |
| **`vas_vr0_damping`** | float | `15.0` | Yes | Damping for V-R0 (Twist). |
| **`vas_vv0_stiffness`** | float | `300.0` | Yes | Spring stiffness for V-V0 (Texture). |
| **`vas_vv0_damping`** | float | `20.0` | Yes | Damping for V-V0 (Texture). |
| **`vas_va0_smoothing`** | float | `0.2` | Yes | V-A0 Physics. Air Viscosity. Controls the lag of the pressure change. Higher = heavier/thicker air feel. |

---

#### **XIX. Motion Feel**
The Motion Feel system provides an "easy mode" for adding intuitive effects based on both real T-Code axes (L1, L2, etc.) and the synthesized virtual axes (V-R0, V-L1, V-V0, V-A0). All numerical parameters are modulatable.

##### **L1 (Side Pressure)**
| Key | Type | Default | Description |
| :--- | :--- | :--- | :--- |
| `motion_feel_L1_enabled`| boolean| `false` | Enables the effect. |
| `motion_feel_L1_amount` | float | `0.4` | Biases the left/right sensation based on the L1 axis. |

##### **L2 (Forward/Backward)**
| Key | Type | Default | Description |
| :--- | :--- | :--- | :--- |
| `motion_feel_L2_enabled`| boolean| `false` | Enables the effect. |
| `motion_feel_L2_timbre_hz` | float | `1500.0` | Shifts the sound's tone (via filter cutoff) based on the L2 axis. |
| `motion_feel_L2_sharpness` | float | `0.5` | Adds a "bite" or intensity to sharp waves when moving forward. |

##### **R0 (Twist)**
| Key | Type | Default | Description |
| :--- | :--- | :--- | :--- |
| `motion_feel_R0_enabled`| boolean| `false` | Enables the effect. |
| `motion_feel_R0_detune_hz` | float | `5.0` | Creates a stereo "wobble" by detuning channels based on twist. |

##### **R1 (Roll)**
| Key | Type | Default | Description |
| :--- | :--- | :--- | :--- |
| `motion_feel_R1_enabled`| boolean| `false` | Enables the effect. |
| `motion_feel_R1_filter_hz` | float | `1000.0` | Shifts the sound's tone (via filter cutoff) based on roll. |

##### **R2 (Pitch)**
| Key | Type | Default | Description |
| :--- | :--- | :--- | :--- |
| `motion_feel_R2_enabled`| boolean| `false` | Enables the effect. |
| `motion_feel_R2_balance` | float | `0.3` | Balances hi/low frequency intensity based on wrist pitch. |
| `motion_feel_R2_crossover_hz`| float | `600.0` | The frequency dividing "high" and "low" for the balance effect. |

##### **V-L1 (Virtual Side Pressure)**
| Key | Type | Default | Description |
| :--- | :--- | :--- | :--- |
| `motion_feel_VL1_enabled`| boolean| `false` | Enables the effect. |
| `motion_feel_VL1_amount` | float | `0.5` | The intensity of the synthesized side pressure (amplitude boost) derived from **Inertial Wobble** caused by acceleration. |

##### **V-R0 (Virtual Twist)**
| Key | Type | Default | Description |
| :--- | :--- | :--- | :--- |
| `motion_feel_VR0_enabled`| boolean| `false` | Enables the effect. |
| `motion_feel_VR0_detune_hz`| float | `6.0` | The intensity of the stereo detune caused by the virtual twist. |

##### **V-V0 (Virtual Texture)**
| Key | Type | Default | Description |
| :--- | :--- | :--- | :--- |
| `motion_feel_VV0_enabled`| boolean| `false` | Enables the effect. |
| `motion_feel_VV0_q_mod` | float | `4.0` | How much texture sharpens the sound (via filter resonance). |

##### **V-A0 (Virtual Pneumatics)**
| Key | Type | Default | Description |
| :--- | :--- | :--- | :--- |
| `motion_feel_VA0_enabled`| boolean| `false` | Enables the effect. |
| `motion_feel_VA0_muffle_hz`| float | `4000.0` | Compression: How much to lower the filter cutoff (muffle sound) during insertion. **Requires filter enabled.** |
| `motion_feel_VA0_suction_boost`| float | `1.0` | Suction: How much to boost amplitude (increase intensity) during withdrawal. |

---

#### **XX. Live Sync: Screen Flow**

These parameters define the behavior of the screen analysis engine. While they are saved within the scene file, they are **not modulatable** via the Modulation Matrix because the analysis engine runs in a separate process that is not updated by the audio thread's modulation cycle.

| Key | Type | Default | Modulatable | Description |
| :--- | :--- | :--- | :--- | :--- |
| **`screen_flow_capture_fps`** | integer | `30` | No | Target frames per second for screen capture. |
| **`screen_flow_analysis_width`**| integer | `128` | No | The width (in pixels) to which the captured region is resized for analysis. |
| **`screen_flow_motion_axis`** | string | `"vertical"`| No | The axis of motion to analyze (`"vertical"` or `"horizontal"`). |
| **`screen_flow_show_preview`** | boolean | `true` | No | Toggles the real-time preview window in the GUI. |
| **`screen_flow_rhythm_min_hz`** | float | `0.5` | No | The lowest frequency (in Hz) to consider for rhythm detection. |
| **`screen_flow_rhythm_max_hz`** | float | `10.0` | No | The highest frequency (in Hz) to consider for rhythm detection. |
| **`screen_flow_intensity_gain`**| float | `1.0` | No | A multiplier to amplify or reduce the detected motion intensity. |
| **`screen_flow_intensity_smoothing`**| float | `0.2` | No | Smoothing factor for the rhythm and intensity outputs. |
| **`screen_flow_stability_threshold`**| float | `0.1` | No | The minimum motion intensity required to advance the output `Position` phase. |

---

#### **XXI. System LFOs (`system_lfos`)**
The `system_lfos` key accepts an array of LFO Definition Objects. These are free-running, scene-level oscillators used for creating clean, rhythmic control signals. Each defined LFO automatically generates two modulation sources (`(Bipolar)` and `(Unipolar)`). All parameters of a System LFO are modulatable.

System LFOs operate in two modes: **Time-Based** (a fixed frequency) or **Motion-Synced** (phase-locked to the movement). This dual capability allows for creating both static rhythms and dynamic pulses that "breathe" in time with the action. The sync engine uses a Phase-Locked Loop (PLL) with a median filter to reject timing jitter and smoothly track the tempo of the Primary Motion Source.

##### **LFO Definition Object Structure**

| Key | Type | Default | Modulatable | Description |
| :--- | :--- | :--- | :--- | :--- |
| `"name"` | string | `"New LFO"` | No | The unique, user-facing name for this LFO. |
| `"frequency"` | float | `1.0` | Yes | The speed of the LFO in cycles per second (Hertz). **If `sync_to_motion` is `true`, this becomes the 'Resting Frequency'** the LFO decays toward when motion stops. |
| `"waveform"` | string | `"sine"` | Yes | The geometric shape of the LFO's wave: `sine`, `square`, `sawtooth`, `triangle`. |
| `"phase_offset"`| float | `0.0` | Yes | Shifts the starting point of the LFO's cycle, from `0.0` to `1.0`. |
| `"randomness"` | float | `0.0` | Yes | Mixes the clean LFO signal with a stepped random value. `0.0` = Pure LFO. |
| **`"sync_to_motion"`** | boolean | `false` | Yes | Master switch for the Phase-Locked Loop. If `true`, the LFO's frequency is driven by motion cadence instead of the static `frequency` parameter. |
| **`"sync_multiplier"`** | float | `1.0` | Yes | The frequency ratio relative to a full sweep. `1.0` = one LFO cycle per sweep. `2.0` = two LFO cycles per sweep. |
| **`"sync_inertia"`** | float | `2.0` | Yes | Tracking lag in seconds. Higher values cause the LFO to take longer to adjust to new tempos, simulating momentum or biological recovery time. |

---

#### **XXII. Motion Sequencers (`motion_sequencers`)**
The `motion_sequencers` key accepts an array of Motion Sequencer Definition Objects. Unlike System LFOs (which run on a free clock), Motion Sequencers are **sweep-clocked**: they advance once per motion **turnaround** (each direction reversal of the Primary Motion), letting you author patterns that are locked to the physical rhythm instead of wall-clock time. Each defined sequencer automatically generates two modulation sources (`(Bipolar)` and `(Unipolar)`).

A sequencer runs in one of two modes:

*   **`wrap`** — a continuous oscillator whose phase advances one half-cycle per turnaround. A `period_sweeps` of `1.0` therefore completes a full cycle every two sweeps (one there-and-back).
*   **`step`** — a stepped sequence that advances one entry of its `step_values` array per turnaround, progressing according to `step_mode`.

A sequencer is considered "active" while motion sources are in use and a turnaround has occurred within the last ~1.5 s. When motion stops, its output follows `inactive_behavior` (see below), so patterns can either latch on their last value or reset cleanly.

##### **Motion Sequencer Definition Object Structure**

| Key | Type | Default | Modulatable | Description |
| :--- | :--- | :--- | :--- | :--- |
| `"name"` | string | `"New Sequencer"` | No | The unique, user-facing name for this sequencer. |
| `"mode"` | string | `"wrap"` | No | `wrap` (continuous oscillator) or `step` (stepped sequence). |
| `"waveform"` | string | `"sine"` | No | Shape used in `wrap` mode: `sine`, `square`, `sawtooth`, `triangle`. |
| `"period_sweeps"` | float | `1.0` | Yes | `wrap` mode only. Number of sweeps across a full cycle. `1.0` = one cycle every two sweeps (one there-and-back); `2.0` = one cycle every four sweeps. |
| `"step_values"` | array of floats | `[0.0, 1.0]` | No | `step` mode only. The values (`0.0`-`1.0`) stepped through, one per turnaround. |
| `"step_mode"` | string | `"forward"` | No | `step` mode progression: `forward`, `reverse`, `pingpong`, `random`. |
| `"clock_source"` | string | `"turnaround"` | No | Timing reference: `turnaround` (advance on each direction reversal), `time` (advance on a fixed clock), or `either` (turnaround while moving, falling back to the fixed clock while idle — but only when `inactive_behavior` is `free_run`; `hold`/`freeze` still take precedence). |
| `"clock_period_s"` | float | `1.0` | Yes | Seconds per advance when `clock_source` is `time` (or the fallback for `either`). |
| `"phase_offset"` | float | `0.0` | Yes | Shifts the starting point of the pattern, from `0.0` to `1.0`. |
| `"depth"` | float | `1.0` | Yes | Scales the output amplitude (`0.0`-`1.0`). |
| `"bipolar"` | boolean | `false` | No | If `true`, the source is centered: output spans `-1.0` to `1.0`. If `false`, output spans `0.0` to `1.0`. |
| `"inactive_behavior"` | string | `"hold"` | No | What the sequencer does when motion stops: `hold` (freeze phase and hold the last output — recommended for seamless latching), `freeze` (freeze phase and output the neutral value: `0.0` bipolar / `0.5` unipolar), `free_run` (keep advancing on the time clock). |

---

#### **XXIII. Modulation Matrix (`modulation_matrix`)**
A list of rule objects that define the scene's internal logic.

##### **Exhaustive List of Modulation Sources**

| Source String                       | Value Range             | Description / Conceptual Model                                                                                                 |
| :---------------------------------- | :---------------------- | :----------------------------------------------------------------------------------------------------------------------------- |
| `"TCode: L0"` to `"TCode: A2"`      | `0.0-1.0` or `-1.0-1.0` | Direct hardware/script input from a T-Code compatible device.                                                                  |
| `"TCode: V-R0"`                     | `-1.0` to `1.0`         | Physics-simulated output from motion **acceleration**. Simulates a reflexive twist. Tuned by `vas_vr0_...` parameters.            |
| `"TCode: V-L1"`                     | `0.0` to `1.0`          | Physics-simulated Lateral Inertia/Wobble. Centered at `0.5` (Rest). Deviates left/right based on acceleration. Tuned by `vas_inertia_...`. |
| `"TCode: V-V0"`                     | `0.0` to `1.0`          | Physics-simulated output from **jolt**. Simulates texture/grit. Tuned by `vas_vv0_...` and `motion_jolt_floor`.                |
| `"TCode: V-A0"`                     | `-1.0` to `1.0`         | Physics-simulated Pneumatics (Pressure). Bipolar output. Negative (-1.0) = Insertion/Compression. Positive (1.0) = Withdrawal/Suction. Derived from velocity and seal integrity. Tuned by `vas_va0_...`. |
| `"Screen Flow: Position"`           | `0.0` to `1.0`          | A clean sine wave phase-locked to the detected rhythm. Provides a direct, L0-style signal. See `screen_flow_...` parameters.   |
| `"Screen Flow: Rhythm"`             | `0.0` to `1.0`          | The normalized tempo of the dominant on-screen motion. Tuned by `screen_flow_rhythm_...` parameters.                             |
| `"Screen Flow: Intensity"`          | `0.0` to `1.0`          | The normalized amplitude of the dominant on-screen motion. Tuned by `screen_flow_intensity_...` parameters.                      |
| **`"System LFO: <name> (Bipolar)"`** | `-1.0` to `1.0`         | The bipolar output of a configured System LFO. Ideal for modulating parameters that have a center point, like `pan`. |
| **`"System LFO: <name> (Unipolar)"`**| `0.0` to `1.0`          | The unipolar output of a configured System LFO. Ideal for modulating parameters that represent intensity, like `amplitude`. |
| **`"Motion Sequencer: <name> (Bipolar)"`** | `-1.0` to `1.0`   | The bipolar output of a configured Motion Sequencer. Advances once per motion turnaround, so patterns stay locked to the sweep rhythm. Ideal for centered parameters like `pan`. |
| **`"Motion Sequencer: <name> (Unipolar)"`**| `0.0` to `1.0`    | The unipolar output of a configured Motion Sequencer. Advances once per motion turnaround. Ideal for intensity parameters like `amplitude`. |
| `"Internal: Loop"`                  | `0.0` to `1.0`          | The output of the internal automatic motion generator. Tuned by `loop_...` parameters.                                         |
| `"Internal: Time"`                  | `0.0` to `1.0`          | A simple sawtooth wave that loops. Tuned by `internal_time_period_s`.                                                          |
| `"Internal: Random"`                | `0.0` to `1.0`          | A random value. Tuned by `internal_random_rate_hz`.                                                                            |
| **`"Internal: Drift"`**             | `0.0` to `1.0`          | A smooth, non-repeating, organic signal based on 1D Gradient Noise (fractal brownian motion). Mimics natural wandering like wind or breath. Tuned by `internal_drift_...` parameters. |
| `"Internal: System Excitation"`     | `0.0` to `1.0`          | Represents total session "Heat". Fills slowly with fast motion, holds during pauses, and decays slowly. Tuned by `somatic_excitation_...`. |
| `"Internal: Kinetic Stress"`        | `0.0` to `1.0`          | Represents "Friction" or mechanical load. Spikes during sudden acceleration or rough movement. Tuned by `somatic_stress_...`. |
| **`"Internal: Spatial Heat"`**      | `0.0` to `1.0`          | A position-dependent signal representing localized heat/friction at the current contact point. Climbs if you rub one spot; drops if you move to a fresh spot. Tuned by `spatial_heat_...` parameters. |
| **`"Internal: Tension"`**           | `0.0` to `1.0`          | Represents the magnitude of skin stretch/drag. Rises with movement, **holds during pauses** (static friction), and decays slowly. Tuned by `internal_tension_...`. |
| **`Internal: Shear`**               | `-1.0` to `1.0`         | Represents the directional stretch. Positive on withdrawal, Negative on insertion. **Holds during pauses.** Tuned by `internal_tension_...`. |
| **`"Internal: Adhesion Snap"`**     | `0.0` to `1.0`          | A sharp, decaying transient triggered by breaking static friction after a pause. Tuned by `adhesion_...` parameters. |
| **`"Internal: Spatial Texture"`**   | `0.0` to `1.0`          | An oscillating signal whose phase is locked to `Primary Motion: Position`. Simulates physical ridges/bumps. Tuned by `spatial_texture_...` parameters. |
| **`Internal: Motion Span`**         | `0.0` to `1.0`          | Represents the peak-to-peak amplitude (travel length) of the current motion. Useful for detecting small vs. large movements. |
| **`Internal: Motion Cycle Random`** | `0.0` to `1.0`          | A "Sample & Hold" random value that updates only when motion direction reverses. Creates per-sweep variation. Tuned by `motion_cycle_hysteresis`. |
| **`Internal: Differential Potential`**| `0.0` to `1.0`        | A calculated value representing stereo divergence. `0.0` indicates the motion is centered (equal channel volume). `1.0` indicates the motion is at a physical extreme (hard panned). Ideal for effects at the edges. |
| **`Internal: Directional Bias`**    | `0.0` to `1.0`          | A normalized signal representing directional weight. `0.5` is neutral. If `motion_directional_bias > 0`, approaches `1.0` on Extension and `0.0` on Return. Tuned by `motion_directional_bias`. |
| **`Internal: Transient Impulse`**   | `0.0` to `1.0`          | A physics-based "ripple" signal that triggers on jolt/impact. Tuned by `impulse_...` parameters. |
| **`Internal: Kinetic Impact`**      | `0.0` to `1.0`          | A physics-based signal representing collision forces at the motion limits (0.0/1.0). Tuned by `impact_...` parameters. |
| **`"Internal: Rhythmic Trance"`**   | `0.0` to `1.0`          | Represents rhythmic consistency. Rises towards 1.0 when motion is steady and predictable; falls to 0.0 when erratic or paused. Tuned by `trance_...` parameters. |
| `"State: <variable_name>"`          | Any float               | A custom variable set and modified by other modulation rules. |
| `"Hotkey: <name>"`                  | `0.0` / `1.0`           | The on/off state of a scene-specific hotkey. |
| `"Primary Motion: Position"`        | `0.0` to `1.0`          | The final, authoritative `0.0-1.0` signal that is actively driving the Global Panner, regardless of which input source has priority. |
| `"Primary Motion: Velocity"`        | `-1.0` to `1.0`         | The signed speed of the primary motion. Negative (-1.0) = Insertion (Distal to Proximal). Positive (1.0) = Withdrawal (Proximal to Distal). Tuned by `velocity_smoothing`. |
| `"Primary Motion: Speed"`           | `0.0` to `1.0`          | The absolute speed (magnitude) of the primary motion. Tuned by `motion_speed_floor`.                                  |
| `"Primary Motion: Acceleration"`    | `0.0` to `1.0`          | The real-time, normalized acceleration of the primary panning source. Tuned by `motion_accel_floor`.                             |
| `"Primary Motion: Direction (Uni)"` | `0.0` to `1.0`          | `0.0` = Insertion, `1.0` = Withdrawal. Features **Hysteresis (Latching)** to hold the last state even when stopped. Ideal for Anisotropic friction. Tuned by `motion_direction_...`. |
| `"Primary Motion: Direction (Bi)"`  | `-1.0` to `1.0`         | `-1.0` = Insertion, `1.0` = Withdrawal. Same as Uni but bipolar for centering. Features Hysteresis (Latching). Tuned by `motion_direction_...`. |
| `"Internal: ... Output Level"`      | `0.0` to `1.0`          | The real-time final volume of the left or right audio channel. Tuned by `env_follower_..._ms`.                                   |
| `"Audio Input: <channel_name>"`     | `0.0` to `1.0`          | The real-time output level from a named Audio Analysis channel. |
| `"Internal: X360 ... Motor"`        | `0.0` to `1.0`          | The rumble motor values from the virtual controller (`Small` or `Large`). |

##### **Exhaustive List of Modulation Targets**

The `target` key in a modulation rule is a string composed of dot-separated parts.

| Target Category | Format | Example | Notes |
| :--- | :--- | :--- | :--- |
| **Wave** | `<channel>.<wave_index>.<parameter>` | `left.0.frequency` | **Special:** `gate` is a virtual boolean. `shape_morph` controls timbral character. `filter_formant_vowel` modulates vowel shape (0.0-1.0). `phase_offset` sets the per-wave start phase (0.0-1.0 of a turn; the Right channel adds the Master `channel_phase_blend` on top). **Harmonics:** `h1_amp` through `h16_amp`. |
| **Master Audio** | `Master.<parameter>` | `Master.pan_offset` | **Valid Parameters:** `left_max_vol`, `left_min_vol`, `right_max_vol`, `right_min_vol`, `left_amplitude`, `right_amplitude`, `ambient_amplitude`, `stereo_width`, `pan_offset`, `panning_law`, `ambient_panning_link_enabled`, `spatial_phase_offset`, `channel_phase_blend`, `safety_attack_time`. |
| **Volume Ramping**| `Ramping.<parameter>` | `Ramping.ramp_up_time` | |
| **Internal Loop** | `Loop.<parameter>` | `Loop.time_s` | |
| **Zonal** | `Zonal.<parameter>` | `Zonal.pressure` | |
| **Motion Feel** | `MotionFeel.<Axis>.<parameter>` | `MotionFeel.L1.amount` | |
| **Source Tuning** | `Source Tuning.<parameter>` | `Source Tuning.internal_drift_speed` | Includes `input_inertia`, `motion_cycle_hysteresis`, `motion_directional_bias`, and all `vas_`, `impulse_`, `motion_`, `somatic_`, `impact_`, `adhesion_`, `spatial_heat`, and `trance_` parameters, `spatial_texture_density`, and `spatial_texture_waveform`. |
| **System LFO** | `System LFO.<lfo_name>.<parameter>` | `System LFO.Heartbeat.frequency` | **Valid Parameters:** `frequency`, `phase_offset`, `randomness`, `sync_to_motion`, `sync_multiplier`, `sync_inertia`. |
| **Motion Sequencer** | `Motion Sequencer.<sequencer_name>.<parameter>` | `Motion Sequencer.Stepper.step_mode` | **Valid Parameters:** `period_sweeps`, `clock_period_s`, `phase_offset`, `depth`. |
| **Internal Driver** | `Internal: Primary Motion Driver.value` | `Internal: Primary Motion Driver.value` | |
| **Scene Transition**| `Scene.TransitionTo.<playlist_index>` | `Scene.TransitionTo.2` | |
| **Meta-Modulation**| `modulation_matrix.<rule_index>.<parameter>` | `modulation_matrix.3.enabled` | |
| **State Variables**| `State.<variable_name>.<operation>` | `State.counter.add` | |

##### **Modulation Rule Structure**

| Key | Type | Default | Modulatable | Description |
| :--- | :--- | :--- | :--- | :--- |
| **`enabled`** | boolean | `false` | Yes | Globally enables or disables this rule. |
| **`source`** | string | `"TCode: L0"` | No | The input value that drives the rule. |
| **`target`** | string | `"left.0.amplitude"`| No | The parameter that will be changed by this rule. |
| **`amount`** | float or string | `1.0` | Yes | The strength of the modulation. **Special behavior:** For `set` mode, if this key is omitted entirely, the raw `source` value will be used instead of a fixed number. |
| **`mode`** | string | `"additive"`| No | How the modulation is applied (`additive`, `multiplicative`, `set`). In `set` mode, the `amount` is used as a fixed value; if `amount` is not specified, the `source` value is used. |
| **`curve`** | string | `"linear"`| No | The response curve applied to the source value (`linear`, `exponential`, `logarithmic`, `custom`). |
| **`custom_curve_data`** | array | `null` | No | **Custom Only.** A list of `[input, output]` points defining the transfer function when `curve` is set to `"custom"`. Points must be sorted by input (x). Linear interpolation is performed between points. Example: `[[0.0, 0.0], [0.5, 1.0], [1.0, 0.0]]` (Bell curve). |
| **`clamp_min`**| float | `-99999.0` | No | Constrains the minimum final output value of the target parameter. |
| **`clamp_max`**| float | `99999.0` | No | Constrains the maximum final output value of the target parameter. |
| **`conditions`** | array | `[]` | No | A list of Condition Objects that must be met for this rule to be active. |
| **`condition_logic`** | string | `"AND"` | No | Logic for combining conditions (`AND` or `OR`). |
| **`attack_s`** | float | `0.0` | No | Smoothing time in seconds for the rule's activation level to ramp up. |
| **`release_s`**| float | `0.0` | No | Smoothing time in seconds for the rule's activation level to ramp down. |

##### **State Variable Operations (`operation` in `State.variable.operation`)**

| Operation | Description |
| :--- | :--- |
| `"set"` | Directly sets the variable's value to the rule's output. Only applies when the source value is > 0.5. |
| `"add"` | Adds the rule's output to the variable's current value. |
| `"subtract"`| Subtracts the rule's output from the variable's current value. |
| `"toggle"` | Edge-triggered. On the tick the rule's activation level crosses >0.5, it flips the state variable between 0.0 and 1.0. |

##### **Condition Object Structure**

| Key | Type | Default | Description |
| :--- | :--- | :--- | :--- |
| **`source`** | string | `"TCode: L0"` | The input value to be checked by the condition. |
| **`operator`** | string | `>` | The comparison to perform (`>`, `<`, `==`, `!=`, `between`, `is changing`, `is not changing`). |
| **`threshold`**| float | `0.5` | The value to compare against for single-value operators. |
| **`thresholds`**| array | `[0.0, 0.0]`| A `[min, max]` array for the `between` operator. |
| **`duration`** | float | `0.0` | How long in seconds the condition must be continuously true before activating. |

---

#### **XXIV. Scene Hotkeys (`hotkeys`)**

The top-level `hotkeys` key accepts an array of Hotkey Objects. Each object defines a named key combination that becomes available as a `Hotkey: <name>` source in the Modulation Matrix.

##### **Hotkey Object Structure**

| Key | Type | Description |
| :--- | :--- | :--- |
| `"name"` | string | The unique name for this hotkey. |
| `"key_combo"`| string | A `+` separated string defining the key combination (e.g., "ctrl+e", "<page_down>"). |

---

#### **XXV. Live Sync: Audio Analysis Channel Structure**

The `audio_analysis_channels` key accepts an array of objects, where each object defines a separate analysis channel.

| Key | Type | Default | Description |
| :--- | :--- | :--- | :--- |
| `"name"` | string | `"New Channel"` | The name of the channel. This becomes the modulation source string, e.g., `"Audio Input: Bass"`. |
| `"filter_type"` | string | `"lowpass"` | The type of filter to apply: `"lowpass"`, `"highpass"`, `"bandpass"`. |
| `"cutoff"` | float | `150.0` | The center frequency of the filter in Hz. |
| `"q"` | float | `0.707` | The resonance or 'Q' factor of the filter. Only used for `bandpass` filters. |
| `"gain"` | float | `1.0` | A multiplier applied to the audio *after* filtering but *before* level detection. |

---

#### **XXVI. Scene Pack Format (`scene_playlist`)**

To create a self-contained, multi-scene experience, an AI should generate a single `.json` file with the following top-level structure. The keys of the `scene_playlist` object must be strings of integers (e.g., `"1"`, `"2"`) which correspond to the `index` used in `Scene.TransitionTo.index` modulation targets.

```json
{
  "preset_metadata": { "preset_name": "My AI-Generated Story" },
  "scene_playlist": {
    "1": {
      "preset_metadata": { "preset_name": "Part 1: The Start" },
      "sound_waves": { "...": "..." },
      "modulation_matrix": [
        {
          "enabled": true,
          "source": "Internal: Time",
          "target": "Scene.TransitionTo.2",
          "amount": 5.0,
          "conditions": [ { "source": "Internal: Time", "operator": ">", "threshold": 0.98 } ]
        }
      ]
    },
    "2": { "preset_metadata": { "preset_name": "Part 2: The End" }, "..." }
  }
}
```