1. Once you have set up a git ssh token in Bridges2, clone this repository by executing the following line in your home folder:

    `$ git clone git@github.com:Twitter-R01/TwitterR01.git`

2. Next, create your conda environment with the following lines:

    `$ cd /ocean/projects/sbe180010p/your_username/`

    `$ module load anaconda3`

    `$ conda env create -f /jet/home/your_username/TwitterR01/bertweet.yml`

4. Now, whenever you would like to activate the bertweet environment:

    `$ module load anaconda3`

    `$ conda activate bertweet`

6. Deactivate the environment with:

    `$ conda deactivate`