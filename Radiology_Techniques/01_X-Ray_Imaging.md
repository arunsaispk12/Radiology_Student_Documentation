# X-Ray Imaging

## Overview

X-ray imaging (radiography) is the oldest and most widely used medical imaging technique. It uses ionizing radiation to create 2D images of internal structures based on differential absorption.

## Physics of X-Ray Production

### X-Ray Tube

```
X-Ray Tube Components:
├── Cathode (Negative)
│   └── Tungsten filament (heated to emit electrons)
├── Anode (Positive)
│   └── Tungsten target (struck by electrons)
└── High voltage (kVp)
    └── Accelerates electrons from cathode to anode
```

### X-Ray Generation

1. **Thermionic emission**: Heated filament releases electrons
2. **Acceleration**: High voltage (40-150 kVp) accelerates electrons
3. **Collision**: Electrons strike tungsten target
4. **X-ray production**:
   - 99% → Heat (must be dissipated)
   - 1% → X-rays

### Types of X-Rays Produced

1. **Bremsstrahlung (Braking) Radiation** (90%)
   - Electron deceleration near nucleus
   - Continuous spectrum of energies

2. **Characteristic Radiation** (10%)
   - Electron ejects inner shell electron
   - Specific energy levels for tungsten

## X-Ray Interactions with Matter

### Four Main Interactions

1. **Photoelectric Absorption**
   - X-ray completely absorbed
   - Transfers all energy to atom
   - **Dominant in bone, contrast media**
   - Produces image contrast

2. **Compton Scattering**
   - X-ray partially absorbed
   - Changes direction (scatter)
   - **Dominant in soft tissue**
   - Degrades image quality

3. **Transmission** (no interaction)
   - X-ray passes through
   - Creates dark areas on image
   - **Air, soft tissue**

4. **Coherent Scattering**
   - Minimal clinical significance

## Image Formation

### Radiographic Densities

From darkest (most radiolucent) to brightest (most radiopaque):

```
1. AIR / GAS → BLACK
   Example: Lungs, bowel gas

2. FAT → DARK GRAY
   Example: Subcutaneous fat

3. SOFT TISSUE / WATER → GRAY
   Example: Organs, muscle, blood

4. BONE / CALCIUM → WHITE
   Example: Skeleton

5. METAL → BRIGHT WHITE
   Example: Prostheses, surgical clips
```

**Mnemonic**: **A**ll **F**riends **S**eem **B**oring **M**ostly

### Factors Affecting Image Quality

#### 1. Contrast
- Difference between adjacent densities
- **Increased by**: Lower kVp, contrast agents
- **Decreased by**: Scatter, fog

#### 2. Density (Brightness)
- Overall blackening of film
- **Controlled by**: mAs (milliampere-seconds)

#### 3. Spatial Resolution
- Ability to distinguish small structures
- **Improved by**: Small focal spot, less magnification, closer detector

#### 4. Noise
- Random variation in image
- **Increased by**: Low mAs (fewer photons)
- **Reduced by**: Higher mAs (more radiation!)

## Technical Factors

### kVp (Kilovoltage Peak)

**Controls:**
- X-ray energy and penetration
- Image contrast

**Effects:**
- **Higher kVp** (80-120):
  - More penetration
  - Lower contrast (more gray scale)
  - Lower patient dose
  - Used for: Chest X-rays, thick body parts

- **Lower kVp** (50-70):
  - Less penetration
  - Higher contrast (more black & white)
  - Higher patient dose
  - Used for: Extremities, mammography

### mAs (Milliampere-Seconds)

**Controls:**
- Number of X-rays produced
- Image density (brightness)

**Effects:**
- **Higher mAs**:
  - Darker image (more blackening)
  - Less noise (more photons)
  - Higher radiation dose

- **Lower mAs**:
  - Lighter image
  - More noise (quantum mottle)
  - Lower radiation dose

**Relationship**: Doubling mAs → Doubles radiation dose

### Distance

1. **Source-to-Image Distance (SID)**
   - Standard: 40 inches (100 cm) or 72 inches (180 cm)
   - Increased SID → Less magnification, sharper image

2. **Object-to-Image Distance (OID)**
   - Increased OID → More magnification, blur

## Common Radiographic Views

### Chest X-Ray

#### PA (Posterior-Anterior) View
- **Standard upright chest X-ray**
- X-ray beam: Back → Front
- Patient facing detector
- Arms abducted, scapulae rotated out
- **Advantages**:
  - Heart closer to detector → Less magnification
  - Better heart size assessment (CTR)

#### AP (Anterior-Posterior) View
- **Portable/supine chest X-ray**
- X-ray beam: Front → Back
- **Limitations**:
  - Heart magnification (further from detector)
  - Cannot assess true cardiac size
  - Often labeled as "AP" on image

#### Lateral View
- Patient side against detector
- Left lateral standard (heart closer)
- Shows:
  - Retrosternal space (RV)
  - Retrocardiac space (lower lobes)
  - Fissures
  - Spine

### Abdominal X-Ray

#### Supine (KUB - Kidney, Ureter, Bladder)
- Patient lying down
- Standard view
- Shows: Soft tissues, bowel gas, calcifications

#### Upright
- Detects free air (pneumoperitoneum)
- Air-fluid levels in bowel obstruction

### Extremity X-Rays

**Standard**: Minimum 2 orthogonal views (90° apart)
- AP and Lateral (most common)
- Oblique views for specific indications

**Joints**: Must include joint above and below for fractures

## Digital Radiography

### CR (Computed Radiography)
- Photostimulable phosphor plate
- Requires separate reader
- Being phased out

### DR (Digital Radiography)
- Direct digital detector
- Immediate image display
- Lower dose, better workflow
- **Most common now**

**Advantages of Digital:**
- Image manipulation (windowing)
- PACS integration
- Lower radiation dose
- Wider exposure latitude (harder to over/underexpose)

## Radiation Safety

### ALARA Principle
**As Low As Reasonably Achievable**

### Three Pillars of Radiation Protection

1. **Time**
   - Minimize exposure duration

2. **Distance**
   - Inverse square law: Doubling distance → 1/4 radiation
   - Stand back during fluoroscopy

3. **Shielding**
   - Lead aprons (0.5 mm Pb equivalent)
   - Thyroid shields
   - Gonad shields (when appropriate)

### Radiation Doses (Approximate)

| Exam | Effective Dose | Equivalent Background Radiation |
|------|----------------|--------------------------------|
| Chest X-ray (PA) | 0.02 mSv | 2-3 days |
| Abdomen X-ray | 0.7 mSv | 3-4 months |
| Pelvis X-ray | 0.6 mSv | 3 months |
| Lumbar spine | 1.5 mSv | 6-7 months |
| CT head | 2 mSv | 1 year |
| CT chest | 7 mSv | 3 years |
| CT abdomen/pelvis | 10 mSv | 4-5 years |

**Natural background radiation**: ~3 mSv/year (varies by location)

### Special Populations

#### Pregnancy
- Avoid if possible, especially 1st trimester
- Shield abdomen/pelvis
- Use alternative imaging (ultrasound, MRI)
- Fetal dose < 50 mGy generally considered safe

#### Children
- More radiosensitive (longer to manifest effects)
- Use lower doses
- Justify carefully
- "Image Gently" campaign

## Contrast Agents for X-Ray

### Barium Sulfate
- **Use**: GI tract imaging
- **Properties**: Inert, not absorbed
- **Contraindication**: Suspected perforation (use water-soluble)

### Iodinated Contrast
- **Use**: IVP, angiography (now mostly CT)
- **Types**:
  - Ionic (older, higher osmolality)
  - Non-ionic (modern, lower osmolality)

## Common Artifacts

1. **Motion Blur**
   - Patient/organ movement
   - Blur on image

2. **Grid Lines**
   - Anti-scatter grid visible
   - Grid malfunction

3. **Double Exposure**
   - Imaging plate used twice

4. **External Objects**
   - Clothing, jewelry, tubes, monitoring leads

## Interactive Self-Assessment

### Question 1
**What controls the penetrating power of X-rays?**
- A) mAs
- B) kVp
- C) SID
- D) Focal spot size

<details>
<summary>Click for answer</summary>

**Answer: B) kVp (kilovoltage peak)**

kVp controls the energy of the X-ray beam, which determines its penetrating power. Higher kVp = more energy = more penetration. mAs controls the quantity (number) of X-rays, not their energy.
</details>

### Question 2
**Which tissue appears most radiopaque (white) on an X-ray?**
- A) Air
- B) Fat
- C) Muscle
- D) Bone

<details>
<summary>Click for answer</summary>

**Answer: D) Bone**

The order from most radiopaque (white) to most radiolucent (black): Metal > Bone > Soft tissue/water > Fat > Air. Bone absorbs X-rays well due to calcium content, appearing white.
</details>

### Question 3
**What is the advantage of a PA chest X-ray over an AP view?**
- A) Faster acquisition
- B) Lower radiation dose
- C) Less cardiac magnification
- D) Better lung visualization

<details>
<summary>Click for answer</summary>

**Answer: C) Less cardiac magnification**

In a PA view, the heart is closer to the detector (back of patient), minimizing magnification. This allows accurate cardiothoracic ratio measurement. In an AP view, the heart is further from the detector, causing magnification.
</details>

### Question 4
**What does ALARA stand for in radiation safety?**
- A) Always Limit All Radiation Annually
- B) As Low As Reasonably Achievable
- C) Avoid Long And Repeated Acquisitions
- D) All Levels Are Relatively Acceptable

<details>
<summary>Click for answer</summary>

**Answer: B) As Low As Reasonably Achievable**

ALARA is the guiding principle in radiation protection. It means using the minimum amount of radiation necessary to obtain diagnostic quality images, achieved through proper technique, shielding, and justification.
</details>

## Key Takeaways

- X-rays are produced when electrons strike tungsten target
- Five radiographic densities: Air, Fat, Soft tissue, Bone, Metal
- kVp controls penetration and contrast; mAs controls quantity and density
- PA chest X-ray preferred over AP for cardiac size assessment
- ALARA principle: minimize radiation exposure
- Digital radiography (DR) has replaced film in most settings
- Always use at least 2 orthogonal views for extremities

## Practical Tips

### Reading Chest X-Rays Systematically
1. **Technical quality**: Rotation, inspiration, penetration
2. **Airways**: Trachea, carina, main bronchi
3. **Bones**: Ribs, clavicles, spine, scapulae
4. **Cardiac**: Size, borders
5. **Diaphragm**: Position, costophrenic angles
6. **External**: Lines, tubes, devices
7. **Fields** (lungs): Compare sides, look for masses/infiltrates
8. **Great vessels**: Aortic knob, hilar structures

**Mnemonic**: **A**BC**D**E**F**G

---

[← Back to Radiology Techniques](./README.md) | [Next: CT Scanning →](./02_CT_Scanning.md) | [Main Hub](../README.md)
