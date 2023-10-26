# OrganizeSequenceByClass.py

Suppose You have a FASTA file with a description that starts with '>' and has their representative sequences like this:
```
>Sobic.001G063900.1.p_RING-H2
CSICLDNYGDGEVLRKLPECGHLFHRECVDPWLRHHPTCPVC
>Sobic.001G095200.1.p_RING-HC
CPLCRGLLRAATAITLCLHTFCRECIMEKINDEEVDCCPVC
>Sobic.001G113500.1.p_RING-v
CRICLEAESEIGDELISPCMCKGTQQFVHRSCLDHWRSVKEGFAFSHCTTC
>Sobic.001G121200.1.p_RING-HC
CRICYEGEICMVLLPCRHRTLCKSCAEKCKKCPIC
```
You can use `OrganizeSequenceByClass.py` to organize the classes and their representative sequences. When you run this program, you should get something like this for your output file:
```
>Sobic.001G095200.1.p_RING-HC
CPLCRGLLRAATAITLCLHTFCRECIMEKINDEEVDCCPVC
>Sobic.001G121200.1.p_RING-HC
CRICYEGEICMVLLPCRHRTLCKSCAEKCKKCPIC

>Sobic.001G063900.1.p_RING-H2
CSICLDNYGDGEVLRKLPECGHLFHRECVDPWLRHHPTCPVC

>Sobic.001G113500.1.p_RING-v
CRICLEAESEIGDELISPCMCKGTQQFVHRSCLDHWRSVKEGFAFSHCTTC
```
For this program, make sure your FASTA file starts with '>' character. Otherwise the program will not work. If you have something other than '>', you can simply change `if i.startswith('>'):` statement to your hearts desire. 
This program also have a sorting function for `.p_RING`. Similar to `>`, you can change `if '.p_RING' in k:` and `gene_id = k.split('.p_RING-')[1]` for your FASTA file.

# Muscle.py
Before we can use `Muscle.py` program, we first have to separate our classes in the organized FASTA file. To do so, simply just copy and paste your class of interest onto SublimeText or Notepad or whatever text editing document. For example lets just copy and paste RING-C2 on SublimeText and save it as 'unmuscled_RING_C2.txt'.
```
>Sobic.003G022900.1.p_RING-C2
CPLCLNKMDLTDKQLKPCKCGYEICLWCWHRIIDESGGRCPGC
>Sobic.005G001000.1.p_RING-C2
CPLCAEEMDITDQQLKPCKCGYDICVWCWHHIIDMAEKEETEGRCPAC
>Sobic.006G109300.1.p_RING-C2
CPICCDDLDPTDSSFCPCPCGFHMCLFCHNRIKLEDGRCPGC
>Sobic.008G001200.1.p_RING-C2
CPLCAEEMDITDQQLKPCKCGYDICVWCWHHIIDMAEKEETEGRCPAC
```
Now we can call the `Muscle.py` program. To use the `Muscle.py`, in your terminal, run this command:
```
python Muscle.py -i unmuscled_RING_C2.txt -o Muscled_RING_C2.txt
```
where `-i` takes in your input file and `-o` prints the output to your desired outputfile.

Now lets look at the file you just created `Muscled_RING_C2.txt`:
```
>Sobic.006G109300.1.p_RING-C2	CPICCDDLDPTDSSFCPCPCGFHMCLFCHNRIK------LEDGRCPGC
>Sobic.005G001000.1.p_RING-C2	CPLCAEEMDITDQQLKPCKCGYDICVWCWHHIIDMAEKEETEGRCPAC
>Sobic.008G001200.1.p_RING-C2	CPLCAEEMDITDQQLKPCKCGYDICVWCWHHIIDMAEKEETEGRCPAC
>Sobic.003G022900.1.p_RING-C2	CPLCLNKMDLTDKQLKPCKCGYEICLWCWHRIID-----ESGGRCPGC
```
As you can see, our sequences has been successfully aligned. 
# Weblogo

Link: https://weblogo.berkeley.edu/logo.cgi

To see the conserved amino acid residues or other sequence logos from your aligned sequences, use Weblogo. I first need to address an issue when Creating the Weblogo. When you used `Muscle.py` and you obtained the aligned sequence, the output file has your gene ID and sequence alignment separated by a `tab`. Weblogo only accept a format of your gene ID and sequence alignment separated by a `new line`. `Muscle.py` originally have this line of code:
```
outputfile.write(f'{header}\t{sequence}\n')
``` 
You can simply call this line of code:
```
outputfile.write(f'{header}\n{sequence}\n')
```
By removing the `#` and adding the sharp at the beginning of `outputfile.write(f'{header}\t{sequence}\n')`. When you rerun `Muscle.py` with an ouputfile name of `Weblogo_Muscled_C2.txt`, with these changes, you should get this:
```
>Sobic.006G109300.1.p_RING-C2
CPICCDDLDPTDSSFCPCPCGFHMCLFCHNRIK------LEDGRCPGC
>Sobic.005G001000.1.p_RING-C2
CPLCAEEMDITDQQLKPCKCGYDICVWCWHHIIDMAEKEETEGRCPAC
>Sobic.008G001200.1.p_RING-C2
CPLCAEEMDITDQQLKPCKCGYDICVWCWHHIIDMAEKEETEGRCPAC
>Sobic.003G022900.1.p_RING-C2
CPLCLNKMDLTDKQLKPCKCGYEICLWCWHRIID-----ESGGRCPGC
```
Now Weblogo will accept this format. Change your settings on Weblogo to your desire. You should get a graphical representation of your sequences:

![image](https://github.com/asianjoelshin/SbicolorProject/assets/144736407/a81a8164-1347-425c-a093-319474846bfa)

Save this image as it will be used as part of your input for the next program.

# Metal_Ligand_Table_Equation.py

For this final program, you need an input file and a Weblogo graphics reference. For our example, Our input `-i` will be `Muscled_RING_C2.txt` and the Weblogo graphic reference would be the image we created from Weblogo.

It is known that RING Finger proteins are essential for the Sorghum Genome. RING Finger protein are important for all kinds of cellular processes, such as responding to abiotic and biotic stresses, degree of diversity, as well as involved with evolutionary dynamics (Lim et al., 2009). What constitutes a RING Finger protein is the eight conserved metal ligand residues (Cysteine or Histidine). Across RING-H2, RING-HC, RING-C2, RING-G, RING-v, and RING-ST they all have conserved metal ligand residues. When we look at the Weblogo design of RING-C2, we can clearly see that on positions 1, 4, 18, 20, 25, 28, 45, and 48 we have Cysteines residues. These conserved regions will induce a RING Finger protein. Therefore, when running the `Metal_Ligand_Table_Equation.py`, please use those positions for the following.

Run the program:
```
python Metal_Ligand_Table_Equation.py -i Muscled_RING_C2.txt -o Table_C2.txt
```
A prompt will ask you the following:
```
Enter the indexes based on your Weblogo coordinates or q to quit:
```
Enter those positions based on your Weblogo design:
```
Enter the indexes based on your Weblogo coordinates or q to quit: 1
Enter the indexes based on your Weblogo coordinates or q to quit: 4
Enter the indexes based on your Weblogo coordinates or q to quit: 18
Enter the indexes based on your Weblogo coordinates or q to quit: 20
Enter the indexes based on your Weblogo coordinates or q to quit: 25
Enter the indexes based on your Weblogo coordinates or q to quit: 28
Enter the indexes based on your Weblogo coordinates or q to quit: 45
Enter the indexes based on your Weblogo coordinates or q to quit: 48
Enter the indexes based on your Weblogo coordinates or q to quit: q
```
Check out your output `Table_C2.txt`:
```
########################################################################################################################

Your Chosen Indices
[0, 3, 17, 19, 24, 27, 44, 47]

Your Metal Ligand Residues
['Cys', 'Cys', 'Cys', 'Cys', 'Cys', 'Cys', 'Cys', 'Cys']

########################################################################################################################

CPICCDDLDPTDSSFCPCPCGFHMCLFCHNRIK------LEDGRCPGC	>Sobic.006G109300.1.p_RING-C2

CPLCAEEMDITDQQLKPCKCGYDICVWCWHHIIDMAEKEETEGRCPAC	>Sobic.005G001000.1.p_RING-C2

CPLCAEEMDITDQQLKPCKCGYDICVWCWHHIIDMAEKEETEGRCPAC	>Sobic.008G001200.1.p_RING-C2

CPLCLNKMDLTDKQLKPCKCGYEICLWCWHRIID-----ESGGRCPGC	>Sobic.003G022900.1.p_RING-C2

*  *             * *    *  *                *  *	Conserved Residues

########################################################################################################################

*PI*CDDLDPTDSSFCP*P*GFHM*LF*HNRIK------LEDGR*PG*	>Sobic.006G109300.1.p_RING-C2	2-13-1-4-2-10-2

*PL*AEEMDITDQQLKP*K*GYDI*VW*WHHIIDMAEKEETEGR*PA*	>Sobic.005G001000.1.p_RING-C2	2-13-1-4-2-16-2

*PL*AEEMDITDQQLKP*K*GYDI*VW*WHHIIDMAEKEETEGR*PA*	>Sobic.008G001200.1.p_RING-C2	2-13-1-4-2-16-2

*PL*LNKMDLTDKQLKP*K*GYEI*LW*WHRIID-----ESGGR*PG*	>Sobic.003G022900.1.p_RING-C2	2-13-1-4-2-11-2

########################################################################################################################


Amino Acids found between Metal Ligands:
[['2-13-1-4-2-10-2'], ['2-13-1-4-2-16-2'], ['2-13-1-4-2-16-2'], ['2-13-1-4-2-11-2']]

Sorted Amino Acids found between Metal Ligands by columns:
[[2, 2, 2, 2], [13, 13, 13, 13], [1, 1, 1, 1], [4, 4, 4, 4], [2, 2, 2, 2], [10, 16, 16, 11], [2, 2, 2, 2]]

MatLab Equation:
N-Cys-(2)-Cys-(13)-Cys-(1)-Cys-(4)-Cys-(2)-Cys-(10, 16)-Cys-(2)-Cys-C

########################################################################################################################
```

Look at the `MatLab Equation`:
```
N-Cys-(2)-Cys-(13)-Cys-(1)-Cys-(4)-Cys-(2)-Cys-(10, 16)-Cys-(2)-Cys-C
```
You will indeed see those 8 metal ligand residues that form the RING Finger protein. Additionally,  the numbers between the ligands represents the different amino acids sequences between each of the metal ligand. You will see something like (10, 16), this represents that some of the sequences has a minimum of 10 amino acids sequence between the metal ligand and that some of the sequence has 16 maximum amino acid sequences between the metal ligand. 