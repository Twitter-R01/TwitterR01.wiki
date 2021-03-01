module load AI/anaconda3-tf2.2020.11

conda create --name twitter_env --clone $AI_ENV

1. In Bridges shell, load AI module and clone environment. 

Note: The clone command takes an hour to complete, this is normal.

    `$ module load AI/anaconda3-5.1.0_gpu`

    `$ conda create --name twitter_env --clone $AI_ENV`

2. Install ipykernel and pha-nbextensions as done for new environment (steps 3 & 4, in new user demo, above).
3. Link conda directory to /pylon5 space so as not to run out of space. (Make sure you're in the pylon5/be5fpap group)

    `$ cp -r ~/.conda /pylon5/be5fpap/your_username/conda`

    `$ rm -rf ~/.conda`

    `$ ln -s /pylon5/be5fpap/your_username/conda ~/.conda`

4. Setup complete. Use the environment by activating with:

    `$ module load AI/anaconda3-5.1.0_gpu`

    `$ source activate twitter_env`