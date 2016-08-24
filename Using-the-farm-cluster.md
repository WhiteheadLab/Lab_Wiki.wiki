We do our computation on the Farm cluster at the UC Davis College of Agricultural and Environmental Sciences. 

For a general overview of using this cluster see the [Ross-Ibarra wiki page](https://github.com/RILAB/lab-docs/wiki/Using-Farm). 

For a technical overview (hardware, etc.), look [here](https://wiki.cse.ucdavis.edu/support:systems:farm).

## Backing up data

We have access to a server on campus: Spot. This backup actually has its own back up too. At the minimum, all raw sequence files should be backed up here. 

For now, directories are named by sequence type (RAD, RNA-seq), with sub-folders for specific projects. Put your data in the appropriate place.

- Group
    - Whitehead
        - RAD_seq
            - Fundulus
            - Red_Abalone
        - RNA_seq
            - Fundulus
            - Red_Abalone
        - Genome_seq 

Here is the relevant information for the server:

- spot.lawr.ucdavis.edu Port 22
- kerberos login
- kerberos passphrase

For the most basic backup, do the following:

- log into farm
- srun into a node with `srun -p hi --pty bash`
- run ```scp FILENAME YOURKERBEROSNAME@spot.lawr.ucdavis.edu:/Whitehead/Group/COMPLETEPATH/```
    - example: ```scp CB-1_S2_L001_R1_001.fastq.gz rsbrenna@spot.
lawr.ucdavis.edu:/Whitehead/Group/RAD_seq/Fundulus/AdmixtureMapping_2015/```
- you will be asked for your kerberos password

You can also do this in a loop, batch job, etc. 

## General tips and tricks:

#### to access a node directly

with 20g of memory:

- ```srun -p hi --mem=20000 --pty bash```

To run R:

- ```srun -p hi --mem=20000 --pty R```

#### Pipe R graphics back to your screen



