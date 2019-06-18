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
COHORT_WORKFLOW_DIR="/data/$USER/test_vg_wdl_run/${PROBAND_SAMPLE_NAME}_cohort_workdir"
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
Run the trio genotyping workflow
```
cd /data/${USER}/vg_wdl_testrun/${PROBAND_SAMPLE_NAME}_cohort_workdir
sbatch --cpus-per-task=2 --mem=10g --gres=lscratch:50 --time=10:00:00 ${PROBAND_SAMPLE_NAME}_cohort_2nd_iter_pedigree_call.part_5.sh
```


## Cohort Whole Genome Workflow Instructions
#### Input Read Setup Instructions
Setup the cohort working directory. Only need to change `COHORT_NAME` from this template. The `COHORT_NAME` should be the sample name of the proband in a UDP cohort.
```
COHORT_NAME="UDP_COHORT_NAME"
COHORT_WORKFLOW_DIR="/data/${USER}/vg_wdl_testrun/${COHORT_NAME}_cohort_workdir"
READ_DATA_DIR="${COHORT_WORKFLOW_DIR}/input_reads"
mkdir -p ${READ_DATA_DIR} && cd ${READ_DATA_DIR}
```
Collect input reads for the cohort (this should take a few minutes)
```
COHORT_NAMES_LIST=($(ls /data/Udpdata/CMarkello/${COHORT_NAME}/ | grep 'UDP' | uniq))
for SAMPLE_NAME in ${COHORT_NAMES_LIST[@]}
do
  INDIVIDUAL_DATA_DIR="/data/Udpdata/CMarkello/${COHORT_NAME}/${SAMPLE_NAME}"
  PAIR_1_READS=()
  PAIR_2_READS=()
  LANE_NUMS=($(ls ${INDIVIDUAL_DATA_DIR} | awk -F'-' '{print $2}'| awk -F'_' '{print $1"_"$2}' | sort | uniq | xargs))
  for LANE_NUM in ${LANE_NUMS[@]}
  do
    PAIR_1_READS+=(${INDIVIDUAL_DATA_DIR}/"$(ls ${INDIVIDUAL_DATA_DIR} | grep "${LANE_NUM}_1")")
    PAIR_2_READS+=(${INDIVIDUAL_DATA_DIR}/"$(ls ${INDIVIDUAL_DATA_DIR} | grep "${LANE_NUM}_2")")
  done
  cat ${PAIR_1_READS[@]} > ${READ_DATA_DIR}/${SAMPLE_NAME}_read_pair_1.fq.gz
  cat ${PAIR_2_READS[@]} > ${READ_DATA_DIR}/${SAMPLE_NAME}_read_pair_2.fq.gz
done
```
#### Step 1: Maternal-Paternal-Proband VG Mapping

CD into cohort work directory and setup input variables.
Only need to change `MATERNAL_SAMPLE_NAME`, `PATERNAL_SAMPLE_NAME` and `PROBAND_SAMPLE_NAME` from this template.
```
MATERNAL_SAMPLE_NAME="UDP_MOM"
PATERNAL_SAMPLE_NAME="UDP_DAD"
PROBAND_SAMPLE_NAME="UDP_CHILD"
VG_WDL_WORKFLOW_DIR="/data/${USER}/vg_wdl/workflows"
WORKFLOW_INPUT_DIR="/data/${USER}/workflow_inputs"
COHORT_WORKFLOW_DIR="/data/${USER}/vg_wdl_testrun/${PROBAND_SAMPLE_NAME}_cohort_workdir"
READ_DATA_DIR="${COHORT_WORKFLOW_DIR}/input_reads"
```
Setup workflow bash script
```
cd ${COHORT_WORKFLOW_DIR}
rm -f ${PROBAND_SAMPLE_NAME}_cohort_trio_map.part_1.sh
echo '#!/bin/bash' >> ${PROBAND_SAMPLE_NAME}_cohort_trio_map.part_1.sh
echo "module load cromwell/40 python/3.6" >> ${PROBAND_SAMPLE_NAME}_cohort_trio_map.part_1.sh
echo "source /data/${USER}/vg_wdl_testrun/miniwdl_venv/bin/activate" >> ${PROBAND_SAMPLE_NAME}_cohort_trio_map.part_1.sh
echo "cd ${COHORT_WORKFLOW_DIR}" >> ${PROBAND_SAMPLE_NAME}_cohort_trio_map.part_1.sh
echo "miniwdl cromwell ${VG_WDL_WORKFLOW_DIR}/vg_trio_multi_map.wdl \
    MATERNAL_INPUT_READ_FILE_1='${READ_DATA_DIR}/${MATERNAL_SAMPLE_NAME}_read_pair_1.fq.gz' \
    MATERNAL_INPUT_READ_FILE_2='${READ_DATA_DIR}/${MATERNAL_SAMPLE_NAME}_read_pair_2.fq.gz' \
    PATERNAL_INPUT_READ_FILE_1='${READ_DATA_DIR}/${PATERNAL_SAMPLE_NAME}_read_pair_1.fq.gz' \
    PATERNAL_INPUT_READ_FILE_2='${READ_DATA_DIR}/${PATERNAL_SAMPLE_NAME}_read_pair_2.fq.gz' \
    PROBAND_INPUT_READ_FILE_1='${READ_DATA_DIR}/${PROBAND_SAMPLE_NAME}_read_pair_1.fq.gz' \
    PROBAND_INPUT_READ_FILE_2='${READ_DATA_DIR}/${PROBAND_SAMPLE_NAME}_read_pair_2.fq.gz' \
    SAMPLE_NAME_MATERNAL='${MATERNAL_SAMPLE_NAME}' \
    SAMPLE_NAME_PATERNAL='${PATERNAL_SAMPLE_NAME}' \
    SAMPLE_NAME_PROBAND='${PROBAND_SAMPLE_NAME}' \
    READS_PER_CHUNK=10000000 \
    PATH_LIST_FILE='${WORKFLOW_INPUT_DIR}/path_list_whole_genome.txt' \
    XG_FILE='${WORKFLOW_INPUT_DIR}/snp1kg_maf0.01_decoys.xg' \
    GCSA_FILE='${WORKFLOW_INPUT_DIR}/snp1kg_maf0.01_decoys.gcsa' \
    GCSA_LCP_FILE='${WORKFLOW_INPUT_DIR}/snp1kg_maf0.01_decoys.gcsa.lcp' \
    REF_FILE='${WORKFLOW_INPUT_DIR}/hs37d5.fa' \
    REF_INDEX_FILE='${WORKFLOW_INPUT_DIR}/hs37d5.fa.fai' \
    REF_DICT_FILE='${WORKFLOW_INPUT_DIR}/hs37d5.dict' \
    VG_CONTAINER='quay.io/vgteam/vg:v1.16.0' \
    SPLIT_READ_CORES=16 \
    SPLIT_READ_DISK=100 \
    MAP_CORES=32 \
    MAP_DISK=100 \
    MAP_MEM=100 \
    -c ${VG_WDL_WORKFLOW_DIR}/custom_biowulf_cromwell_singularity.conf \
    -d ${PROBAND_SAMPLE_NAME}_cohort_trio_map.final_outputs" >> ${PROBAND_SAMPLE_NAME}_cohort_trio_map.part_1.sh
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
VG_WDL_WORKFLOW_DIR="/data/${USER}/vg_wdl/workflows"
WORKFLOW_INPUT_DIR="/data/${USER}/workflow_inputs"
COHORT_WORKFLOW_DIR="/data/${USER}/vg_wdl_testrun/${PROBAND_SAMPLE_NAME}_cohort_workdir"
READ_DATA_DIR="${COHORT_WORKFLOW_DIR}/input_reads"
MATERNAL_BAM_PATH=($(find ${COHORT_WORKFLOW_DIR}/${PROBAND_SAMPLE_NAME}_cohort_trio_map.final_outputs/outputs -name ${MATERNAL_SAMPLE_NAME}_merged.indel_realigned.bam))
MATERNAL_BAM_BAI_PATH=($(find ${COHORT_WORKFLOW_DIR}/${PROBAND_SAMPLE_NAME}_cohort_trio_map.final_outputs/outputs -name ${MATERNAL_SAMPLE_NAME}_merged.indel_realigned.bam.bai))
PATERNAL_BAM_PATH=($(find ${COHORT_WORKFLOW_DIR}/${PROBAND_SAMPLE_NAME}_cohort_trio_map.final_outputs/outputs -name ${PATERNAL_SAMPLE_NAME}_merged.indel_realigned.bam))
PATERNAL_BAM_BAI_PATH=($(find ${COHORT_WORKFLOW_DIR}/${PROBAND_SAMPLE_NAME}_cohort_trio_map.final_outputs/outputs -name ${PATERNAL_SAMPLE_NAME}_merged.indel_realigned.bam.bai))
PROBAND_BAM_PATH=($(find ${COHORT_WORKFLOW_DIR}/${PROBAND_SAMPLE_NAME}_cohort_trio_map.final_outputs/outputs -name ${PROBAND_SAMPLE_NAME}_merged.indel_realigned.bam))
PROBAND_BAM_BAI_PATH=($(find ${COHORT_WORKFLOW_DIR}/${PROBAND_SAMPLE_NAME}_cohort_trio_map.final_outputs/outputs -name ${PROBAND_SAMPLE_NAME}_merged.indel_realigned.bam.bai))
```
Setup workflow bash script
```
cd ${COHORT_WORKFLOW_DIR}
rm -f ${PROBAND_SAMPLE_NAME}_cohort_trio_call.part_2.sh
echo '#!/bin/bash' >> ${PROBAND_SAMPLE_NAME}_cohort_trio_call.part_2.sh
echo "module load cromwell/40 python/3.6" >> ${PROBAND_SAMPLE_NAME}_cohort_trio_call.part_2.sh
echo "source /data/${USER}/vg_wdl_testrun/miniwdl_venv/bin/activate" >> ${PROBAND_SAMPLE_NAME}_cohort_trio_call.part_2.sh
echo "cd ${COHORT_WORKFLOW_DIR}" >> ${PROBAND_SAMPLE_NAME}_cohort_trio_call.part_2.sh
echo "miniwdl cromwell ${VG_WDL_WORKFLOW_DIR}/vg_trio_multi_call.wdl \
    MATERNAL_INPUT_BAM_FILE='${MATERNAL_BAM_PATH}' \
    MATERNAL_INPUT_BAM_FILE_INDEX='${MATERNAL_BAM_BAI_PATH}' \
    PATERNAL_INPUT_BAM_FILE='${PATERNAL_BAM_PATH}' \
    PATERNAL_INPUT_BAM_FILE_INDEX='${PATERNAL_BAM_BAI_PATH}' \
    PROBAND_INPUT_BAM_FILE='${PROBAND_BAM_PATH}' \
    PROBAND_INPUT_BAM_FILE_INDEX='${PROBAND_BAM_BAI_PATH}' \
    SAMPLE_NAME_MATERNAL='${MATERNAL_SAMPLE_NAME}' \
    SAMPLE_NAME_PATERNAL='${PATERNAL_SAMPLE_NAME}' \
    SAMPLE_NAME_PROBAND='${PROBAND_SAMPLE_NAME}' \
    PATH_LIST_FILE='${WORKFLOW_INPUT_DIR}/path_list_whole_genome.txt' \
    XG_FILE='${WORKFLOW_INPUT_DIR}/snp1kg_maf0.01_decoys.xg' \
    REF_FILE='${WORKFLOW_INPUT_DIR}/hs37d5.fa' \
    REF_INDEX_FILE='${WORKFLOW_INPUT_DIR}/hs37d5.fa.fai' \
    REF_DICT_FILE='${WORKFLOW_INPUT_DIR}/hs37d5.dict' \
    VG_CONTAINER='quay.io/vgteam/vg:v1.16.0' \
    SNPEFF_DATABASE='${WORKFLOW_INPUT_DIR}/snpEff_v4_3_GRCh37.75.zip' \
    DRAGEN_REF_INDEX_NAME='hs37d5_v7' \
    UDPBINFO_PATH='Udpbinfo' \
    HELIX_USERNAME='${USER}' \
    DRAGEN_MODE='true' \
    -c ${VG_WDL_WORKFLOW_DIR}/custom_biowulf_cromwell_singularity.conf \
    -d ${PROBAND_SAMPLE_NAME}_cohort_trio_call.final_outputs" >> ${PROBAND_SAMPLE_NAME}_cohort_trio_call.part_2.sh
```
Run the trio genotyping workflow
```
cd /data/${USER}/vg_wdl_testrun/${PROBAND_SAMPLE_NAME}_cohort_workdir
sbatch --cpus-per-task=6 --mem=100g --gres=lscratch:200 --time=24:00:00 ${PROBAND_SAMPLE_NAME}_cohort_trio_call.part_2.sh
```