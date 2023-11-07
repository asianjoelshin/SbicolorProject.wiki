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

Now we are ready for MCscan!

Lets create a working directory called `sbicolor`:
```
mkdir sbicolor
cd sbicolor
```
Next, create a JCVI account first here: https://phytozome-next.jgi.doe.gov/

Let get started on Sorghum!

Navigate to the search bar and search `bicolor` and `Sorghum bicolor v3.1.1` is our target. Navigate to its download link. Check mark `Sbicolor_454_v3.1.1.cds.fa.gz` and `Sbicolor_454_v3.1.1.gene.gff3.gz`. Add them to your cart. Click on the command line link and it should look something like this:
```
curl --cookie jgi_session=/api/sessions/3433d01eb8e548f3f6606bab14687ed5 --output download.20231107.095858.zip -d "{\"ids\":{\"Phytozome-454\":[\"592f5bc27ded5e4e5bbb8e94\",\"592f5bc27ded5e4e5bbb8e93\"]}}" -H "Content-Type: application/json" https://files.jgi.doe.gov/filedownload/
```
Run that command in the `sbicolor` working directory
```
ls

download.20231107.095858.zip
```
Unzip the files:
```
unzip download.20231107.095858.zip
ls

Download_669982_File_Manifest.csv  Phytozome  download.20231107.095858.zip
```
And head into the `Phytozome` directory and go into the `annotation` directory:
```
cd Phytozome/PhytozomeV12/Sbicolor/annotation
ls

Sbicolor_454_v3.1.1.cds.fa.gz  Sbicolor_454_v3.1.1.gene.gff3.gz
```
Move all the files into `sbicolor` main directory:
```
mv * ~/sbicolor
ls

(JCVI) ${USER}@X:~/sbicolor
Sbicolor_454_v3.1.1.cds.fa.gz  Sbicolor_454_v3.1.1.gene.gff3.gz
```
Convert the GFF to BED file and rename:
```
python -m jcvi.formats.gff bed --type=gene --key=Name Sbicolor_454_v3.1.1.gene.gff3.gz -o sbicolor.bed
```
Rename the FASTA file as well:
```
python -m jcvi.formats.fasta format Sbicolor_454_v3.1.1.cds.fa.gz sbicolor.cds
```
And finally run this command to create an `.anchors` file using LASTAL and LASTDB
```
python -m jcvi.compara.catalog ortholog sbicolor sbicolor --no_strip_names
```