You will only need to do this once per cluster. If you are on CMS Connect, remember that files on the /local-scratch disk will be removed if they are unused for 30 days.

1. Log into CMS Connect (replace [username] with your CMS Connect username):
    ```bash
    ssh [username]@login-el7.uscms.org
    ```
2. Make a working directory:
    ```bash
    mkdir -p /scratch/`whoami`/; cd /scratch/`whoami`/
    ```
3. Follow the SVJProduction installation [instructions](https://github.com/cms-svj/SVJProduction?tab=readme-ov-file#setup), being sure to install all the HLT releases:
    ```bash
    wget https://raw.githubusercontent.com/cms-svj/SVJProduction/Run2_UL/setup.sh
    chmod +x setup.sh
    ./setup.sh -t
    cd CMSSW_10_6_29_patch1/src
    cmsenv
    cd SVJ/Production
    ```
4. Get a grid proxy
    ```bash
    voms-proxy-init -voms cms --valid 168:00
    ```
5. Check that the grid proxy can be found:
    ```bash
    echo $X509_USER_PROXY
    ```
    If this command doesn't print any output, do the following:
    ```bash
    mkdir -p ~/tmp
    export X509_USER_PROXY=~/tmp/x509up
    ```
    then repeat step 4. You may want to put the line `export X509_USER_PROXY=~/tmp/x509up` in your `.bashrc` or `.bash_profile`.

## FAQs ##
### What if I've already setup my CMSSW release and now there are updates to the SVJProduction and/or CondorProduction software? ###
This can happen occasionally due to bug fixes or new features. In order to update an existing software stack, run the following commands:
```bash
cd ${CMSSW_BASE}/src/Condor/Production/
git pull origin master
cd ${CMSSW_BASE}/src/SVJ/Production/
git pull origin Run2_UL
cd ${CMSSW_BASE}/src/
scram b -j 8
cd ${CMSSW_BASE}/src/SVJ/Production/batch
```

For consistency, you should repeat this process for any HLT releases in use (found in `${CMSSW_BASE}/../HLT`).

Remember to remake and store the CMSSW tarball using `checkVomsTar.sh` so that the jobs pick up the new software. More information about this command can be found in [[Prepare and Submit Jobs]] (step 3).