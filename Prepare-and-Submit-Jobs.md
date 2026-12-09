1. Log into CMS Connect and go to your working area, inside the RHEL7 container (replace [username] with your CMS Connect username):
    ```bash
    ssh [username]@login-el7.uscms.org
    cmssw-el7 --env "PERL5LIB=" --bind `readlink -f $HOME` --bind /scratch --bind /ospool --bind /cvmfs -- /bin/bash
    cd /scratch/`whoami`/CMSSW_10_6_29_patch1/src/
    cmsenv
    cd SVJ/Production/batch
    ```
    (If `condor` commands are not working, you may need to use `/bin/bash -l` at the end of the `cmssw-el7` command.)

<details>
<summary>Boosted search:</summary>

2. Get a grid proxy (lasts for 7 days by default, then you must renew it), make a CMSSW tarball, and copy it to EOS:
    ```bash
    ./checkVomsTar.sh -i root://cmseos.fnal.gov//store/user/lpcdarkqcd/boosted/signal_production_3Dscan/`whoami`
    ```

3. Prepare and submit the assigned jobs:
    ```bash
    /scratch/pedrok/boostedProduction/prodconfig.sh
    ```
    Submitting jobs on CMS Connect may be slow. Do not worry if it takes longer than you expect.
</details>

<details>
<summary>t-channel search:</summary>

2. Get a grid proxy (lasts for 7 days by default, then you must renew it), make a CMSSW tarball, and copy it to EOS:
    ```bash
    ./checkVomsTar.sh -i root://cmseos.fnal.gov//store/user/lpcdarkqcd/tchannel_UL/signal_production_2Dscans/`whoami`
    ```

3. Prepare and submit the assigned jobs:
    ```bash
    /scratch/pedrok/tchanProductionExt/prodconfigt_ext.sh
    ```
    Submitting jobs on CMS Connect may be slow. Do not worry if it takes longer than you expect.
</details>

<details>
<summary>scouting search:</summary>

2. Get a grid proxy (lasts for 7 days by default, then you must renew it), make a CMSSW tarball, and copy it to EOS:
    ```bash
    ./checkVomsTar.sh -i root://cmseos.fnal.gov//store/user/lpcdarkqcd/scouting_UL/signal_production_2Dscans/`whoami`
    ```

3. Prepare and submit the assigned jobs:
    ```bash
    /scratch/pedrok/scoutingProduction/prodconfig_scouting.sh
    ```
    Submitting jobs on CMS Connect may be slow. Do not worry if it takes longer than you expect.
</details>
