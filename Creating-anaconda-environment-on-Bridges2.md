1. In Bridges shell, load AI module and clone environment. 

    `$ module load AI/anaconda3-tf2.2020.11`

    `$ conda create --name twitter_env --clone $AI_ENV`

2. Link conda directory to /pylon5 space so as not to run out of space. (Make sure you're in the pylon5/be5fpap group)

    `$ cp -r ~/.conda /ocean/projects/sbe180010p/your_username/conda`

    `$ rm -rf ~/.conda`

    `$ ln -s /ocean/projects/sbe180010p/your_username/conda ~/.conda`

3. Setup complete. Use the environment by activating with:

    `$ module AI/anaconda3-tf2.2020.11`

    `$ conda activate twitter_env`