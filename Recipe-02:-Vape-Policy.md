# Vape/tobacco policy data
Ingredients: 
 * UArk GitHub repo (username and password)
 * Parser template file (included in repo)
 * Keyword files (included in repo)
 * SLURM batch scripts (included in repo)

Steps:
### 1. Set up project folders for data output

Create a new directory for the project data in your Pylon5 home folder. In this case, we can copy the UArk repo, which has recipe folders included:
```
cd /pylon5/be5fpap/<username>/
git clone https://github.com/CRMTH/UArk/
cd /UArk/recipes/vape_policy/
```

### 2. Update the template file and run the SLURM script

`vim template.par` in command line, OR... 

GUI via https://ondemand.bridges.psc.edu/pun/sys/dashboard >Files >Home Directory

#### Edit the output directories so they point to the correct locations (i.e., your own Pylon5 home folder)

_template.par_
```
DIR_OUT: /pylon5/be5fpap/<username>/UArk/recipes/vape_policy/data/
```

_runparser.sb_
```
python3 parser.py -f /pylon5/be5fpap/<username>/UArk/recipes/vape_policy/template.par
```

#### Run the SLURM job in command line and check the status / JOBID
```
cd /pylon5/be5fpap/<username>/UArk/recipes/vape_policy/
sbatch runparser.sb 
squeue -u <username>
```

Once the job is completed, we can check the slurm*.out file to see what happened. For the parser.py script, a summary is printed at the bottom:
```
### TOTAL COUNTS ###
N_TWEETS:    135344890
N_MATCHES:   23079604
N_WARNINGS:  187
N_ERRORS:    0
N_DUPLICATES:    12233
N_LARGE_DUPLICATES:  1
```

N_TWEETS indicates the number of JSON tweet objects read. N_MATCHES indicates the number of tweets that matched the keywords and were consequently included in output. N_WARNINGS (or N_ERRORS) indicates the number of non-tweet JSON objects that were ignored. These typically indicate a status update from the Twitter API telling us something about the connection (e.g., some data loss or duplication may be present). N_LARGE_DUPLICATES indicates the number of tweets that appeared more than 10 times in the data. While the value of 10 is set arbitrarily, this is an indicator that there was some kind of API anomaly resulting in a large number of duplicate tweets being delivered in a given day. As a matter of course, only one occurrence of each tweets is included in output (i.e., duplicates are dropped).

### 3. Count keyword frequencies in the data

In this example, we have two different keyword files because we want to know frequency of tweets for the more narrowly scoped keywords (tobacco21.kws) and also for the larger scope that includes broader keywords (policy.kws). So, we will run the freq_out.py script two times, once for the smaller scope and once for the larger scope (including both keyword files). To do this, we will develop a SLURM script that has two separate calls to freq_out.py. The first command includes only the tobacco21.kws file and the second one includes all kws files in the parent directory. So the following two lines are included in frequencies.sb script. 

```
python3 freq_out.py -dir /pylon5/be5fpap/jcolditz/UArk/recipes/vape_policy/data/ -kwfile ../tobacco21.kws -dates 20190419 20191231 -out ../freq_out/ -fstem T21

python3 freq_out.py -dir /pylon5/be5fpap/jcolditz/UArk/recipes/vape_policy/data/ -kwdir ../ -dates 20190419 20191231 -out ../freq_out/ -fstem all
```

In these examples we are reading data from /pylon5/be5fpap/jcolditz/UArk/recipes/vape_policy/data/ and then backing out of /data/ to the parent directory to get keyword files by using ../ directory comprehension. Similarly, we are creating a new directory ../freq_out/ for the results. We are also attaching an "fstem" to the output file names so that we can tell them apart and so that we don't overwrite the first file with the second one. Note that the absence of a -rt argument means that retweets will be ignored (default behavior). 

Once the frequencies.sb file is updated, we navigate to that directory and run `sbatch frequencies.sb` 

**_Critical thinking:_** The frequency output files will tally number of matches per keyword and report the total number of "hits" where _any_ of the keywords are present. If we were interested in a more selective scope of keywords (e.g., a subset of keywords from both of the files) to reduce the total number of hits, how would we know which keywords to include or exclude? How would we report the frequencies in a way that makes sense to a co-investigator who is interested in the qualitative aspects of these keywords?

After examining frequency output, we are ready to define the final scope of keywords that will be included in the analysis. This typically involves some discussion with the project lead (if not yourself) to identify a reasonable number of tweets that will be annotated. In general, it is good to include 2-5% of tweets for generalizability and also to keep the total number of tweets around 2000 to reduce annotator burden. A larger number of annotated tweets may be needed if planning to train machine learning models on variables that occur rather infrequently in the data. 

### 3. Creating a subsample of tweets for annotation

[to-do]


