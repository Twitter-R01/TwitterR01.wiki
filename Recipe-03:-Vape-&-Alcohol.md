# Alcohol data
### Ingredients: 
 * UArk GitHub repo (username and password)
 * Parser template file (included in repo)
 * Keyword files (included in repo)
 * SLURM batch scripts (included in repo)

_Note:_ Don't forget to PULL new files from the remote repo if there are updates.

```
cd /pylon5/be5fpap/<username>/UArk/
git status
```

### Parsing data:
 1. **Get to the Alcohol project folder**

At this point you should have already cloned the UArk repo and created a symlink to /UArk/recipes/ so you can navigate here:
```
cd ~/recipes/vape_alcohol/
```

 2. **Review both template files (template_2019.par, template_2020.par)**

   * Are input and output directories correct?
     * Remember to change the parent directory per your Bridges username
   * Are dates correct?
   * Are keywords correct?

 3. **Review the SLURM batch script for parsing multiple files (multiparser.sb)** 

   * Do you want to change the number of nodes or job name (up-to 8 characters)
   * Do the parser.py parameters make sense? (i.e., command line argument handler)

 4. **Review the shell script for calling multiparser.sb (multiparse.sh)** 

   * Is the directory and *.par file name correct?
     * Remember to change the parent directory per your Bridges username
   * Are the date parameters correct?
   * Is "&" at the end of each line?

 5. **Be sure that the output directory is created**
   * The parser doesn't currently create directories for you
   * Double-check the *.par files

 6. **Run the job and check status**
   * Run as "sh", not "sbatch" since this is a shell script

```
sh multiparse.sh
squeue -u <username>
```
...and wait...

### Getting keyword frequencies:
 1. **Get to the Alcohol project folder**

At this point you should have already cloned the UArk repo and created a symlink to /UArk/recipes/ so you can navigate here:
```
cd ~/recipes/vape_alcohol/
```

 2. **Review the keyword files (*.kws)**

   * Are keywords correct?
     * Don't use AND ( & ) and OR ( | ) on the same line.

 3. **Review the SLURM batch script (frequencies.sb)** 

   * Do you want to change the number of nodes or job name (up-to 8 characters)
   * Do the freq_out.py parameters make sense?
     * Remember to change the parent directory per your Bridges username
     * If using "-dates" parameters, are they correctly defined?
     * Are keyword files / directories defined (one or the other, not both)

 4. **Run the job and check status**

```
sbatch frequencies.sb
squeue -u <username>
```
...and wait...

> Finally, open the frequency output file(s) in a spreadsheet so that you can get a sense of how productive the search/filter keywords are over time. Talk with project collaborators about the scope of available data. Can dates or keywords be changed to re-scope the analysis? Ideally, we would want about 2,000 tweets for annotation, so that the annotators can work expediently. Sometimes we need more-or-less data or annotation effort. It's generally good to keep an annotation subsample above 2% of available data to preserve generalizability, though above 5% is usually overkill unless the topic is very rare and it's desirable to include more data. Balancing these priorities and trade-offs tends to require a thoughtful discussion with collaborators about the project scope and feasibility. 

### Getting subsamples of parsed data:
 1. **Get to the Alcohol project folder**

At this point you should have already cloned the UArk repo and created a symlink to /UArk/recipes/ so you can navigate here:
```
cd ~/recipes/vape_alcohol/
```

 2. **Review the SLURM batch script (subsample.sb)** 

   * 1 node is sufficient - this script runs very quickly
   * Do the subsample.py parameters make sense?
     * Remember to change the parent directory per your Bridges username
     * If using "-dates" parameters, are they correctly defined?
     * Are "-kwfile" or "-kwdir" defined? (none or one of these, but not both)
     * Is "-r" (reduction value) appropriately scoped for annotation? (~2000 tweets expected)
     * Is "-s" (stratification) active? Does it need to be? (depends on analysis question) 

 3. **Run the job and check status**

```
sbatch subsample.sb
squeue -u <username>
```
...and wait...

