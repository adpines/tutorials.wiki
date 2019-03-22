Author: Adam Pines

Date: 2/18/19

Replicator: Matthew Cieslak

Goal: To replicate comparative developmental and head-motion relations of FA, ICVF, and RTOP

Input data: Initial Data consists of subjects' T1's, topup reference scan, and multi-shell DWI's (b=0, 300, 800, and 2000). The combined size of DWIs from all subjects is substantial (hundreds of GBs).

Path to example input data: /data/joy/BBL/tutorials/exampleData/AMICO_NODDI/raw/

Code: /data/joy/BBL/tutorials/code/multishell_diffusion

**1. Preprocessing (Raw --> Distortion corrected image)**
Preprocessing though the wrapper will submit Multishell_PreProc jobs for each subject. 
Syntax: `/data/joy/BBL/tutorials/code/multishell_diffusion/PreProc/wrap_MultiShell_PreProc.sh`

Output: topup, motion, and eddy corrected data with t1 mask. Also includes coregistrations (transforms via .mat files and needed coregistered images) for each subject. NODDI scalars (and their coregs) are also included in preproc - should output to an AMICO/NODDI folder within subject directory.

**2. MAPL Fitting**
This also works as a wrapper.

Syntax: `/data/joy/BBL/tutorials/code/multishell_diffusion/wrap_MultiShell_mapl.sh`

Output: RTAP,RTPP, and RTOP for subjects. Also can output bases function fits.

**3. Tractography**

FA/Tractography in wrapper form. Like others, it will run through every subject in your "general" file path.
Syntax: `/data/joy/BBL/tutorials/code/multishell_diffusion/PostProc/wrap_determTract.sh`

Output: Camino FA map, scalar weighted connectivity matrices.


**3. Developmental Effects (Mean White matter, voxelwise, edgewise)**
Here we have to extract the mean white matter value of each scalar. This is done in standard space using a standardized white matter mask for a basis of equivalence between subjects. First you have to transform all subject scalar maps to the PNC template using ANTs.
Syntax: `/data/joy/BBL/tutorials/code/multishell_diffusion/PostProc/wrap_MultiShell_std_space.sh`

Output

**4. Mean relative RMS effects (Mean white matter)**

