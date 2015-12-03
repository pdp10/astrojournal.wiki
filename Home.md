# Welcome to AstroJournal wiki

### Introduction
This Java application imports files containing astronomy observations 
and generates an integrated journal document in PDF format using LaTeX. 
Observation files can be edited using a common Spreadsheet software 
(e.g. Google Spreadsheet, LibreOffice Calc, Office Excel) or any common 
text editor (e.g. MS Wordpad, Emacs, Kate, or GEdit) and must be saved 
either as .tsv or .csv. To be recognised, fields MUST be separated 
by a TAB delimiter. Fields can have single or double quotes.


### Features

- Generation of a PDF document containing all user observation records collected by increasing target catalogue number. This is useful for comparing targets observed over time.
- Generation of a PDF document containing all user observation reports collected by decreasing date. This is useful for visualising one’s observations by session.
- Generation of a PDF document listing all the observed targets sorted by increasing constellation name. This can be useful for quickly checking what one has observed within a constellation.
- Generation of a txt document containing all user observation reports collected by decreasing date. This is for creating observation reports to be published in an astronomy forum (e.g. Stargazers Lounge).
- Execution in batch mode (via command line). 
- Windows users can use a mini graphical window including a button for running the program. This is only temporary until a proper graphical user interface is completed.
- Complete lists of Messier objects and Caldwell selection of NGC targets are included at the end of the generated PDF documents.
- Although the program requires some form of structured input file, this is intentionally minimal in order to not distract the user who wants to insert his / her data rather than thinking of how to format this data. All input data is treated as a string and therefore is not parsed for controls. This leaves the freedom to the user to introduce the data content as s/he wish. For instance, although in each document header I use the Antoniadi Scale for Seeing, this can be trivially overridden with a customised one. The inserted value for the seeing is not controlled according to a specific scale. 
- Possibility to edit the document header and the footer according to one’s need. This must be done in LaTeX for preserving the format controls in the final output file.


### How to use this application

AstroJournal requirements are:

- [Java 1.7+](https://java.com/en/download/)

- [TeX Live](http://www.tug.org/texlive/) (for Linux Users) or [MikTeX](http://miktex.org/download) (for Windows Users) (pdflatex must be installed)

For windows users who installed MikTeX, the LaTeX packages url and mptopdf must be installed using the 
MikTeX Manager.

You can download the latest version of this software application [here](https://bitbucket.org/pdp10/astrojournal/downloads). Of note, the program size is MUCH smaller than what is reported. That is the size of the repository, which includes all the version history. After downloading and uncompressing the file, you can run AstroJournal on GNU/Linux typing:

```
# Then, if you are using GNU/Linux or MAC OS X, you can run AstroJournal on GNU/Linux typing (or clicking the icon):
./create_journal.sh
```
or 
```
# or if you are using Windows, click on:
create_journal.bat
```

You can generate your own observation journal using AstroJournal, but you need to format the your observations using my file structure. You can find samples of these files in the folder [raw_reports](https://bitbucket.org/pdp10/astrojournal/src/master/raw_reports/?at=master), which is AstroJournal input folder. Each field MUST be delimited by a TAB character. 

Here are some guidelines for using AstroJournal:

1. Report your observations (with the structure of my tsv or csv file) using a spreadsheet program, such as MS Excel, Libreoffice Spreadsheet, or Google Spreadsheet. Alternatively you can use a common text editor (e.g. Wordpad, GNU Emacs, Kate, etc.) as long as the fields are the same as in the samples provided in the raw_report and that each field is separated using a TAB character.

2. Export your file as tsv (if using Google Spreadsheet) or csv. In the latter case, when asked, select tab as field delimiter.

3. Put this file in the folder raw_reports.

4. In the main astrojournal folder type the command above ./create_journal.sh or ./create_journal.bat .


### How to develop new features in AstroJournal
If you intend to develop new features in AstroJournal, let me know so we can work together! 

To develop in AstroJournal you need to install:

- [Git](https://git-scm.com/downloads)

- [Java 1.7+](https://java.com/en/download/)

- [Ant](http://ant.apache.org/)

- [TeX Live](http://www.tug.org/texlive/) (for Linux Users) or [MikTeX](http://miktex.org/download) (for Windows Users) (pdflatex must be installed)

For windows users who installed MikTeX, the LaTeX packages url and mptopdf must be installed using the 
MikTeX Manager.


You can clone AstroJournal repository with the git command: 

```
#!bash
git clone https://pdp10@bitbucket.org/pdp10/astrojournal.git
```

To compile AstroJournal on GNU/Linux type:

```
ant jar

```
Then, you can run AstroJournal on GNU/Linux typing:

```
./create_journal.sh

```

