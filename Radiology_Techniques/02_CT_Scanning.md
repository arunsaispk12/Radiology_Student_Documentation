# CT Scanning (Computed Tomography)

## Overview

CT scanning creates cross-sectional images using X-rays and computer reconstruction. It's fast, widely available, and excellent for visualizing bones, soft tissues, and acute pathology.

## CT Physics Basics

### Principle
```
CT Process:
X-ray tube rotates around patient
  ↓
Detectors measure transmitted radiation from multiple angles
  ↓
Computer reconstructs cross-sectional images
  ↓
3D volume created from stacked slices
```

### Generations of CT Scanners

1. **First Generation** (1970s)
   - Single detector, pencil beam
   - Translate-rotate
   - Very slow (5 min/slice)

2. **Second Generation**
   - Multiple detectors, fan beam
   - Faster but still slow

3. **Third Generation** (Most common now)
   - Rotating tube and detector array
   - Fan beam
   - Fast acquisition

4. **Fourth Generation**
   - Rotating tube, stationary detector ring
   - Less common

5. **Modern: Helical/Spiral CT**
   - Continuous rotation while table moves
   - Volume acquisition
   - Fast, excellent reformats

6. **Multi-Detector CT (MDCT)**
   - Multiple detector rows (4, 16, 64, 128, 256, 320)
   - Very fast
   - Isotropic voxels → Excellent MPR

## Hounsfield Units (HU)

### CT Attenuation Scale

CT density measured in **Hounsfield Units**:

```
HU = ((μ tissue - μ water) / μ water) × 1000
```

**Reference points:**
- Water = 0 HU (by definition)
- Air = -1000 HU

### Typical HU Values

| Tissue | HU Range |
|--------|----------|
| Air | -1000 |
| Lung | -950 to -700 |
| Fat | -100 to -50 |
| Water | 0 |
| CSF | 0 to 15 |
| Blood (acute) | 50 to 90 |
| Gray matter | 35 to 45 |
| White matter | 25 to 35 |
| Muscle | 40 to 60 |
| Liver | 50 to 70 |
| Spleen | 45 to 65 |
| Kidney | 30 to 50 |
| Soft tissue | 40 to 80 |
| Bone (cortical) | 400 to 1000+ |
| Bone (trabecular) | 100 to 400 |
| Calcium | 100 to 400+ |
| Contrast-enhanced vessel | 100 to 300 |
| Metal | 1000 to 3000+ |

**Practical Use:**
- Characterize lesions (fat, fluid, soft tissue, calcium)
- Differentiate hemorrhage from fluid
- Identify calcifications

### Examples of HU in Diagnosis

**Adrenal Mass:**
- < -10 HU → Fat (benign adenoma)
- > 10 HU → Not adenoma, needs further evaluation

**Renal Cyst:**
- 0-20 HU → Simple cyst
- > 20 HU → Complex, may be solid

**Stroke:**
- Acute infarct: Decreased density (lose ~2-3 HU per hour initially)
- Hemorrhage: Increased density (70-100 HU acute)

## Windowing

### Concept
Window displays a selected range of HU values

**Window Components:**
1. **Window Width (WW)**: Range of HU displayed
2. **Window Level (WL/WC)**: Center of the range

### Standard Windows

| Window | WW | WL | Use |
|--------|-----|-----|-----|
| Lung | 1500 | -600 | Lung parenchyma |
| Mediastinal/Soft tissue | 350-400 | 40-50 | Organs, vessels, masses |
| Bone | 2000-4000 | 300-500 | Skeletal structures |
| Brain | 80-100 | 35-40 | Brain tissue |
| Stroke | 8-30 | 30-40 | Subtle brain changes |
| Liver | 150-250 | 50-70 | Abdominal organs |

**Key Concept:**
- **Wide window** (high WW): More gray shades, less contrast
  - Example: Lung window (WW 1500)
- **Narrow window** (low WW): More contrast, more black/white
  - Example: Brain window (WW 80)

**Interactive tip:** Same image, different windows show different pathology!

## CT Contrast Agents

### Iodinated Contrast

**Properties:**
- High atomic number (iodine = 53)
- Strong X-ray attenuation (appears bright)
- Typical concentration: 300-370 mg iodine/mL

#### Types

1. **Ionic (High Osmolality)**
   - Older generation
   - Higher adverse reaction rate
   - Cheaper
   - Rarely used now

2. **Non-ionic (Low Osmolality)**
   - Modern standard
   - Lower adverse reaction rate
   - More expensive
   - Preferred for IV use

3. **Iso-osmolar**
   - Equal to blood osmolality
   - Lowest reaction rate
   - Most expensive

### IV Contrast Protocols

#### Timing of Scans

```
Standard Abdominal CT Protocol:

Non-contrast phase (optional)
  ↓
Contrast injection (1.5-2 mL/sec, 100-150 mL total)
  ↓
Arterial phase (25-30 sec delay)
  - Optimal for: Aorta, arteries, hypervascular tumors
  ↓
Portal venous phase (60-70 sec delay)
  - Optimal for: Liver, most abdominal imaging
  ↓
Delayed/Equilibrium phase (3-5 min) (optional)
  - Optimal for: Urinary tract, some tumors
```

#### Contrast Reactions

**Categories:**

1. **Physiologic (Common)**
   - Warmth, metallic taste
   - Normal, self-limited

2. **Allergic-like (1-3%)**
   - Mild: Hives, itching
   - Moderate: Bronchospasm, angioedema
   - Severe: Anaphylaxis (rare, ~0.01%)

**Treatment:**
- Mild: Observation, antihistamines
- Moderate: Bronchodilators, steroids, epinephrine
- Severe: Epinephrine, IV fluids, airway support

**Premedication** (for history of prior reaction):
- Prednisone 50 mg PO at 13, 7, and 1 hour before
- + Diphenhydramine 50 mg PO 1 hour before

3. **Contrast-Induced Nephropathy (CIN)**
   - Risk factors: Pre-existing renal disease, diabetes, dehydration
   - Prevention: Hydration, minimize contrast volume
   - Generally reversible

**Renal Function Guidelines:**
- eGFR > 45: Safe
- eGFR 30-44: Weigh risks/benefits
- eGFR < 30: Consider alternative imaging or dialysis

### Oral Contrast

**Positive Contrast:**
- Dilute iodine or barium
- Opacifies bowel (bright)
- Use: Define bowel anatomy, detect leaks

**Negative Contrast:**
- Water or air
- Bowel appears dark
- Use: CT enterography (better mucosal visualization)

**Neutral Contrast:**
- Low-density agent (0-20 HU)
- Use: Pancreatic protocols

**Current trend:** Many CT protocols now **without oral contrast** (faster, equally diagnostic for many indications)

## Image Reconstruction

### Multi-Planar Reformation (MPR)

**Planes:**
- **Axial** (transverse): Standard acquisition plane
- **Coronal**: Front-to-back view
- **Sagittal**: Side-to-side view
- **Oblique**: Custom angles

**Requirements:**
- Thin slices (< 3 mm)
- Isotropic voxels (equal in all dimensions)

### Maximum Intensity Projection (MIP)

- Displays brightest voxel along each ray
- Excellent for: CTA, bone, calcifications
- Removes soft tissue detail

### Minimum Intensity Projection (MinIP)

- Displays darkest voxel
- Excellent for: Airway visualization, emphysema

### Volume Rendering (VR)

- 3D visualization
- Useful for: Surgical planning, patient communication
- Can be manipulated in 3D

## Radiation Dose

### Dose Metrics

**CT Dose Index (CTDIvol)**
- Dose for single rotation
- Units: mGy

**Dose Length Product (DLP)**
- CTDIvol × scan length
- Units: mGy·cm

**Effective Dose**
- Estimates whole-body dose
- Units: mSv
- Approximate: Effective dose (mSv) ≈ DLP × conversion factor

### Typical CT Doses

| Exam | Effective Dose (mSv) |
|------|---------------------|
| CT head | 2 |
| CT chest | 7 |
| CT abdomen/pelvis | 10 |
| CT pulmonary angiogram (CTPA) | 7-10 |
| CT coronary angiogram | 5-15 |
| Triple rule-out CT | 15-20 |

**Comparison:**
- Chest X-ray: 0.02 mSv
- Annual background: ~3 mSv
- CT abdomen/pelvis = ~3 years of background radiation

### Dose Reduction Techniques

1. **Automatic Exposure Control (AEC)**
   - Modulates mA based on patient size
   - Reduces dose by 20-40%

2. **Iterative Reconstruction**
   - Computer algorithms reduce noise
   - Allows lower mAs
   - Replaces older filtered back-projection

3. **Tube Current Modulation**
   - Varies mA during rotation (less through shoulders, more through sides)

4. **Appropriate Protocols**
   - Pediatric protocols (lower doses)
   - Limit scan range
   - Single-phase vs. multi-phase

5. **Justification**
   - Only scan when clinically indicated

## Artifacts

### Common CT Artifacts

1. **Motion Artifact**
   - Patient movement, breathing, cardiac motion
   - Streaking, blur
   - Solution: Faster scans, breath-holds, cardiac gating

2. **Beam Hardening**
   - Low-energy photons absorbed preferentially
   - Dark streaks between dense objects
   - Example: Posterior fossa between petrous bones

3. **Metal Artifact**
   - Streaking around metal (prostheses, dental fillings)
   - Solutions: Iterative reconstruction, metal artifact reduction algorithms

4. **Partial Volume Averaging**
   - Voxel contains two different tissues
   - Averaged HU
   - Solution: Thinner slices

5. **Ring Artifact**
   - Detector malfunction
   - Circular rings on image

## Special CT Applications

### CT Angiography (CTA)

**Technique:**
- Bolus tracking or test bolus
- Thin slices (< 1 mm)
- Arterial phase timing
- 3D reconstruction (MIP, VR)

**Common CTAs:**
- **Pulmonary artery** (PE protocol)
- **Aorta** (dissection, aneurysm)
- **Carotid/vertebral** (stroke workup)
- **Coronary arteries** (CAD evaluation)
- **Mesenteric** (ischemia)

### CT Perfusion

- Multiple rapid scans after contrast
- Measures blood flow, blood volume, mean transit time
- Use: Stroke, tumor characterization

### Dual-Energy CT

- Two different X-ray energies simultaneously
- Allows material decomposition
- Applications:
  - Kidney stone composition
  - Gout (urate crystal visualization)
  - Virtual non-contrast images
  - Iodine mapping

## Interactive Self-Assessment

### Question 1
**What is the HU range for fat on CT?**
- A) -1000 to -900
- B) -100 to -50
- C) 0 to 20
- D) 40 to 60

<details>
<summary>Click for answer</summary>

**Answer: B) -100 to -50 HU**

Fat typically measures -100 to -50 HU on CT. This allows identification of fatty lesions (lipomas, angiomyolipomas with macroscopic fat, fat-containing hernias). Lung parenchyma is darker (-700 to -950 HU), while soft tissue is brighter (40-80 HU).
</details>

### Question 2
**For a standard abdominal CT, when is the portal venous phase acquired?**
- A) 15-20 seconds post-injection
- B) 25-35 seconds post-injection
- C) 60-70 seconds post-injection
- D) 5 minutes post-injection

<details>
<summary>Click for answer</summary>

**Answer: C) 60-70 seconds post-injection**

The portal venous phase is acquired at 60-70 seconds and is the standard phase for abdominal imaging. It provides optimal enhancement of liver parenchyma, abdominal organs, and portal veins. The arterial phase (25-35 seconds) is used for vascular imaging and hypervascular tumors.
</details>

### Question 3
**Which window setting is appropriate for viewing lung parenchyma?**
- A) WW 80, WL 40 (brain)
- B) WW 350, WL 50 (soft tissue)
- C) WW 1500, WL -600 (lung)
- D) WW 2000, WL 500 (bone)

<details>
<summary>Click for answer</summary>

**Answer: C) WW 1500, WL -600 (lung window)**

The lung window has a wide width (1500) centered at a very low level (-600) to display the low-density lung tissue and air-filled structures. The same image viewed in soft tissue or brain windows would show the lungs as completely black.
</details>

### Question 4
**What is the main advantage of iterative reconstruction over filtered back-projection?**
- A) Faster image acquisition
- B) Better spatial resolution
- C) Reduced image noise, allowing lower radiation dose
- D) Eliminates all artifacts

<details>
<summary>Click for answer</summary>

**Answer: C) Reduced image noise, allowing lower radiation dose**

Iterative reconstruction algorithms reduce image noise compared to traditional filtered back-projection, which allows the use of lower mAs and thus lower radiation dose while maintaining diagnostic image quality. It doesn't significantly affect acquisition speed or eliminate all artifacts.
</details>

## Key Takeaways

- CT uses X-rays to create cross-sectional images
- Hounsfield units quantify tissue density (water = 0, air = -1000)
- Windowing displays different tissues (lung, soft tissue, bone, brain windows)
- IV contrast timing: Arterial (25-30s), Portal venous (60-70s), Delayed (3-5 min)
- Check renal function before IV contrast (eGFR)
- CT delivers higher radiation than X-ray but provides much more information
- MPR allows viewing in any plane with thin-slice acquisition
- Iterative reconstruction reduces noise and radiation dose

## Clinical Decision-Making

### When to Use CT

**Advantages:**
- Fast (good for trauma, critically ill)
- Excellent for bones and calcifications
- Good soft tissue contrast with IV contrast
- Widely available
- Less expensive than MRI

**Disadvantages:**
- Ionizing radiation
- Requires iodinated contrast for many indications (allergy, renal concerns)
- Limited soft tissue contrast without contrast
- Artifacts from metal

**CT vs. MRI:**
- **Use CT**: Trauma, acute abdomen, stones, bone detail, fast acquisition needed
- **Use MRI**: Soft tissue detail, no radiation, characterize lesions, pediatrics

---

[← Previous: X-Ray Imaging](./01_X-Ray_Imaging.md) | [Next: MRI Imaging →](./03_MRI_Imaging.md) | [Main Hub](../README.md)
