1. In Bridges shell, load AI module and clone environment. 

    `$ module load AI/anaconda3-tf2.2020.11`

    `$ conda create --name twitter_env --clone $AI_ENV`

2. Link conda directory to /ocean so as not to run out of space. (Make sure you're in the /ocean/projects/sbe180010p/ group)

    `$ cp -r ~/.conda /ocean/projects/sbe180010p/your_username/conda`

    `$ rm -rf ~/.conda`

    `$ ln -s /ocean/projects/sbe180010p/your_username/conda ~/.conda`

4. Set the anaconda module to be loaded by default when logging in:

    `$ module save`

5. Setup complete. Use the environment by activating with:

    `$ conda activate twitter_env`

6. Deactivate the environment with:

    `$ conda deactivate`