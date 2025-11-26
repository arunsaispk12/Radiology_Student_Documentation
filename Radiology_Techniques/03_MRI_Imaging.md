# MRI Imaging (Magnetic Resonance Imaging)

## Overview

MRI uses strong magnetic fields and radiofrequency pulses to create detailed images. It provides excellent soft tissue contrast without ionizing radiation, making it ideal for brain, spine, joints, and soft tissue imaging.

## MRI Physics Fundamentals

### Basic Principles

```
MRI Process:
Strong magnetic field (B0) aligns hydrogen protons
  ↓
Radiofrequency (RF) pulse applied
  ↓
Protons absorb energy and flip
  ↓
RF pulse turned off
  ↓
Protons relax back to alignment
  ↓
Energy released as RF signal
  ↓
Signal detected by receiver coils
  ↓
Computer creates image
```

### Hydrogen Protons

- MRI images **hydrogen atoms** (most abundant in body, especially water and fat)
- Different tissues have different hydrogen density
- **Proton density** = number of hydrogen atoms per volume

### Magnetic Field Strength

**Units**: Tesla (T)

Common field strengths:
- **1.5 Tesla**: Standard clinical MRI
- **3.0 Tesla**: Higher resolution, faster scans, research
- **0.3-0.7 Tesla**: Open MRI (lower quality)
- **7.0 Tesla**: Research only

**Higher field strength:**
- ✓ Better signal-to-noise ratio (SNR)
- ✓ Higher resolution
- ✓ Faster imaging
- ✗ More artifacts
- ✗ Higher cost
- ✗ More contraindications

## Relaxation Times

### T1 Relaxation (Longitudinal/Spin-Lattice)

- Time for protons to realign with main magnetic field
- **T1 = time for 63% recovery**
- Different tissues have different T1 times

**T1 times (at 1.5T):**
- Fat: ~250 ms (short)
- White matter: ~780 ms
- Gray matter: ~920 ms
- CSF: ~4000 ms (long)

### T2 Relaxation (Transverse/Spin-Spin)

- Time for protons to lose phase coherence
- **T2 = time for 37% remaining signal**
- Different tissues have different T2 times

**T2 times (at 1.5T):**
- Fat: ~80 ms
- White matter: ~90 ms
- Gray matter: ~100 ms
- CSF: ~2000 ms (long)

## MRI Sequences

### T1-Weighted Images

**Characteristics:**
- Short TR (400-700 ms), Short TE (10-20 ms)
- Emphasizes T1 differences

**Appearance:**
- **Bright (high signal)**: Fat, gadolinium contrast, subacute hemorrhage, proteinaceous fluid
- **Dark (low signal)**: Water, CSF, air, cortical bone
- **Gray**: Most soft tissues

**Mnemonic for T1**: **F**at is **W**hite, **W**ater is **B**lack
- **F**luids **W**hite: Wrong for T1 (fluids are black)
- Think: **T1 = Water/CSF black**

**Uses:**
- Anatomy (good gray-white differentiation in brain)
- Post-contrast imaging
- Subacute hemorrhage detection

### T2-Weighted Images

**Characteristics:**
- Long TR (2000-6000 ms), Long TE (80-120 ms)
- Emphasizes T2 differences

**Appearance:**
- **Bright (high signal)**: Water, CSF, edema, most pathology
- **Dark (low signal)**: Cortical bone, air, calcification, fibrous tissue
- **Variable**: Fat (bright on standard T2)

**Mnemonic for T2**: **Water is White**, **"T2 = 2 = Water"**

**Uses:**
- Pathology detection (edema, inflammation, tumors appear bright)
- CSF visualization
- Fluid collections

### FLAIR (Fluid-Attenuated Inversion Recovery)

**Characteristics:**
- T2-weighted with CSF suppression
- Long TR, Long TE, Long TI (inversion time ~2500 ms)

**Appearance:**
- Similar to T2, but CSF appears **dark**
- Pathology near CSF is more visible

**Uses:**
- **Brain**: Periventricular lesions, cortical lesions
- MS plaques
- Meningitis, subarachnoid hemorrhage

### T2* (Gradient Echo)

**Characteristics:**
- Sensitive to magnetic susceptibility

**Appearance:**
- **Very dark**: Hemorrhage (hemosiderin), calcium, air

**Uses:**
- Hemorrhage detection (traumatic brain injury, microbleeds)
- Chronic blood products

### Proton Density (PD)

**Characteristics:**
- Long TR, Short TE
- Shows hydrogen density

**Appearance:**
- High signal: High water/proton content
- Low signal: Low proton density (air, bone)

**Uses:**
- Cartilage imaging (knee)
- Internal derangement of joints

### Gradient Echo (GRE)

**Types:**
- T1-weighted GRE
- T2*-weighted GRE

**Characteristics:**
- Faster than spin echo
- More susceptible to artifacts
- Used for blood flow imaging

### Diffusion-Weighted Imaging (DWI)

**Principle:**
- Measures random (Brownian) motion of water molecules

**Appearance:**
- **Bright**: Restricted diffusion (acute stroke, abscess, highly cellular tumors)
- **Dark**: Free diffusion (normal tissue, cysts)

**ADC (Apparent Diffusion Coefficient) Map:**
- Quantitative measure
- Opposite to DWI signal
- High ADC = high diffusion (dark on DWI)
- Low ADC = restricted diffusion (bright on DWI)

**Uses:**
- **Acute stroke** (most important - detects within minutes!)
- Abscess vs. necrotic tumor
- Epidermoid vs. arachnoid cyst

## Signal Intensity Summary

| Tissue/Substance | T1 | T2 | FLAIR |
|-----------------|-----|-----|-------|
| Fat | Bright | Bright | Bright |
| Water/CSF | Dark | Bright | Dark |
| Edema | Dark | Bright | Bright |
| Acute hemorrhage | Variable | Dark | Dark |
| Subacute hemorrhage | Bright | Bright | Bright |
| Chronic hemorrhage | Dark (rim) | Very dark | Very dark |
| Proteinaceous fluid | Bright | Variable | Bright |
| Calcium | Dark | Dark | Dark |
| Cortical bone | Dark | Dark | Dark |
| Air | Dark | Dark | Dark |
| Gray matter | Gray | Light gray | Light gray |
| White matter | Lighter gray | Darker gray | Darker gray |

## Contrast Agents

### Gadolinium-Based Contrast

**Properties:**
- Paramagnetic
- Shortens T1 relaxation time
- Causes **T1 brightening** (enhancement)

**Types:**
- **Linear agents**: Higher risk of NSF
- **Macrocyclic agents**: More stable, lower NSF risk (preferred)

### Contrast Enhancement Indicates:

1. **Breakdown of blood-brain barrier** (brain/spine)
2. **Vascularity** (tumors, inflammation)
3. **Scar tissue** vs. disc herniation (spine)

### Nephrogenic Systemic Fibrosis (NSF)

**Risk factors:**
- Severe renal impairment (eGFR < 30)
- Linear gadolinium agents

**Prevention:**
- Check renal function
- Use macrocyclic agents
- Avoid gadolinium if eGFR < 30

**NSF nearly eliminated** with modern practices and agents

### Gadolinium Deposition

- Recent concern: Gadolinium retention in brain
- Clinical significance unclear
- More common with linear agents
- Use lowest necessary dose

## MRI Safety

### Magnetic Field Hazards

#### 1. Ferromagnetic Objects
- **Projectile risk**: Objects fly toward magnet
- Examples: Oxygen tanks, IV poles, tools
- **Zone system**:
  - Zone I: Public
  - Zone II: Waiting area
  - Zone III: Controlled access (screened)
  - Zone IV: Magnet room (fully screened)

#### 2. Implanted Devices

**Absolute Contraindications:**
- Cardiac pacemakers (most)
- ICDs (most)
- Cochlear implants (most older models)
- Ferromagnetic aneurysm clips
- Metallic foreign bodies in eye
- Some neurostimulators

**Conditional (MRI-safe/conditional):**
- Some modern pacemakers/ICDs
- Most orthopedic hardware (stainless steel, titanium)
- Sternal wires
- Most vascular stents (after 6 weeks)
- Hip/knee replacements

**Safe:**
- Dental fillings
- Copper IUD
- Titanium implants

**Always check**: Device manufacturer, field strength compatibility

#### 3. Pregnancy

- Avoid 1st trimester if possible (no proven harm, but conservative)
- No gadolinium (crosses placenta)
- Generally safe after 1st trimester

#### 4. Claustrophobia

- ~5-10% of patients
- Solutions: Open MRI, sedation, music, prism glasses

#### 5. Heating/Burns

- RF energy can heat tissue
- Risk with: Tattoos (metallic ink), external monitors, wires forming loops

### Screening

**Every patient must be screened for:**
- Pacemakers/ICDs
- Aneurysm clips
- Cochlear implants
- Metal fragments
- Previous surgery
- Tattoos
- Pregnancy

## MRI Artifacts

### 1. Motion Artifact

- Patient movement, breathing, blood flow
- Ghosting, blurring
- Solutions: Breath-holds, cardiac gating, faster sequences

### 2. Susceptibility Artifact

- Magnetic field inhomogeneity near metal or air-tissue interfaces
- Signal loss, geometric distortion
- Worse on GRE sequences
- Common: Dental work, surgical hardware, air-bone interfaces (sinuses)

### 3. Chemical Shift Artifact

- Fat and water protons precess at slightly different frequencies
- Bright and dark lines at fat-water interfaces
- Perpendicular to frequency-encoding direction

### 4. Aliasing (Wrap-around)

- Anatomy outside field of view wraps to opposite side
- Solution: Larger FOV, oversampling, swap phase/frequency

### 5. Truncation (Gibbs) Artifact

- Bright and dark lines at high-contrast interfaces
- Due to finite sampling
- Reduced with higher matrix

## Common MRI Protocols

### Brain MRI

**Standard sequences:**
1. Sagittal T1
2. Axial T2
3. Axial FLAIR
4. Axial DWI
5. +/- Gradient echo (T2*)
6. +/- Post-gadolinium T1

**Stroke protocol:**
- DWI (most important!)
- FLAIR, T2*, GRE
- MRA (CT angiography)
- Perfusion (advanced)

### Spine MRI

**Standard sequences:**
1. Sagittal T1
2. Sagittal T2
3. Axial T2 (at levels of interest)
4. +/- Post-gadolinium T1 (for infection, tumor)

### MSK (Musculoskeletal) MRI

**Example: Knee**
1. Sagittal PD or T2
2. Coronal PD or T2
3. Axial PD or T2
4. +/- Fat-suppressed sequences

## Advanced Techniques

### MR Angiography (MRA)

**Techniques:**
1. **Time-of-Flight (TOF)**: Uses flow to create bright vessels
2. **Contrast-enhanced MRA**: Gadolinium injection, 3D acquisition
3. **Phase contrast**: Measures flow velocity

**Uses:**
- Carotid stenosis
- Intracranial aneurysms
- Renal artery stenosis

### MR Spectroscopy (MRS)

- Measures metabolites (not just hydrogen in water)
- Metabolites: NAA, choline, creatine, lactate
- Uses: Brain tumor characterization, metabolic disorders

### Functional MRI (fMRI)

- Measures brain activity (BOLD - blood oxygen level dependent)
- Uses: Pre-surgical mapping, research

### MR Elastography

- Measures tissue stiffness
- Uses: Liver fibrosis staging

## Interactive Self-Assessment

### Question 1
**On a T1-weighted image, CSF appears:**
- A) Bright (high signal)
- B) Dark (low signal)
- C) Gray
- D) Variable

<details>
<summary>Click for answer</summary>

**Answer: B) Dark (low signal)**

On T1-weighted images, fluids (including CSF) appear dark. Fat appears bright on T1. A simple mnemonic: "T1 = Water black, Fat white." On T2-weighted images, this reverses (water is bright).
</details>

### Question 2
**Which MRI sequence is most sensitive for detecting acute stroke?**
- A) T1
- B) T2
- C) FLAIR
- D) DWI (Diffusion-weighted imaging)

<details>
<summary>Click for answer</summary>

**Answer: D) DWI (Diffusion-weighted imaging)**

DWI is the most sensitive sequence for acute stroke, detecting cytotoxic edema within minutes of symptom onset. It shows restricted diffusion (bright signal on DWI, dark on ADC map) in acute infarction.
</details>

### Question 3
**What is an absolute contraindication to MRI?**
- A) Hip replacement
- B) Sternal wires
- C) Cardiac pacemaker (most models)
- D) Dental fillings

<details>
<summary>Click for answer</summary>

**Answer: C) Cardiac pacemaker (most models)**

Most traditional cardiac pacemakers are absolute contraindications to MRI due to risk of device malfunction, movement, and heating. However, some newer MRI-conditional pacemakers exist. Hip replacements, sternal wires, and dental fillings are generally MRI-safe.
</details>

### Question 4
**What does gadolinium contrast do to signal on T1-weighted images?**
- A) Decreases signal (darkens)
- B) Increases signal (brightens)
- C) No effect
- D) Variable effect

<details>
<summary>Click for answer</summary>

**Answer: B) Increases signal (brightens)**

Gadolinium is paramagnetic and shortens T1 relaxation time, causing T1 brightening (enhancement). This is seen in vascular structures, areas of blood-brain barrier breakdown, and inflammatory/tumorous tissue.
</details>

## Key Takeaways

- MRI uses magnetic fields and radiofrequency, NO ionizing radiation
- T1: Water dark, Fat bright (anatomy, post-contrast)
- T2: Water bright, Fat bright (pathology detection)
- FLAIR: T2 with CSF suppression (brain lesions)
- DWI: Detects acute stroke within minutes (restricted diffusion)
- Gadolinium enhances on T1 (indicates vascularity, BBB breakdown)
- Safety critical: Screen for pacemakers, clips, metal
- Excellent soft tissue contrast, ideal for brain, spine, joints
- Longer scan times than CT
- More expensive than CT

## MRI vs. CT Quick Reference

| Factor | MRI | CT |
|--------|-----|-----|
| Radiation | None | Yes |
| Speed | Slower (20-60 min) | Faster (seconds to minutes) |
| Bone detail | Poor | Excellent |
| Soft tissue | Excellent | Good |
| Acute stroke | DWI (best) | Non-contrast (rule out hemorrhage) |
| Contraindications | Pacemakers, clips | Pregnancy (relative) |
| Contrast allergy | Rare (gadolinium) | More common (iodine) |
| Claustrophobia | Common issue | Rare issue |
| Availability | Moderate | High |
| Cost | Higher | Lower |

---

[← Previous: CT Scanning](./02_CT_Scanning.md) | [Next: Ultrasound →](./04_Ultrasound.md) | [Main Hub](../README.md)
