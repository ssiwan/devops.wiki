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
#Added extra files

./sophos-av/./install.sh --acceptlicense --instdir=/opt/sophos-av --enableOnAccess=true --sophos --update-type=s --update-source-username=FAVL85O4BRAY1 --update-source-password=9ufj7pd6zd1 --AllDistros=0 --Source=sophos: --automatic --enableOnBoot=True

* grep -rnw  -e "FAVL85O4BRAY1"  9ufj7pd6zd1
* /opt/sophos-av/etc/savd.cfg
* /opt/sophos-av/bin/savdstatus
* /opt/sophos-av/uninstall.sh
* /etc/init.d/sav-protect restart
* /opt/sophos-av/bin/savconfig query EnableOnStart

 1. Erasing    : gcc-4.8.3-3.20.amzn1.noarch                                                                                                                                                             1/1 
  1. Verifying  : gcc-4.8.3-3.20.amzn1.noarch                                                                                                                                                             1/1 

1.  Removed:
  * gcc.noarch 0:4.8.3-3.20.amzn1   
  * gcc48-4.8.3-9.111.amzn1
  * gcc48   


- name: package sophos
   unarchive:
      src: https://s3-us-west-1.amazonaws.com/files.cwds.io/tools/sophos-av/sav-linux-free-9.tgz
      dest: /tmp/
      remote_src: True



- name: Install components
  yum: pkg={{item}} state=present
  with_items:
     - gcc-4.8.3-3.20.amzn1.noarch
     - gcc48


- name: run command sophos
  ignore_errors: yes
  shell: >
     /tmp/sophos-av/install.sh --acceptlicense --instdir=/opt/sophos-av --enableOnAccess=true --sophos --update-type=s --update-source-username=FAVL85O4BRAY1 --update-source-password=9ufj7pd6zd1 --AllDistros=0 --Source=sophos: --automatic --enableOnBoot=True


- name: Generate sophos etc template
  template:
    src=savd.cfg
    dest=/opt/sophos-av/etc/savd.cfg
    owner=root
    group=root
    mode=0644


- name: restart sophos
  shell: >
     /etc/initcd.d/sav-protect restart


- name: Enable on start
  shell: >
     /opt/sophos-av/bin/savconfig query EnableOnStart

- name: restart sophos
  shell: >
     /etc/init.d/sav-protect restart


ansible-playbook -i inventories/cocina-trn01/hosts.yml deploy-sophos.yml --vault-password-file ~/.ssh/vault.txt -vvv

The log file is stored here: - /opt/sophos-av/log/savd.log
