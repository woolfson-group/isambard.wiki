The installation process is relatively involved, but we're hoping to develop a "one click" install method soon. If you get stuck during the installation process, please contact us through [Gitter](https://gitter.im/woolfson-group/isambard).

## 1. Install Python 3

Download and install the [Anaconda Python distribution](https://www.continuum.io/downloads).

## 2. Download and Install a C Compiler

Download and install [Visual Studio Community Edition](https://www.visualstudio.com/vs/), make sure that you select the "Visual C++" tools, in fact that's all you need so you can uncheck all the other install options to save disk space.

## 3. Download the Dependencies

ISAMBARD uses a couple of bits of existing software, most importantly Scwrl4 and DSSP.

### Core Dependencies

#### SCWRL4

You need sign up for a license for SCWRL4 (free for non-profits) by filling in the licensing information [here](http://dunbrack.fccc.edu/scwrl4/license/index.html). You'll be sent a link to download SCWRL by email, download the Windows installer and follow the instructions.

#### DSSP

Download and `*win32.exe` binary from [here](http://swift.cmbi.ru.nl/gv/dssp/) and put it somewhere easy to find. This doesn't need to be installed, it'll run as is.

### Optional Dependencies

1. [Reduce](http://kinemage.biochem.duke.edu/software/reduce.php)

## 4. Download ISAMBARD

Download ISAMBARD through GitHub either by:

1. Downloading the most current release from [here](https://github.com/woolfson-group/isambard/releases).
1. Cloning with a Git client (recommended if you are planning to do any development).

The last step is to add the parent directory to the Python path. Do this by navigating environmental variables pane:

`My Computer > Properties > Advanced System Settings > Environment Variables`

Then under system variables create a new Variable called `PYTHONPATH` and add the folder for that **contains** your ISAMBARD folder i.e. if your ISAMBARD folder is in `C:\Users\**YourUsername**\code\isambard` add **just the parent folder** (`C:\Users\**YourUsername**\code`) as the value.

## 5. Run `configure.py`

Start the anaconda prompt and run `pip install readline`. Navigate your ISAMBARD folder, then run type `python configure.py` and follow the instructions for setting up ISAMBARD. It will ask for paths to:

1. SCWRL4, which is by default `C:\FCCC\Scwrl4\Scwrl4.exe`.
2. DSSP, which is just a path to the binary you downloaded, so if you put the file in `C:\Users\**YourUsername**` then enter `C:\Users\**YourUsername**\dssp-**VersionNumber**.win32.exe`.
3. Other optional dependencies, just give it the path to the executable. If in doubt, just skip it.

If you get stuck at some point with the configure file run `python configure.py -h`.

That should be you finished setting up, you can run `python -m unittest discover unit_tests/. -v` from your ISAMBARD folder to test your install. If everything was successful, you should be able to `import isambard` in Python.