1. Log into CMS Connect and go to your working area (replace [username] with your CMS Connect username):
    ```bash
    ssh [username]@login-el7.uscms.org
    cd /local-scratch/`whoami`/CMSSW_10_6_29_patch1/src/
    cmsenv
    cd SVJ/Production/batch
    ```

2. Get a grid proxy (lasts for 7 days by default, then you must renew it), make a CMSSW tarball, and copy it to EOS:
    ```bash
    ./checkVomsTar.sh -i root://cmseos.fnal.gov//store/user/lpcsusyhad/SusyRA2Analysis2015/Run2ProductionV20/`whoami`
    ```

3. Prepare and submit the assigned jobs:
    ```bash
    ./scratch/pedrok/boostedProduction/prodconfig.sh
    ```
    Submitting jobs on CMS Connect may be slow. Do not worry if it takes longer than you expect.
