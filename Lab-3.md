## Using HPRC

[Terra HPRC primer](https://hprc.tamu.edu/files/training/2021/Fall/TerraPrimer_HPRC_clusters_2021_fall.pdf)

Log in to Terra - Instruction: https://hprc.tamu.edu/wiki/Terra:QuickStart#Accessing_Terra

Once you've logged in, you should see something like this:
```bash
Your current disk quotas are:
Disk       Disk Usage      Limit    File Usage      Limit
/home            131M        10G           137      10000
/scratch       55.48G         1T         62110     250000
Type 'showquota' to view these quotas again.
[username@terra2 ~]$ 
```
That means you are successfully in the system!

Let's learn about the file system:
```bash
pwd
ls
cd $SCRATCH
cd ~
pwd
```
[The HPC structure](https://docs.hpc.cofc.edu/)
- login node
- working computer node

Some must-know notes:
* Don'ts
```txt
1. Don't store data in the home directory
2. Don't run jobs in the login node
3. Don't install software if it is already available on module
4. Don’t use more then 8 cores on login nodes
5. Don’t use sudo command
6. Don't share your home directory and scratch directory to anyone
```
* Dos
```txt
1. Only do file management in login node 
2. Store data in the /scratch location
3. Connect to VPN if login off-campus
4. Ask HPRC help desk if anything needed, they usually response within an hour.
```

Software installed on Terra: https://hprc.tamu.edu/software/terra/

How to find an installed software?
```bash
module spider <name of wanted software>
```
### No assignments for the week!