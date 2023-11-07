# Environment

We will work in a conda environment. Please run this command:
```
conda create -n JCVI -c jcvi samtools seqkit
```
We can activate our conda environment name `JCVI` by simply running this command:
```
conda activate JCVI
```
The reasons to why we need to work in this environment is because the MCscan program requires the `jcvi` modules for specific tasks. Additionally,
`samtools` and `seqkit` are some necessary bioinformatics tools that we might need.

Remainder: Always work in a conda environment that have specific tools necessary for performance!

# MCscan

Please activate the conda environment `JCVI` if you havent done so!

MCscan requires LAST (Local Alignment Search Tool) which is composed of LASTAL and LASTDB.

Lets dowload LAST program by navigating to this website: https://gitlab.com/mcfrith/last

Lets make a directory called `bin`:
```
mkdir bin
cd bin
```
Now we are in the bin directory.

Here I have clicked on the download link, right clicked the `tar.gz` file and copied the address. Next, I simply went back to the terminal with `JCVI` environment active. Run this command within your `bin` directory:
```
wget https://gitlab.com/mcfrith/last/-/archive/main/last-main.tar.gz
```
You will see a red colored file `last-main.tar.gz`. Lets compile and add this to our path:
```
tar -xzf last-main.tar.gz
cd last-main
make
cd bin
ls

(JCVI) ${USER}@X: ~/bin/last-mainbin/bin$
fasta-nr          last-map-probs      last-postmask  lastal       maf-cut   maf-swap
fastq-interleave  last-merge-batches  last-split     lastdb       maf-join  parallel-fasta
last-dotplot      last-pair-probs     last-train     maf-convert  maf-sort  parallel-fastq
```
With this, we have successfully compiled our LAST program. All we need to do is add the LAST program to our path. Run this command:
```
readlink -f .

nano ~/.bashrc

#PATHS

PATH=/home/${USER}/bin/last-main/bin:$PATH

export PATH

source ~/.bashrc
``` 
Run this command to see if LAST is installed correctly:
```
lastal --version
lastdb --version
```
This command should give you a version!