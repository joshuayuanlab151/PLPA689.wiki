## Hardware and software preparation
1. Please bring your own laptop and charger, the use of the computer may last three hours!
2. Please understand your laptop OS and version.
3. Apply for an HPRC account if you haven't had one. (https://hprc.tamu.edu/apply/)
4. Apply for a github account if you haven't had one. 
5. Please install the following software if you haven't had one:
* [MobaXterm](https://mobaxterm.mobatek.net/) - Windows user only
* R (https://cran.r-project.org/mirrors.html) - choose the closest mirrors
* [Rstudio](https://www.rstudio.com/products/rstudio/download/) - choose the free desktop version

A slack channel for questions??

## Learn about your file system from the command line
Open your terminal/MobaXterm, and open your finder/file explorer.      
In your terminal, type:
```bash
pwd
```
And hit enter, see what shows up. 

Direct to your own intended working folder for this class:
```bash
cd <your own folder>
```
Create a `week1` folder
```bash
mkdir week1
```
Go into the `week1` folder we created:
```bash
cd week1
```
Create a file
```bash
touch file1.txt
```
Rules:
1. start with number of letter, don't start with a special character.
2. don't leave space between words. 
3. name the file as informative as you can understand.

Download the file in this repo [week1](https://github.com/joshuayuanlab151/PLPA689/tree/main/week1). 
```bash
wget https://github.com/joshuayuanlab151/PLPA689/raw/main/week1/acindex.shortlist.txt.gz
```
A lot of times, the downloaded file is compressed, we first need to decompress it:
```bash
gunzip acindex.shortlist.txt.gz
```
Now, let's look at what is in the week1 folder:
```bash
ls
```
Let's look at the file:
```bash
head acindex.shortlist.txt
tail acindex.shortlist.txt
less acindex.shortlist.txt
more acindex.shortlist.txt
```
Copy the file:
```bash
cp acindex.shortlist.txt acindex.shortlist.copy.txt
```
Rename file:
```bash
mv acindex.shortlist.copy.txt acindex.shortlist.new.txt
```
Also, `mv` command can move the file to another place:
```bash
mv acindex.shortlist.new.txt ..
```
Open it with a text editor:
```bash
vi acindex.shortlist.txt
```
Let's learn the syntax in vi!
[vi cheat sheet](http://www.lsv.fr/~ledein/cheatsheet/vim.pdf)

## Homework (due Wednesday, Sep 8th, 11 am)
1. Send me (Jiali) your github ID.
2. Once you have your HPRC account, try to log in Terra following this [guidance](https://hprc.tamu.edu/wiki/Terra:QuickStart#Accessing_Terra). Take a screenshot and email me.