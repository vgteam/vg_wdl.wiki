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
git clone https://github.com/vgteam/vg_wdl.git
mkdir -p vg_wdl_testrun && cd vg_wdl_testrun
```

Download and set up miniwdl virtual environment to run vg_wdl workflows:
```
git clone https://github.com/cmarkello/miniwdl.git
virtualenv miniwdl_venv
source miniwdl_venv/bin/activate
pip3 install ./miniwdl
deactivate
exit
```
#### Download graph reference indices and misc workflow inputs
Create workflow inputs directory and download files
```
mkdir -p /data/$USER/workflow_inputs
wget https://storage.googleapis.com/cmarkell-vg-wdl-dev/path_list_whole_genome.txt -O /data/$USER/workflow_inputs/path_list_whole_genome.txt
wget https://storage.googleapis.com/cmarkell-vg-wdl-dev/vg_t289_graph_references/snp1kg_maf0.01_decoys_wgs_t289.xg -O /data/$USER/workflow_inputs/snp1kg_maf0.01_decoys.xg
wget https://storage.googleapis.com/cmarkell-vg-wdl-dev/vg_t289_graph_references/snp1kg_maf0.01_decoys_wgs_t289.gcsa -O /data/$USER/workflow_inputs/snp1kg_maf0.01_decoys.gcsa
wget https://storage.googleapis.com/cmarkell-vg-wdl-dev/vg_t289_graph_references/snp1kg_maf0.01_decoys_wgs_t289.gcsa.lcp -O /data/$USER/workflow_inputs/snp1kg_maf0.01_decoys.gcsa.lcp
wget https://storage.googleapis.com/cmarkell-vg-wdl-dev/hs37d5.fa -O /data/$USER/workflow_inputs/hs37d5.fa
wget https://storage.googleapis.com/cmarkell-vg-wdl-dev/hs37d5.fa.fai -O /data/$USER/workflow_inputs/hs37d5.fa.fai
wget https://storage.googleapis.com/cmarkell-vg-wdl-dev/hs37d5.dict -O /data/$USER/workflow_inputs/hs37d5.dict
wget https://storage.googleapis.com/cmarkell-vg-wdl-dev/snpEff_v4_3_GRCh37.75.zip -O /data/$USER/workflow_inputs/snpEff_v4_3_GRCh37.75.zip
```
## Tiny HG002 Example
Create small workflow inputs directory and download files
```
mkdir -p /data/$USER/tiny_workflow_inputs
wget https://storage.googleapis.com/cmarkell-vg-wdl-dev/path_list_21.txt -O /data/$USER/tiny_workflow_inputs/path_list_21.txt
wget https://storage.googleapis.com/cmarkell-vg-wdl-dev/vg_t289_graph_references/snp1kg_maf0.01_chr21_t289.xg -O /data/$USER/tiny_workflow_inputs/snp1kg_maf0.01_chr21.xg
wget https://storage.googleapis.com/cmarkell-vg-wdl-dev/vg_t289_graph_references/snp1kg_maf0.01_chr21_t289.gcsa -O /data/$USER/tiny_workflow_inputs/snp1kg_maf0.01_chr21.gcsa
wget https://storage.googleapis.com/cmarkell-vg-wdl-dev/vg_t289_graph_references/snp1kg_maf0.01_chr21_t289.gcsa.lcp -O /data/$USER/tiny_workflow_inputs/snp1kg_maf0.01_chr21.gcsa.lcp
wget https://storage.googleapis.com/cmarkell-vg-wdl-dev/hs37d5.fa -O /data/$USER/tiny_workflow_inputs/hs37d5.fa
wget https://storage.googleapis.com/cmarkell-vg-wdl-dev/hs37d5.fa.fai -O /data/$USER/tiny_workflow_inputs/hs37d5.fa.fai
wget https://storage.googleapis.com/cmarkell-vg-wdl-dev/hs37d5.dict -O /data/$USER/tiny_workflow_inputs/hs37d5.dict
wget https://storage.googleapis.com/cmarkell-vg-wdl-dev/snpEff_v4_3_GRCh37.75.zip -O /data/$USER/tiny_workflow_inputs/snpEff_v4_3_GRCh37.75.zip
wget https://storage.googleapis.com/cmarkell-vg-wdl-dev/hs37d5.fa.gz -O /data/$USER/tiny_workflow_inputs/hs37d5.fa.gz
wget https://storage.googleapis.com/cmarkell-vg-wdl-dev/HG002.ped -O /data/$USER/tiny_workflow_inputs/HG002.ped
wget https://storage.googleapis.com/cmarkell-vg-wdl-dev/genetic_map_GRCh37.tar -O /data/$USER/tiny_workflow_inputs/genetic_map_GRCh37.tar
```
Collect input read data
```
COHORT_NAME="HG002"
READ_DATA_DIR="/data/${USER}/vg_wdl_testrun/${COHORT_NAME}_cohort_workdir/input_reads"
mkdir -p ${READ_DATA_DIR} && cd ${READ_DATA_DIR}
wget https://storage.googleapis.com/cmarkell-vg-wdl-dev/test_input_reads/HG002_chr21_1.tiny.2x250.fastq.gz -O HG002_read_pair_1.fq.gz
wget https://storage.googleapis.com/cmarkell-vg-wdl-dev/test_input_reads/HG002_chr21_2.tiny.2x250.fastq.gz -O HG002_read_pair_2.fq.gz
wget https://storage.googleapis.com/cmarkell-vg-wdl-dev/test_input_reads/HG003_chr21_1.tiny.2x250.fastq.gz -O HG003_read_pair_1.fq.gz
wget https://storage.googleapis.com/cmarkell-vg-wdl-dev/test_input_reads/HG003_chr21_2.tiny.2x250.fastq.gz -O HG003_read_pair_2.fq.gz
wget https://storage.googleapis.com/cmarkell-vg-wdl-dev/test_input_reads/HG004_chr21_1.tiny.2x250.fastq.gz -O HG004_read_pair_1.fq.gz
wget https://storage.googleapis.com/cmarkell-vg-wdl-dev/test_input_reads/HG004_chr21_2.tiny.2x250.fastq.gz -O HG004_read_pair_2.fq.gz
```
#### Step 1: Maternal-Paternal-Proband VG Mapping
CD into cohort work directory and setup input variables.
Only need to change `MATERNAL_SAMPLE_NAME`, `PATERNAL_SAMPLE_NAME` and `PROBAND_SAMPLE_NAME` from this template.
```
MATERNAL_SAMPLE_NAME="HG004"
PATERNAL_SAMPLE_NAME="HG003"
PROBAND_SAMPLE_NAME="HG002"
VG_WDL_WORKFLOW_DIR="/data/${USER}/vg_wdl/workflows"
WORKFLOW_INPUT_DIR="/data/${USER}/tiny_workflow_inputs"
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
    READS_PER_CHUNK=500 \
    PATH_LIST_FILE='${WORKFLOW_INPUT_DIR}/path_list_21.txt' \
    XG_FILE='${WORKFLOW_INPUT_DIR}/snp1kg_maf0.01_chr21.xg' \
    GCSA_FILE='${WORKFLOW_INPUT_DIR}/snp1kg_maf0.01_chr21.gcsa' \
    GCSA_LCP_FILE='${WORKFLOW_INPUT_DIR}/snp1kg_maf0.01_chr21.gcsa.lcp' \
    REF_FILE='${WORKFLOW_INPUT_DIR}/hs37d5.fa' \
    REF_INDEX_FILE='${WORKFLOW_INPUT_DIR}/hs37d5.fa.fai' \
    REF_DICT_FILE='${WORKFLOW_INPUT_DIR}/hs37d5.dict' \
    VG_CONTAINER='quay.io/vgteam/vg:v1.16.0' \
    SPLIT_READ_CORES=2 \
    SPLIT_READ_DISK=10 \
    MAP_CORES=4 \
    MAP_DISK=10 \
    MAP_MEM=10 \
    -c ${VG_WDL_WORKFLOW_DIR}/custom_biowulf_cromwell_singularity.conf \
    -d ${PROBAND_SAMPLE_NAME}_cohort_trio_map.final_outputs" >> ${PROBAND_SAMPLE_NAME}_cohort_trio_map.part_1.sh
```
Run the trio mapping workflow
```
cd /data/${USER}/vg_wdl_testrun/${PROBAND_SAMPLE_NAME}_cohort_workdir
sbatch --cpus-per-task=6 --mem=100g --gres=lscratch:200 --time=72:00:00 ${PROBAND_SAMPLE_NAME}_cohort_trio_map.part_1.sh
```
#### Step 2: Maternal-Paternal-Proband Genotyping
Setup workflow bash script
```
cd ${COHORT_WORKFLOW_DIR}
rm -f ${PROBAND_SAMPLE_NAME}_cohort_trio_call.part_2.sh
echo '#!/bin/bash' >> ${PROBAND_SAMPLE_NAME}_cohort_trio_call.part_2.sh
echo "module load cromwell/40 python/3.6" >> ${PROBAND_SAMPLE_NAME}_cohort_trio_call.part_2.sh
echo "source /data/${USER}/vg_wdl_testrun/miniwdl_venv/bin/activate" >> ${PROBAND_SAMPLE_NAME}_cohort_trio_call.part_2.sh
echo "cd ${COHORT_WORKFLOW_DIR}" >> ${PROBAND_SAMPLE_NAME}_cohort_trio_call.part_2.sh
echo "miniwdl cromwell ${VG_WDL_WORKFLOW_DIR}/vg_trio_multi_call.wdl \
    MATERNAL_INPUT_BAM_FILE='${COHORT_WORKFLOW_DIR}/${PROBAND_SAMPLE_NAME}_cohort_trio_map.final_outputs/outputs/vgTrioPipeline.output_maternal_bam/${MATERNAL_SAMPLE_NAME}_merged.indel_realigned.bam' \
    MATERNAL_INPUT_BAM_FILE_INDEX='${COHORT_WORKFLOW_DIR}/${PROBAND_SAMPLE_NAME}_cohort_trio_map.final_outputs/outputs/vgTrioPipeline.output_maternal_bam_index/${MATERNAL_SAMPLE_NAME}_merged.indel_realigned.bam.bai' \
    PATERNAL_INPUT_BAM_FILE='${COHORT_WORKFLOW_DIR}/${PROBAND_SAMPLE_NAME}_cohort_trio_map.final_outputs/outputs/vgTrioPipeline.output_paternal_bam/${PATERNAL_SAMPLE_NAME}_merged.indel_realigned.bam' \
    PATERNAL_INPUT_BAM_FILE_INDEX='${COHORT_WORKFLOW_DIR}/${PROBAND_SAMPLE_NAME}_cohort_trio_map.final_outputs/outputs/vgTrioPipeline.output_paternal_bam_index/${PATERNAL_SAMPLE_NAME}_merged.indel_realigned.bam.bai' \
    PROBAND_INPUT_BAM_FILE='${COHORT_WORKFLOW_DIR}/${PROBAND_SAMPLE_NAME}_cohort_trio_map.final_outputs/outputs/vgTrioPipeline.output_proband_bam/${PROBAND_SAMPLE_NAME}_merged.indel_realigned.bam' \
    PROBAND_INPUT_BAM_FILE_INDEX='${COHORT_WORKFLOW_DIR}/${PROBAND_SAMPLE_NAME}_cohort_trio_map.final_outputs/outputs/vgTrioPipeline.output_proband_bam_index/${PROBAND_SAMPLE_NAME}_merged.indel_realigned.bam.bai' \
    SAMPLE_NAME_MATERNAL='${MATERNAL_SAMPLE_NAME}' \
    SAMPLE_NAME_PATERNAL='${PATERNAL_SAMPLE_NAME}' \
    SAMPLE_NAME_PROBAND='${PROBAND_SAMPLE_NAME}' \
    PATH_LIST_FILE='${WORKFLOW_INPUT_DIR}/path_list_21.txt' \
    XG_FILE='${WORKFLOW_INPUT_DIR}/snp1kg_maf0.01_chr21.xg' \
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
#### Step 3: Paternal Graph Construction
Setup workflow bash script
```
cd ${COHORT_WORKFLOW_DIR}
rm -f ${PROBAND_SAMPLE_NAME}_cohort_parental_graph_construction.part_3.sh
echo '#!/bin/bash' >> ${PROBAND_SAMPLE_NAME}_cohort_parental_graph_construction.part_3.sh
echo "module load cromwell/40 python/3.6" >> ${PROBAND_SAMPLE_NAME}_cohort_parental_graph_construction.part_3.sh
echo "source /data/${USER}/vg_wdl_testrun/miniwdl_venv/bin/activate" >> ${PROBAND_SAMPLE_NAME}_cohort_parental_graph_construction.part_3.sh
echo "cd ${COHORT_WORKFLOW_DIR}" >> ${PROBAND_SAMPLE_NAME}_cohort_parental_graph_construction.part_3.sh
echo "miniwdl cromwell ${VG_WDL_WORKFLOW_DIR}/vg_trio_parental_graph_construction.wdl \
    COHORT_JOINT_VCF='${COHORT_WORKFLOW_DIR}/${PROBAND_SAMPLE_NAME}_cohort_trio_call.final_outputs/outputs/vgTrioPipeline.output_cohort_vcf/cohort_joint_genotyped_${PROBAND_SAMPLE_NAME}.vcf.gz' \
    COHORT_JOINT_VCF_INDEX='${COHORT_WORKFLOW_DIR}/${PROBAND_SAMPLE_NAME}_cohort_trio_call.final_outputs/outputs/vgTrioPipeline.output_cohort_vcf_index/cohort_joint_genotyped_${PROBAND_SAMPLE_NAME}.vcf.gz.tbi' \
    MATERNAL_INPUT_BAM_FILE='${COHORT_WORKFLOW_DIR}/${PROBAND_SAMPLE_NAME}_cohort_trio_map.final_outputs/outputs/vgTrioPipeline.output_maternal_bam/${MATERNAL_SAMPLE_NAME}_merged.indel_realigned.bam' \
    MATERNAL_INPUT_BAM_FILE_INDEX='${COHORT_WORKFLOW_DIR}/${PROBAND_SAMPLE_NAME}_cohort_trio_map.final_outputs/outputs/vgTrioPipeline.output_maternal_bam_index/${MATERNAL_SAMPLE_NAME}_merged.indel_realigned.bam.bai' \
    PATERNAL_INPUT_BAM_FILE='${COHORT_WORKFLOW_DIR}/${PROBAND_SAMPLE_NAME}_cohort_trio_map.final_outputs/outputs/vgTrioPipeline.output_paternal_bam/${PATERNAL_SAMPLE_NAME}_merged.indel_realigned.bam' \
    PATERNAL_INPUT_BAM_FILE_INDEX='${COHORT_WORKFLOW_DIR}/${PROBAND_SAMPLE_NAME}_cohort_trio_map.final_outputs/outputs/vgTrioPipeline.output_paternal_bam_index/${PATERNAL_SAMPLE_NAME}_merged.indel_realigned.bam.bai' \
    PROBAND_INPUT_BAM_FILE='${COHORT_WORKFLOW_DIR}/${PROBAND_SAMPLE_NAME}_cohort_trio_map.final_outputs/outputs/vgTrioPipeline.output_proband_bam/${PROBAND_SAMPLE_NAME}_merged.indel_realigned.bam' \
    PROBAND_INPUT_BAM_FILE_INDEX='${COHORT_WORKFLOW_DIR}/${PROBAND_SAMPLE_NAME}_cohort_trio_map.final_outputs/outputs/vgTrioPipeline.output_proband_bam_index/${PROBAND_SAMPLE_NAME}_merged.indel_realigned.bam.bai' \
    SAMPLE_NAME_MATERNAL='${MATERNAL_SAMPLE_NAME}' \
    SAMPLE_NAME_PATERNAL='${PATERNAL_SAMPLE_NAME}' \
    SAMPLE_NAME_PROBAND='${PROBAND_SAMPLE_NAME}' \
    REF_FILE='${WORKFLOW_INPUT_DIR}/hs37d5.fa' \
    REF_INDEX_FILE='${WORKFLOW_INPUT_DIR}/hs37d5.fa.fai' \
    REF_DICT_FILE='${WORKFLOW_INPUT_DIR}/hs37d5.dict' \
    VG_CONTAINER='quay.io/vgteam/vg:v1.16.0' \
    CONTIGS='21' \
    REF_FASTA_GZ='${WORKFLOW_INPUT_DIR}/hs37d5.fa.gz' \
    PED_FILE='${WORKFLOW_INPUT_DIR}/HG002.ped' \
    GEN_MAP_FILES='${WORKFLOW_INPUT_DIR}/genetic_map_GRCh37.tar' \
    GRAPH_NAME='${PROBAND_SAMPLE_NAME}_parental_graph_chr21' \
    USE_HAPLOTYPES='true' \
    MAKE_SNARLS='true' \
    USE_DECOYS='false' \
    -c ${VG_WDL_WORKFLOW_DIR}/custom_biowulf_cromwell_singularity.conf \
    -d ${PROBAND_SAMPLE_NAME}_cohort_parental_graph_construction.final_outputs" >> ${PROBAND_SAMPLE_NAME}_cohort_parental_graph_construction.part_3.sh
```
Run the parental graph construction workflow
```
cd /data/${USER}/vg_wdl_testrun/${PROBAND_SAMPLE_NAME}_cohort_workdir
sbatch --cpus-per-task=6 --mem=100g --gres=lscratch:200 --time=24:00:00 ${PROBAND_SAMPLE_NAME}_cohort_parental_graph_construction.part_3.sh
```
#### Step 4: Sibling VG Mapping against Parental Graph Reference
CD into cohort work directory and setup input variables.
Only need to change the `SIBLING_SAMPLE_NAMES` bash list variable from this template. The proband sample name should be listed first.
```
SIBLING_SAMPLE_NAMES=('HG002')
PROBAND_SAMPLE_NAME="${SIBLING_SAMPLE_NAMES[0]}"
VG_WDL_WORKFLOW_DIR="/data/${USER}/vg_wdl/workflows"
WORKFLOW_INPUT_DIR="/data/${USER}/tiny_workflow_inputs"
COHORT_WORKFLOW_DIR="/data/${USER}/vg_wdl_testrun/${PROBAND_SAMPLE_NAME}_cohort_workdir"
READ_DATA_DIR="${COHORT_WORKFLOW_DIR}/input_reads"
SIB_READ_PAIR_1_LIST=""
SIB_READ_PAIR_2_LIST=""
SIB_ID_LIST=""
for SIBLING_ID in ${SIBLING_SAMPLE_NAMES[@]}
do
  SIB_READ_PAIR_1_LIST+="SIBLING_INPUT_READ_FILE_1_LIST='${READ_DATA_DIR}/${SIBLING_ID}_read_pair_1.fq.gz' "
  SIB_READ_PAIR_2_LIST+="SIBLING_INPUT_READ_FILE_2_LIST='${READ_DATA_DIR}/${SIBLING_ID}_read_pair_2.fq.gz' "
  SIB_ID_LIST+="SAMPLE_NAME_SIBLING_LIST='${SIBLING_ID}' "
done
XG_FILE_PATH=($(find ${COHORT_WORKFLOW_DIR}/${PROBAND_SAMPLE_NAME}_cohort_parental_graph_construction.final_outputs/outputs -regex .*.xg))
GCSA_FILE_PATH=($(find ${COHORT_WORKFLOW_DIR}/${PROBAND_SAMPLE_NAME}_cohort_parental_graph_construction.final_outputs/outputs -regex .*.gcsa))
GCSA_LCP_FILE_PATH=($(find ${COHORT_WORKFLOW_DIR}/${PROBAND_SAMPLE_NAME}_cohort_parental_graph_construction.final_outputs/outputs -regex .*.gcsa.lcp))
GBWT_FILE_PATH=($(find ${COHORT_WORKFLOW_DIR}/${PROBAND_SAMPLE_NAME}_cohort_parental_graph_construction.final_outputs/outputs -regex .*.gbwt))
SNARLS_FILE_PATH=($(find ${COHORT_WORKFLOW_DIR}/${PROBAND_SAMPLE_NAME}_cohort_parental_graph_construction.final_outputs/outputs -regex .*.snarls))
```
Setup workflow bash script
```
cd ${COHORT_WORKFLOW_DIR}
rm -f ${PROBAND_SAMPLE_NAME}_cohort_2nd_iter_sibling_map.part_4.sh
echo '#!/bin/bash' >> ${PROBAND_SAMPLE_NAME}_cohort_2nd_iter_sibling_map.part_4.sh
echo "module load cromwell/40 python/3.6" >> ${PROBAND_SAMPLE_NAME}_cohort_2nd_iter_sibling_map.part_4.sh
echo "source /data/${USER}/vg_wdl_testrun/miniwdl_venv/bin/activate" >> ${PROBAND_SAMPLE_NAME}_cohort_2nd_iter_sibling_map.part_4.sh
echo "cd ${COHORT_WORKFLOW_DIR}" >> ${PROBAND_SAMPLE_NAME}_cohort_2nd_iter_sibling_map.part_4.sh
echo "miniwdl cromwell ${VG_WDL_WORKFLOW_DIR}/vg_2nd_iter_siblings_multi_map.wdl \
    ${SIB_READ_PAIR_1_LIST} \
    ${SIB_READ_PAIR_2_LIST} \
    ${SIB_ID_LIST} \
    READS_PER_CHUNK=10000 \
    PATH_LIST_FILE='${WORKFLOW_INPUT_DIR}/path_list_21.txt' \
    XG_FILE='${XG_FILE_PATH}' \
    GCSA_FILE='${GCSA_FILE_PATH}' \
    GCSA_LCP_FILE='${GCSA_LCP_FILE_PATH}' \
    GBWT_FILE='${GBWT_FILE_PATH}' \
    SNARLS_FILE='${SNARLS_FILE_PATH}' \
    REF_FILE='${WORKFLOW_INPUT_DIR}/hs37d5.fa' \
    REF_INDEX_FILE='${WORKFLOW_INPUT_DIR}/hs37d5.fa.fai' \
    REF_DICT_FILE='${WORKFLOW_INPUT_DIR}/hs37d5.dict' \
    VG_CONTAINER='quay.io/vgteam/vg:v1.16.0' \
    SPLIT_READ_CORES=2 \
    SPLIT_READ_DISK=10 \
    MAP_CORES=4 \
    MAP_DISK=10 \
    MAP_MEM=10 \
    -c ${VG_WDL_WORKFLOW_DIR}/custom_biowulf_cromwell_singularity.conf \
    -d ${PROBAND_SAMPLE_NAME}_cohort_2nd_iter_sibling_map.final_outputs" >> ${PROBAND_SAMPLE_NAME}_cohort_2nd_iter_sibling_map.part_4.sh
```
Run the sibling mapping workflow
```
cd /data/${USER}/vg_wdl_testrun/${PROBAND_SAMPLE_NAME}_cohort_workdir
sbatch --cpus-per-task=6 --mem=100g --gres=lscratch:200 --time=72:00:00 ${PROBAND_SAMPLE_NAME}_cohort_2nd_iter_sibling_map.part_4.sh
```
#### Step 5: 2nd Iteration Sibling Genotyping and Cohort Joint Genotyping
CD into cohort work directory and setup input variables.
Only need to change the `SIBLING_SAMPLE_NAMES` bash list variable from this template. The proband sample name should be listed first.
```
MATERNAL_SAMPLE_NAME="HG004"
PATERNAL_SAMPLE_NAME="HG003"
SIBLING_SAMPLE_NAMES=('HG002')
PROBAND_SAMPLE_NAME="${SIBLING_SAMPLE_NAMES[0]}"
VG_WDL_WORKFLOW_DIR="/data/${USER}/vg_wdl/workflows"
WORKFLOW_INPUT_DIR="/data/${USER}/tiny_workflow_inputs"
COHORT_WORKFLOW_DIR="/data/${USER}/vg_wdl_testrun/${PROBAND_SAMPLE_NAME}_cohort_workdir"
SIB_BAM_FILE_PARAMS=""
SIB_BAM_FILE_INDEX_PARAMS=""
SIB_ID_LIST=""
for SIBLING_ID in ${SIBLING_SAMPLE_NAMES[@]}
do
  SIB_BAM_FILE_PATH=($(find ${COHORT_WORKFLOW_DIR}/${PROBAND_SAMPLE_NAME}_cohort_2nd_iter_sibling_map.final_outputs/outputs -name ${SIBLING_ID}_merged.indel_realigned.bam))
  SIB_BAM_FILE_INDEX_PATH=($(find ${COHORT_WORKFLOW_DIR}/${PROBAND_SAMPLE_NAME}_cohort_2nd_iter_sibling_map.final_outputs/outputs -name ${SIBLING_ID}_merged.indel_realigned.bam.bai))
  SIB_BAM_FILE_PARAMS+="SIBLING_BAM_FILE_LIST='${SIB_BAM_FILE_PATH}' "
  SIB_BAM_FILE_INDEX_PARAMS+="SIBLING_BAM_FILE_INDEX_LIST='${SIB_BAM_FILE_INDEX_PATH}' "
  SIB_ID_LIST+="SAMPLE_NAME_SIBLING_LIST='${SIBLING_ID}' "
done
MATERNAL_GVCF_PATH=($(find ${COHORT_WORKFLOW_DIR}/${PROBAND_SAMPLE_NAME}_cohort_trio_call.final_outputs/outputs -name ${MATERNAL_SAMPLE_NAME}_dragen_genotyped.gvcf.gz))
PATERNAL_GVCF_PATH=($(find ${COHORT_WORKFLOW_DIR}/${PROBAND_SAMPLE_NAME}_cohort_trio_call.final_outputs/outputs -name ${PATERNAL_SAMPLE_NAME}_dragen_genotyped.gvcf.gz))
XG_FILE_PATH=($(find ${COHORT_WORKFLOW_DIR}/${PROBAND_SAMPLE_NAME}_cohort_parental_graph_construction.final_outputs -regex .*.xg))
```
Setup workflow bash script
```
cd ${COHORT_WORKFLOW_DIR}
rm -f ${PROBAND_SAMPLE_NAME}_cohort_2nd_iter_pedigree_call.part_5.sh
echo '#!/bin/bash' >> ${PROBAND_SAMPLE_NAME}_cohort_2nd_iter_pedigree_call.part_5.sh
echo "module load cromwell/40 python/3.6" >> ${PROBAND_SAMPLE_NAME}_cohort_2nd_iter_pedigree_call.part_5.sh
echo "source /data/${USER}/vg_wdl_testrun/miniwdl_venv/bin/activate" >> ${PROBAND_SAMPLE_NAME}_cohort_2nd_iter_pedigree_call.part_5.sh
echo "cd ${COHORT_WORKFLOW_DIR}" >> ${PROBAND_SAMPLE_NAME}_cohort_2nd_iter_pedigree_call.part_5.sh
echo "miniwdl cromwell ${VG_WDL_WORKFLOW_DIR}/vg_2nd_iter_pedigree_multi_call.wdl \
    MATERNAL_GVCF='${MATERNAL_GVCF_PATH}' \
    PATERNAL_GVCF='${PATERNAL_GVCF_PATH}' \
    ${SIB_BAM_FILE_PARAMS} \
    ${SIB_BAM_FILE_INDEX_PARAMS} \
    ${SIB_ID_LIST} \
    PATH_LIST_FILE='${WORKFLOW_INPUT_DIR}/path_list_21.txt' \
    XG_FILE='${XG_FILE_PATH}' \
    REF_FILE='${WORKFLOW_INPUT_DIR}/hs37d5.fa' \
    REF_INDEX_FILE='${WORKFLOW_INPUT_DIR}/hs37d5.fa.fai' \
    REF_DICT_FILE='${WORKFLOW_INPUT_DIR}/hs37d5.dict' \
    VG_CONTAINER='quay.io/vgteam/vg:v1.16.0' \
    SNPEFF_DATABASE='${WORKFLOW_INPUT_DIR}/snpEff_v4_3_GRCh37.75.zip' \
    DRAGEN_REF_INDEX_NAME='hs37d5_v7' \
    UDPBINFO_PATH='Udpbinfo' \
    HELIX_USERNAME='${USER}' \
    DRAGEN_MODE='true' \
    SNPEFF_ANNOTATION='true' \
    -c ${VG_WDL_WORKFLOW_DIR}/custom_biowulf_cromwell_singularity.conf \
    -d ${PROBAND_SAMPLE_NAME}_cohort_2nd_iter_pedigree_call.final_outputs" >> ${PROBAND_SAMPLE_NAME}_cohort_2nd_iter_pedigree_call.part_5.sh
```
Run the trio genotyping workflow
```
cd /data/${USER}/vg_wdl_testrun/${PROBAND_SAMPLE_NAME}_cohort_workdir
sbatch --cpus-per-task=6 --mem=100g --gres=lscratch:200 --time=24:00:00 ${PROBAND_SAMPLE_NAME}_cohort_2nd_iter_pedigree_call.part_5.sh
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