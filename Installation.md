<!--- TOC START -->
## Table of Contents

   1. [Main workflow and dependencies](#main-workflow-and-dependencies)
   2. [Additional dependencies](#additional-dependencies)
   
<!--- TOC END -->

## Main workflow and dependencies

start by cloning the latest version of this github repository:

```
git clone https://github.com/egluckthaler/starfish.git
cd starfish/
```

then use conda to install other dependencies into a new, dedicated environment:

```
conda env create --file starfish.yml
```

activate the new conda environment anytime you want to use starfish:

```
conda activate starfish
```

starfish uses a customized version of ```cnef``` by \([Ayad et al. 2017](https://pubmed.ncbi.nlm.nih.gov/30423090/)

download CNEFinder and remove unnecessary test data:

```
git clone https://github.com/lorrainea/CNEFinder.git
cd CNEFinder/
rm -r Experiments/
```

replace cnef.cc with a custom version and pre-install libraries:

```
rm cnef.cc
cp ../scripts/cneff.cc .
./pre-install.sh
```

If using a linux machine, compile CNEFinder as follows:

```
make -f Makefile
```

If using Mac OS, compile CNEFinder as follows:

```
brew install gcc --without-multilib
make -f Makefile_M
```

finally, add the following lines to your $HOME/.bash_profile:

```
export PATH=$PATH:$HOME/starfish/
export PATH=$PATH:$HOME/starfish/CNEFinder/
```

starfish comes with a command auto-completion, which can be activated by adding these additional lines to your $HOME/.bash_profile:

```
if [ -f $HOME/starfish/util/bash-completion.sh ]; then
    source $HOME/starfish/util/bash-completion.sh
fi
```

## Additional dependencies

The R package `gggenomes` is used in some visualization commands and can be installed by visiting [the gggenomes github page](https://github.com/thackl/gggenomes)
