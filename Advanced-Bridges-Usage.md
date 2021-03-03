# Cloning the AI conda environment 

1. In Bridges2 shell, load AI module and clone environment:

    `$ cd ~`

    `$ module load AI/anaconda3-tf2.2020.11` or `$ module load AI`

    `$ conda create --name twitter_env --clone $AI_ENV`

2. Link conda directory to /ocean so as not to run out of space (Make sure you're in the /ocean/projects/sbe180010p/ group):

    `$ cp -r ~/.conda /ocean/projects/sbe180010p/your_username/conda`

    `$ rm -rf ~/.conda`

    `$ ln -s /ocean/projects/sbe180010p/your_username/conda ~/.conda`

4. Add the AI anaconda module to your list of default modules:

    `$ module save`

5. Setup complete. Use the environment by activating with:

    `$ module restore`

    `$ conda activate twitter_env`

6. Deactivate the environment with:

    `$ conda deactivate`