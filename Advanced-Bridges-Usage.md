Credits: Joel Welling (@jswelling)
# New Users 
### Demo Environment Setup

Link to original instructions: https://github.com/PSC-PublicHealth/pha-nbextensions/blob/master/doc/ondemand_demo.ipynb

1. Open Bridges shell through Clusters -> Bridges Shell Access at https://ondemand.bridges.psc.edu/pun/sys/dashboard.
2. Load the module 

    `$ module load AI/anaconda3-5.1.0_gpu`

3. Create new conda environment and register as ipython kernel with the commands:

    `$ conda create --name demo_env python=3`

    `$ source activate demo_env`

    `(demo_env) $ conda install ipykernel`

    `(demo_env) $ python -m ipykernel install --user --name=demo_env`

4. Install extensions to use this environment with Jupyter

    `(demo_env) $ pip install git+https://github.com/PSC-PublicHealth/pha-nbextensions.git`
5. Setup complete. Test the environment by requesting JupyterNotebook instance and create new notebook specifying the demo_env created above. 
6. To activate the environment in shell each time, load module first `$ module load AI/anaconda3-5.1.0_gpu`

# Cloning the AI conda environment 

Follow the steps to clone the AI/anaconda2-5.1.0_gpu conda environment using the Bridges shell to use Python libraries such as NLTK and TensorFlow. (And also to have a common environment to do all your processing!)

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