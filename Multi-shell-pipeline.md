Author: Adam Pines

Date: 2/18/19

Replicator: Matthew "Chili Czar" Cieslak

Goal: To replicate comparative developmental and head-motion relations of FA, ICVF, and RTOP

Input data: Initial Data consists of subjects' T1's, topup reference scan, and multi-shell DWI's (b=0, 300, 800, and 2000). The combined size of DWIs from all subjects is substantial (hundreds of GBs).

Path to example input data: /data/joy/BBL/tutorials/exampleData/AMICO_NODDI/raw/

Code: /data/joy/BBL/tutorials/code/multishell_diffusion

**1. Preprocessing (Raw --> Distortion corrected image)**
Syntax: Preprocessing though the wrapper will submit Multishell_PreProc jobs for each subject. `/data/joy/BBL/tutorials/code/multishell_diffusion/PreProc/wrap_MultiShell_PreProc.sh`

Output: topup, motion, and eddy corrected data with t1 mask. Also includes coregistrations (transforms via .mat files and needed coregistered images) for each subject. NODDI scalars (and their coregs) are also included in preproc - should output to an AMICO/NODDI folder within subject directory.

**2. Model Fitting and Tractography**
Syntax: MAPL

Output: 

Syntax: FA/Tractography
`/data/joy/BBL/tutorials/code/multishell_diffusion/PreProc/wrap_MultiShell_PreProc.sh`

Output: topup, motion, and eddy corrected data with t1 mask.

**3. Developmental Effects (Mean White matter, voxelwise, edgewise)**
**4. Mean relative RMS effects (Mean white matter)**

