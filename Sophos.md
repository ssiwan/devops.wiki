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

./sophos-av/./install.sh --acceptlicense --instdir=/opt/sophos-av --enableOnAccess=true --sophos --update-type=s --update-source-username=FAVL85O4BRAY1 --update-source-password=9ufj7pd6zd1 --AllDistros=0 --Source=sophos: --automatic --enableOnBoot=True

grep -rnw  -e "FAVL85O4BRAY1"  9ufj7pd6zd1
/opt/sophos-av/etc/savd.cfg
# /opt/sophos-av/bin/savdstatus
/opt/sophos-av/uninstall.sh
/etc/init.d/sav-protect restart
/opt/sophos-av/bin/savconfig query EnableOnStart

 Erasing    : gcc-4.8.3-3.20.amzn1.noarch                                                                                                                                                             1/1 
  Verifying  : gcc-4.8.3-3.20.amzn1.noarch                                                                                                                                                             1/1 

Removed:
  gcc.noarch 0:4.8.3-3.20.amzn1   
gcc48-4.8.3-9.111.amzn1
gcc48   
