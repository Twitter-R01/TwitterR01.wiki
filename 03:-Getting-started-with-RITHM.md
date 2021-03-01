The _Real-time Infoveillance of Twitter Health Messages (RITHM)_ code is open source and basic operating features are well documented at [https://github.com/CRMTH/RITHM](https://github.com/CRMTH/RITHM). Please see that documentation for additional details about RITHM functionality and use.

### Working with raw data (JSON files)
Raw data from the _RITHM streamer_ are collected on a separate virtual machine (vm049.bridges.psc.edu) then copied into subfolders, organized by year, within the `psc.bridges.edu:/pylon5/be5fpap/jcolditz/streamer_raw` folder. Data for each day of data collection are stored in quasi-JSON format. Specifically, each individual tweet is stored as a separate _JavaScript Object Notation (JSON)_ object within the file. If the RITHM streamer stopped and started within a given day, there will be more than one file. Files names always begin with the the date and timestamp of when the file was created. For example, the _20200624083405_streamer.json_ file was created on 2020-06-24 at 08:34:05.

#### Parsing raw data to TSV files
Colloquially, we say that the data are "parsed" from the JSON format to human-readable _Tab-Separated Value (TSV)_ format. This organizes data into rows (tweets) and columns (variables) in spreadsheet format. This step is accomplished by the RITHM parser. Basic settings for the parser are documented at [https://github.com/CRMTH/RITHM/tree/master/parser](https://github.com/CRMTH/RITHM/tree/master/parser) and include command line arguments necessary for operating the _parser.py_ script. 

In addition to using correct command line arguments, the parser relies on structured template files (_.par_ file extension) that indicate specifics about the scope of data to be parsed. There is an example [parser template](https://github.com/CRMTH/RITHM/blob/master/parser/template.par) in the RITHM repository. Command line arguments will override some values within the parser template, allowing you to use a single parser file for multiple use cases (e.g., specifying start/end dates). In general, it is better to have a separate parser template file for each project to enhance reproducibility of the process. Note that output directories may not be programmatically created for you, so create them prior to running the parser script. 

Technically, the _parser.py_ script only processes command line arguments, reads template files, and organizes runtime parameters. These are then passed to _decode.py_ for further data processing.

### Working with parsed data (TSV files)
The parser writes TSV files using the same datestanp/timestamp naming convention as the original JSON file (e.g., _20200624083405_streamer.json_ becomes _20200624083405_data.tsv_). Several Python scripts have been developed to work with the TSV data output. Not all of these are included or up-to-date in the public-facing RITHM repository. What follows is an overview of some of the commonly used scripts, which will be further detailed through usage examples later in this guide.

-----
#### Keyword frequency counting
**Script location:**  /home/jcolditz/twitter/RITHM_old/parser/freq_out.py

**Usage example:**  [Wiki page TBD] /pylon5/be5fpap/jcolditz/parser_out/covid_ends/README.txt

This script produces a summary of tweets that match particular keyword parameters. Keyword parameters are read from a _*.kws_ text file. Output format is TSV with each row of corresponding to one day of data. Columns indicate number of tweets matching any of the keywords, number of matching retweets removed (if desired), and separate columns indicating how many tweets mach for each individual keyword. This is useful for getting a broad overview of topical trends over time.

-----
#### Generating subsamples of data
**Script location:**  /home/jcolditz/twitter/RITHM_old/parser/subsample.py

**Usage example:**  [Wiki page TBD] /pylon5/be5fpap/jcolditz/parser_out/covid_ends/README.txt

Data subsamples are important for narrowing the scope of data so that they can be annotated. The scope of tweets can be narrowed to exclude retweets, only include tweets matching specific keyword parameters (using a _*.kws_ file), and/or only include tweets that contain GPS coordinates (in development). The scope of output can be defined as an overall percentage of tweets available or set at a specific number of tweets to retain. Typical subsampling strategies include _simple random sampling_ and _stratified random sampling_ (preserving a set proportion of tweets per day). Output is a single TSV file containing a reduced number of tweets and preserving tweet metadata from the original TSV files.    

-----
#### Identifying days with partial or missing data
**Script location:**  /pylon5/be5fpap/jcolditz/scripts/partial_data/partial_data.py

**Usage example:**  [Wiki page TBD] /pylon5/be5fpap/jcolditz/parser_out/vape_long/README.txt

This script provides an overview of possible missing data or downtime in data collection for each day. It first calculates the duration of data collected data using timestamps of the first and final tweets for a given day. It then calculates latency between individual tweets to identify substantial gaps in data collection within a particular day. The latency threshold is customizable and is set at 10 minutes by default. Output is a TSV file indication number of files and tweets read (including retweets), and an estimate of uptime based on an expectation of 24 hours of data collection. Daylight savings time is not currently adjusted for.

-----
#### Applying the LSTM classifiers from _Visweswaran et al. (2020)_
**Script location:**  /pylon5/be5fpap/jcolditz/scripts/apply_LSTM/predict_labels_LSTM.py

**Usage example:**  [Wiki page TBD] /pylon5/be5fpap/jcolditz/parser_out/vape_long/README.txt

This script applies LTSM machine learning classifiers for _vaping relevance_, _commercial orientation_, and _pro-vaping sentiment_ based on the criteria identified in the Visweswaran et al. (2020) JMIR paper. It copies the TSV input files and appends classifier probabilities as additional data columns to otherwise identical output files. It also creates a summary file with daily counts of tweets meeting the classifier cutoff criteria (retweets can be optionally included or excluded).
