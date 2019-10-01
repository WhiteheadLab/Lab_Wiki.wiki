Backing up to Sequoia
===
###### tags: `research` `herring`

## General info

The metroIT has decided to replace all of our backup from SPOT onto a new server - Sequoia. They have moved all of our current backed up data onto the new server, but there is a new way to back up the data that we should use.

## Logging into Sequoia

First, you should log into the farm cluster. The head node of farm has permissions to upload to Sequoia, but not any other node. So make sure you are not using __srun__ to log into a specific node.

Direct yourself into the folder from which you would like to transfer files.

Use the following command to log into Sequoia through smbclient:

```{bash}
smbclient \\\\sequoia.lawr.ucdavis.edu\\groups -U ad3\\<kerberos user>
### will be prompted for kerberos pass
```

Then use the normal cd to direct to whitehead:

```{bash}
cd whitehead/
```

Current structure is that we have either files that are for each specific individual, in the Users folder. In addition, there are files available to the group, in the Group folder:

```{bash}
smb: \whitehead\> ls
  .                                  DA        0  Thu Nov  5 16:36:50 2015
  ..                                 DA        0  Mon Oct 22 10:41:16 2018
  Group                              DA        0  Thu Oct 18 10:06:31 2018
  Users                              DA        0  Thu Oct 18 12:27:00 2018
  .DS_Store                          AH     6148  Thu Nov  5 16:36:50 2015

		290467508 blocks of size 131072. 290467507 blocks available
```

Direct to where you'd like to place files/explore directories in there. Here you can create folders as per bash with __mkdir__. When you reach the directory you would like to place a file in, use __put__ and you can tab complete the name of the file, __which should be present in the bash directory you logged in from__.

```{bash}
cd Group\Genome_seq\rawdata\C_pallasii\assembled\
put phgenome_masked.fasta
```
A message will appear with the average speed that the file was transfered in, after which you should be able to see the file in the directory with __ls__:

```{bash}
ls
  .                                  DA        0  Wed Oct 24 14:53:24 2018
  ..                                 DA        0  Thu Oct 25 09:59:30 2018
  phgenome_masked.fasta               A 815646834  Thu Oct 25 09:38:43 2018
  -v                                  A        0  Wed Oct 24 13:59:36 2018

		290309336 blocks of size 131072. 290309336 blocks available
```

If you would like to trasnfer multiple files, you can use the command __mput__ along with regular expression matching. One annoying part of this is that it will ask you if you want to transfer every single file when its time comes. To avoid that, use the command __prompt__ before you do __mput__. This will silence this question and just transfer all files that match.

One drawback of smbclient is that it does not iterate over directories. So if you would like to transfer files present in multiple directories, you need to find a bash solution to that. One way to do this is create a new folder with soft links to all files you want to transfer.

For example, I have 1238 directories with 2 sequencing files in each. All of them start with the AWPH denotation. Therefore I will do the following:

```{bash}
ssh farm

cd phpopg/data/128.120.88.242/raw_data/*/

mkdir links
cd links

for file in /home/eoziolor/phpopg/data/128.120.88.242/raw_data/AWPH*/
do
  ln -s $file/* .
done

smbclient \\\\sequoia.lawr.ucdavis.edu\\groups -U ad3\\eoziolor

cd whitehead\Group\Genome_seq\rawdata\C_pallasii\popgen_raw\
prompt
mput AWPH*
```

One thing to note: __Do not inception your soft links__! If by chance your soft links are linking to another soft link, this won't work.

Good luck!

For specific questions please contact metroit@ucdavis.edu.