Download
: https://www.sophos.com/en-us/products/free-tools/sophos-antivirus-for-linux.aspx
tar 
- tar -xzvf sav-linux-free-9.tgz
- ./sophos-av/install.sh 
- Y (accept license)
- /opt/sophos-av
- Y (on-access scanning)
- Sophos to autoupdate (s)
- free (f)
- Proxy (N)


./sophos-av/install.sh --acceptlicense --instdir=/opt/sophos-av --enableOnAccess=true --sophos --update-type=s --update-source-username=FAVLvRQL133F0 --update-source-password=k5va9rpkv5i --extra-options="--preferFree" --automatic --enableOnBoot=True

The credentials are fetched from https://amicreds.sophosupd.com/freelinux/creds.dat


Notes:
■ To run an on-demand scan of the computer, type:
savscan /


