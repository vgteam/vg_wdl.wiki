## Setup Instructions
#### Setup the main working directory
cd into a directory with at least 200 GB of allocated Disk space
```
cd /data/$USER
```
Launch an interactive session on Biowulf and load requisite Biowulf modules:
```
sinteractive
module load cromwell/40 git python/3.6
```
Clone the github repo and create a work directory for running the wdl workflow:
```
VG_WDL_DIR="/data/$USER/test_vg_wdl_run/wdl_tools"
mkdir -p ${VG_WDL_DIR} && cd ${VG_WDL_DIR}
git clone https://github.com/vgteam/vg_wdl.git
```
Download workflow inputs and set up miniwdl virtual environment to run vg_wdl workflows:
```
WORKFLOW_INPUT_DIR="/data/$USER/test_vg_wdl_run/workflow_inputs"
${VG_WDL_DIR}/vg_wdl/scripts/setup_vg_wdl.sh -g ${WORKFLOW_INPUT_DIR} -v ${VG_WDL_DIR}
exit
```

## Tiny HG002 Example
Create small workflow inputs directory and download files
```
WORKFLOW_INPUT_DIR="/data/$USER/test_vg_wdl_run/tiny_workflow_inputs"
VG_WDL_DIR="/data/$USER/test_vg_wdl_run/wdl_tools"
${VG_WDL_DIR}/vg_wdl/scripts/setup_vg_wdl.sh -g ${WORKFLOW_INPUT_DIR} -v ${VG_WDL_DIR} -t true
```
Collect input read data
```
COHORT_NAME="HG002"
VG_WDL_DIR="/data/$USER/test_vg_wdl_run/wdl_tools"
COHORT_WORKFLOW_DIR="/data/$USER/test_vg_wdl_run/${COHORT_NAME}_cohort_workdir"
${VG_WDL_DIR}/vg_wdl/scripts/setup_input_reads.sh -i ${COHORT_NAME} -w ${COHORT_WORKFLOW_DIR} -t true
```
#### Step 1: Maternal-Paternal-Proband VG Mapping
CD into cohort work directory and setup input variables.
Only need to change `MATERNAL_SAMPLE_NAME`, `PATERNAL_SAMPLE_NAME` and `PROBAND_SAMPLE_NAME` from this template.
```
MATERNAL_SAMPLE_NAME="HG004"
PATERNAL_SAMPLE_NAME="HG003"
PROBAND_SAMPLE_NAME="HG002"
VG_WDL_DIR="/data/$USER/test_vg_wdl_run/wdl_tools"
WORKFLOW_INPUT_DIR="/data/$USER/test_vg_wdl_run/tiny_workflow_inputs"
COHORT_WORKFLOW_DIR="/data/$USER/test_vg_wdl_run/${PROBAND_SAMPLE_NAME}_cohort_workdir"
```
Setup workflow bash script
```
${VG_WDL_DIR}/vg_wdl/scripts/setup_trio_mapping_script.part_1.sh -p ${PROBAND_SAMPLE_NAME} -m ${MATERNAL_SAMPLE_NAME} -f ${PATERNAL_SAMPLE_NAME} -w ${COHORT_WORKFLOW_DIR} -g ${WORKFLOW_INPUT_DIR} -v ${VG_WDL_DIR} -t true
```
Run the trio mapping workflow
```
cd ${COHORT_WORKFLOW_DIR}
sbatch --cpus-per-task=2 --mem=10g --gres=lscratch:50 --time=15:00:00 ${PROBAND_SAMPLE_NAME}_cohort_trio_map.part_1.sh
```
#### Step 2: Maternal-Paternal-Proband Genotyping
Setup workflow bash script
```
MATERNAL_SAMPLE_NAME="HG004"
PATERNAL_SAMPLE_NAME="HG003"
PROBAND_SAMPLE_NAME="HG002"
VG_WDL_DIR="/data/$USER/test_vg_wdl_run/wdl_tools"
WORKFLOW_INPUT_DIR="/data/$USER/test_vg_wdl_run/tiny_workflow_inputs"
COHORT_WORKFLOW_DIR="/data/$USER/test_vg_wdl_run/${PROBAND_SAMPLE_NAME}_cohort_workdir"

${VG_WDL_DIR}/vg_wdl/scripts/setup_trio_calling_script.part_2.sh -p ${PROBAND_SAMPLE_NAME} -m ${MATERNAL_SAMPLE_NAME} -f ${PATERNAL_SAMPLE_NAME} -w ${COHORT_WORKFLOW_DIR} -g ${WORKFLOW_INPUT_DIR} -v ${VG_WDL_DIR} -t true
```
Run the trio genotyping workflow
```
cd ${COHORT_WORKFLOW_DIR}
sbatch --cpus-per-task=2 --mem=10g --gres=lscratch:50 --time=10:00:00 ${PROBAND_SAMPLE_NAME}_cohort_trio_call.part_2.sh
```
#### Step 3: Paternal Graph Construction
Setup workflow bash script
```
MATERNAL_SAMPLE_NAME="HG004"
PATERNAL_SAMPLE_NAME="HG003"
PROBAND_SAMPLE_NAME="HG002"
VG_WDL_DIR="/data/$USER/test_vg_wdl_run/wdl_tools"
WORKFLOW_INPUT_DIR="/data/$USER/test_vg_wdl_run/tiny_workflow_inputs"
COHORT_WORKFLOW_DIR="/data/$USER/test_vg_wdl_run/${PROBAND_SAMPLE_NAME}_cohort_workdir"
PED_FILE="${WORKFLOW_INPUT_DIR}/HG002.ped"

${VG_WDL_DIR}/vg_wdl/scripts/setup_parent_graph_construct_script.part_3.sh -p ${PROBAND_SAMPLE_NAME} -m ${MATERNAL_SAMPLE_NAME} -f ${PATERNAL_SAMPLE_NAME} -c ${PED_FILE} -w ${COHORT_WORKFLOW_DIR} -g ${WORKFLOW_INPUT_DIR} -v ${VG_WDL_DIR} -t true
```
Run the parental graph construction workflow
```
cd ${COHORT_WORKFLOW_DIR}
sbatch --cpus-per-task=2 --mem=10g --gres=lscratch:50 --time=10:00:00 ${PROBAND_SAMPLE_NAME}_cohort_parental_graph_construction.part_3.sh
```
#### Step 4: Sibling VG Mapping against Parental Graph Reference
CD into cohort work directory and setup input variables.
The `-s` flag in the `setup_sibling_mapping_script.part_4.sh` script lists the sample IDs in the sibling list. The proband sample name should be listed first. Example: setup_sibling_mapping_script.part_4.sh -s 'HG002' -s 'SIBLING_1_ID' -s 'SIBLING_2_ID'
```
PROBAND_SAMPLE_NAME="HG002"
VG_WDL_DIR="/data/$USER/test_vg_wdl_run/wdl_tools"
WORKFLOW_INPUT_DIR="/data/$USER/test_vg_wdl_run/tiny_workflow_inputs"
COHORT_WORKFLOW_DIR="/data/$USER/test_vg_wdl_run/${PROBAND_SAMPLE_NAME}_cohort_workdir"

${VG_WDL_DIR}/vg_wdl/scripts/setup_sibling_mapping_script.part_4.sh -s ${PROBAND_SAMPLE_NAME} -w ${COHORT_WORKFLOW_DIR} -g ${WORKFLOW_INPUT_DIR} -v ${VG_WDL_DIR} -t true
```
Run the sibling alignment workflow
```
cd /data/${USER}/vg_wdl_testrun/${PROBAND_SAMPLE_NAME}_cohort_workdir
sbatch --cpus-per-task=2 --mem=10g --gres=lscratch:50 --time=10:00:00 ${PROBAND_SAMPLE_NAME}_cohort_2nd_iter_sibling_map.part_4.sh
```
#### Step 5: 2nd Iteration Sibling Genotyping and Cohort Joint Genotyping
CD into cohort work directory and setup input variables.
The `-s` flag in the `setup_pedigree_calling_script.part_5.sh` script lists the sample IDs in the sibling list. The proband sample name should be listed first. Example: setup_pedigree_calling_script.part_5.sh -s 'HG002' -s 'SIBLING_1_ID' -s 'SIBLING_2_ID' ...
```
MATERNAL_SAMPLE_NAME="HG004"
PATERNAL_SAMPLE_NAME="HG003"
PROBAND_SAMPLE_NAME="HG002"
VG_WDL_DIR="/data/$USER/test_vg_wdl_run/wdl_tools"
WORKFLOW_INPUT_DIR="/data/$USER/test_vg_wdl_run/tiny_workflow_inputs"
COHORT_WORKFLOW_DIR="/data/$USER/test_vg_wdl_run/${PROBAND_SAMPLE_NAME}_cohort_workdir"

${VG_WDL_DIR}/vg_wdl/scripts/setup_pedigree_calling_script.part_5.sh -s 'HG002' -m ${MATERNAL_SAMPLE_NAME} -f ${PATERNAL_SAMPLE_NAME} -w ${COHORT_WORKFLOW_DIR} -g ${WORKFLOW_INPUT_DIR} -v ${VG_WDL_DIR} -t true

```
Run the cohort genotyping workflow
```
cd /data/${USER}/vg_wdl_testrun/${PROBAND_SAMPLE_NAME}_cohort_workdir
sbatch --cpus-per-task=2 --mem=10g --gres=lscratch:50 --time=10:00:00 ${PROBAND_SAMPLE_NAME}_cohort_2nd_iter_pedigree_call.part_5.sh
```


## Cohort Whole Genome Workflow Instructions
#### Input Read Setup Instructions
Setup the cohort working directory and collect input reads for the cohort (this should take a few minutes). Only need to change `COHORT_NAME` from this template. The `COHORT_NAME` should be the sample name of the proband in a UDP cohort.
```
COHORT_NAME="UDP****"
VG_WDL_DIR="/data/$USER/test_vg_wdl_run/wdl_tools"
COHORT_WORKFLOW_DIR="/data/$USER/test_vg_wdl_run/${COHORT_NAME}_cohort_workdir"
${VG_WDL_DIR}/vg_wdl/scripts/setup_input_reads.sh -i ${COHORT_NAME} -w ${COHORT_WORKFLOW_DIR}
```

#### Step 1: Maternal-Paternal-Proband VG Mapping

CD into cohort work directory and setup input variables.
Only need to change `MATERNAL_SAMPLE_NAME`, `PATERNAL_SAMPLE_NAME` and `PROBAND_SAMPLE_NAME` from this template.
```
MATERNAL_SAMPLE_NAME="UDP_MOM"
PATERNAL_SAMPLE_NAME="UDP_DAD"
PROBAND_SAMPLE_NAME="UDP_CHILD"
VG_WDL_DIR="/data/$USER/test_vg_wdl_run/wdl_tools"
WORKFLOW_INPUT_DIR="/data/$USER/test_vg_wdl_run/workflow_inputs"
COHORT_WORKFLOW_DIR="/data/$USER/test_vg_wdl_run/${PROBAND_SAMPLE_NAME}_cohort_workdir"
```
Setup workflow bash script
```
${VG_WDL_DIR}/vg_wdl/scripts/setup_trio_mapping_script.part_1.sh -p ${PROBAND_SAMPLE_NAME} -m ${MATERNAL_SAMPLE_NAME} -f ${PATERNAL_SAMPLE_NAME} -w ${COHORT_WORKFLOW_DIR} -g ${WORKFLOW_INPUT_DIR} -v ${VG_WDL_DIR}
```
Run the trio mapping workflow
```
cd /data/${USER}/vg_wdl_testrun/${PROBAND_SAMPLE_NAME}_cohort_workdir
sbatch --cpus-per-task=6 --mem=100g --gres=lscratch:200 --time=72:00:00 ${PROBAND_SAMPLE_NAME}_cohort_trio_map.part_1.sh
```
#### Step 2: Maternal-Paternal-Proband Genotyping
Setup input variables
```
MATERNAL_SAMPLE_NAME="UDP_MOM"
PATERNAL_SAMPLE_NAME="UDP_DAD"
PROBAND_SAMPLE_NAME="UDP_CHILD"
VG_WDL_DIR="/data/$USER/test_vg_wdl_run/wdl_tools"
WORKFLOW_INPUT_DIR="/data/$USER/test_vg_wdl_run/workflow_inputs"
COHORT_WORKFLOW_DIR="/data/$USER/test_vg_wdl_run/${PROBAND_SAMPLE_NAME}_cohort_workdir"
```
Setup workflow bash script
```
${VG_WDL_DIR}/vg_wdl/scripts/setup_trio_calling_script.part_2.sh -p ${PROBAND_SAMPLE_NAME} -m ${MATERNAL_SAMPLE_NAME} -f ${PATERNAL_SAMPLE_NAME} -w ${COHORT_WORKFLOW_DIR} -g ${WORKFLOW_INPUT_DIR} -v ${VG_WDL_DIR}
```
Run the trio genotyping workflow
```
cd /data/${USER}/vg_wdl_testrun/${PROBAND_SAMPLE_NAME}_cohort_workdir
sbatch --cpus-per-task=6 --mem=100g --gres=lscratch:200 --time=24:00:00 ${PROBAND_SAMPLE_NAME}_cohort_trio_call.part_2.sh
```
#### Step 3: Paternal Graph Construction
For one of the input variables the `PED_FILE` must point to a valid `.ped` file in the form of the `COHORT_ID.ped` or `PROBAND_SAMPLE_ID.ped` naming scheme and must follow the tab-delimited [PED file format](https://whatshap.readthedocs.io/en/latest/guide.html#ped-file-format). The `.ped` file needs to only contain the mother-father-proband trio set of samples. For example the HG002 trio file looks like the following where the proband is `HG002` the father is `HG003` and the mother is `HG004`:
```
#Family ID  Father  Mother  Sex[1=M]    Affected[2=A]
HG002   HG002   HG003   HG004   1   2
HG002   HG003   0   0   1   1
HG002   HG004   0   0   2   1
```
Setup input variables
```
MATERNAL_SAMPLE_NAME="UDP_MOM"
PATERNAL_SAMPLE_NAME="UDP_DAD"
PROBAND_SAMPLE_NAME="UDP_CHILD"
VG_WDL_DIR="/data/$USER/test_vg_wdl_run/wdl_tools"
WORKFLOW_INPUT_DIR="/data/$USER/test_vg_wdl_run/workflow_inputs"
COHORT_WORKFLOW_DIR="/data/$USER/test_vg_wdl_run/${PROBAND_SAMPLE_NAME}_cohort_workdir"
PED_FILE="${COHORT_WORKFLOW_DIR}/${PROBAND_SAMPLE_NAME}.ped"
```
Setup workflow bash script
```
${VG_WDL_DIR}/vg_wdl/scripts/setup_parent_graph_construct_script.part_3.sh -p ${PROBAND_SAMPLE_NAME} -m ${MATERNAL_SAMPLE_NAME} -f ${PATERNAL_SAMPLE_NAME} -c ${PED_FILE} -w ${COHORT_WORKFLOW_DIR} -g ${WORKFLOW_INPUT_DIR} -v ${VG_WDL_DIR}
```
Run the parental graph construction workflow
```
cd ${COHORT_WORKFLOW_DIR}
sbatch --cpus-per-task=6 --mem=50g --gres=lscratch:100 --time=72:00:00 ${PROBAND_SAMPLE_NAME}_cohort_parental_graph_construction.part_3.sh
```
#### Step 4: Sibling VG Mapping against Parental Graph Reference
CD into cohort work directory and setup input variables.
The `-s` flag in the `setup_sibling_mapping_script.part_4.sh` script lists the sample IDs in the sibling list. The proband sample name should be listed first. Example: setup_sibling_mapping_script.part_4.sh -s 'HG002' -s 'SIBLING_1_ID' -s 'SIBLING_2_ID'
```
PROBAND_SAMPLE_NAME="UDP_CHILD"
SIBLING_1_SAMPLE_NAME="UDP_SIB_1"
SIBLING_2_SAMPLE_NAME="UDP_SIB_2"
VG_WDL_DIR="/data/$USER/test_vg_wdl_run/wdl_tools"
WORKFLOW_INPUT_DIR="/data/$USER/test_vg_wdl_run/workflow_inputs"
COHORT_WORKFLOW_DIR="/data/$USER/test_vg_wdl_run/${PROBAND_SAMPLE_NAME}_cohort_workdir"

${VG_WDL_DIR}/vg_wdl/scripts/setup_sibling_mapping_script.part_4.sh -s ${PROBAND_SAMPLE_NAME} -s ${SIBLING_1_SAMPLE_NAME} -s ${SIBLING_2_SAMPLE_NAME} -w ${COHORT_WORKFLOW_DIR} -g ${WORKFLOW_INPUT_DIR} -v ${VG_WDL_DIR}
```
Run the sibling alignment workflow
```
cd /data/${USER}/vg_wdl_testrun/${PROBAND_SAMPLE_NAME}_cohort_workdir
sbatch --cpus-per-task=6 --mem=50g --gres=lscratch:200 --time=72:00:00 ${PROBAND_SAMPLE_NAME}_cohort_2nd_iter_sibling_map.part_4.sh
```
#### Step 5: 2nd Iteration Sibling Genotyping and Cohort Joint Genotyping
CD into cohort work directory and setup input variables.
The `-s` flag in the `setup_pedigree_calling_script.part_5.sh` script lists the sample IDs in the sibling list. The proband sample name should be listed first. Example: setup_pedigree_calling_script.part_5.sh -s 'HG002' -s 'SIBLING_1_ID' -s 'SIBLING_2_ID' ...
```
MATERNAL_SAMPLE_NAME="UDP_MOM"
PATERNAL_SAMPLE_NAME="UDP_DAD"
PROBAND_SAMPLE_NAME="UDP_CHILD"
SIBLING_1_SAMPLE_NAME="UDP_SIB_1"
SIBLING_2_SAMPLE_NAME="UDP_SIB_2"
VG_WDL_DIR="/data/$USER/test_vg_wdl_run/wdl_tools"
WORKFLOW_INPUT_DIR="/data/$USER/test_vg_wdl_run/workflow_inputs"
COHORT_WORKFLOW_DIR="/data/$USER/test_vg_wdl_run/${PROBAND_SAMPLE_NAME}_cohort_workdir"

${VG_WDL_DIR}/vg_wdl/scripts/setup_pedigree_calling_script.part_5.sh -s ${PROBAND_SAMPLE_NAME} -s ${SIBLING_1_SAMPLE_NAME} -s ${SIBLING_2_SAMPLE_NAME} -m ${MATERNAL_SAMPLE_NAME} -f ${PATERNAL_SAMPLE_NAME} -w ${COHORT_WORKFLOW_DIR} -g ${WORKFLOW_INPUT_DIR} -v ${VG_WDL_DIR}

```
Run the cohort genotyping workflow
```
cd /data/${USER}/vg_wdl_testrun/${PROBAND_SAMPLE_NAME}_cohort_workdir
sbatch --cpus-per-task=6 --mem=50g --gres=lscratch:200 --time=72:00:00 ${PROBAND_SAMPLE_NAME}_cohort_2nd_iter_pedigree_call.part_5.sh
```
