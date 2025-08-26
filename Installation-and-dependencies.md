This pipeline is dependent on existing packages and repos. To make running it easier, conda environments have been used to manage dependencies.
If this is your first time running this pipeline, you need to install the necessary conda environments and packages.

* [Installing Conda](#Installing-Conda)
* [Setting up LRPipeline](#Setting-up-LRPipeline)
* [How to run the pipeline?](#How-to-run-the-pipeline?)

> [!Note]
> If some part of this pipeline is not working for you, please let us know by raising a GitHub issue here: [Raise an issue](https://github.com/SziKayLeung/LRPipeline/issues)

<br>

## Installing Conda
If you already have conda installed, make sure it is up to date by running 
```
conda update conda --dry-run
``` 

To update conda to the newest stable version, run 
```
conda update -n base -c defaults conda
```

If you do not have conda (i.e. running the above returned ```conda command not found```), here is how to install it:

```
mkdir -p ~/miniconda3
wget https://repo.anaconda.com/miniconda/Miniconda3-latest-Linux-x86_64.sh -O ~/miniconda3/miniconda.sh
bash ~/miniconda3/miniconda.sh -b -u -p ~/miniconda3
rm ~/miniconda3/miniconda.sh
export PATH="$HOME/miniconda3/bin:$PATH"
```
> [!Note]
> ```~``` represents your home folder, so that is where conda will be installed. If you want to change the location, replace ```~``` and ```$HOME``` with your wanted file path.

<br>

## Setting up LRPipeline

Next, you will need to clone this git repository. First, move into your project directory using ```cd <Path to project directory>```. 

To clone this git repo and set up the conda environment run:
```
git clone https://github.com/SziKayLeung/LRPipeline.git
cd LRPipeline
conda env create -f lrp.condaEnv.yml
source activate lrp
cd ..
```

Not all the software needed can be installed with conda, you will also need to run the following blocks of code:

Install TranscriptClean
```
git clone https://github.com/mortazavilab/TranscriptClean.git
cd TranscriptClean
pip install -e .
cd ..
```

Clone the LOGen repo
``` 
git clone https://github.com/SziKayLeung/LOGen.git
export LOGEN_ROOT=<Path to project directory>/LOGen
```
Install SQANTI3
```
conda deactivate
wget https://github.com/ConesaLab/SQANTI3/releases/download/v5.5/SQANTI3_v5.5.zip
mkdir sqanti3
unzip SQANTI3_v5.5.zip -d sqanti3 
rm SQANTI3_v5.5.zip
cd sqanti3
conda env create -f SQANTI3.conda_env.yml
cd ..
```

Due to changes in SQANTI3's dependencies, you have had to create two conda environments. The pipeline will runs all but squanti in the ```lrp``` environment, but will switch to the ```sqanti3``` environment to run that step of the pipeline.

<br>

## How to run the pipeline?

Once you've installed all the software needed to run the pipeline, you are now ready to [run the pipeline](https://github.com/SziKayLeung/LRPipeline/wiki/How-to-run-the-pipeline)