# Setup


SET VAGRANT_PREFERRED_POWERSHELL=powershell.exe
## Prepare 
### From master node

1. After checkut the project you have to create in `/ansible/setup/vars` with `ansible-vault create local_secret.yml` and the content `ansible_become_password: <PASSWORD>`. 
2.Create in /envrionment/local/ssh/<host> your ssh keys and import in all nodes
## TODO 
 add env vars zo .zshenv
 export  WILDFLY_HOME=~/wildfly

export TLS_SAN=cloud.private
export ENVIRONMENT=dev
export NOMAD_ADDR=https://localhost:4646
export NOMAD_CACERT=/usr/local/share/ca-certificates/cloudlocal/cluster-ca-bundle.pem
export NOMAD_CLIENT_CERT=/etc/opt/certs/nomad/nomad-cli.pem
export NOMAD_CLIENT_KEY=/etc/opt/certs/nomad/nomad-cli-key.pem

export CONSUL_HTTP_SSL=true
export CONSUL_HTTP_SSL_VERIFY=true
export CONSUL_HTTP_ADDR=127.0.0.1:8501
export CONSUL_HTTP_TOKEN=e95b599e-166e-7d80-08ad-aee76e7ddf19
export CONSUL_CACERT=/usr/local/share/ca-certificates/cloudlocal/cluster-ca-bundle.pem
export CONSUL_CLIENT_KEY=/etc/opt/certs/consul/consul-key.pem
export CONSUL_CLIENT_CERT=/etc/opt/certs/consul/consul.pem
$ nomad -autocomplete-install
$ consul -autocomplete-install

### WSL2 or from provisioning node
1. You need at least 2 Ubuntu Vms ( 24.04 ) zu can use vagrant up from vagrant folder for this
2. Adopt your machines under the path ENVIRONMENT un .evrc file

## Preapare after checkout 

### ssh 
Create a folder named ssh in ../environment/local/inventory/ssh and do for master and worker 

-  ssh-keygen -t ed25519 -f ../environment/local/inventory/ssh/<master01|worker01>_rsa -C "admin@amova.eu"```
leave the paraphrase password empty

- chmod for the generated ssh keys. In ansible root folder. 
  - sudo find ../environment/local/inventory/ssh/*/ -type f -name "*" -exec chmod 600 {} +
  - sudo find ../environment/local/inventory/ssh/*/ -type f -name "*.pub" -exec chmod 644 {} +
  - find ../environment/local/inventory/ssh -type d -exec chmod 755 {} +
 

- Import the ssh key public keys to your master01 and worker01
-  The ansible secret refers to {{ lookup('ansible.builtin.env', 'HOME') }}/.config/basic/ansible-vault.yml with the values of `ansible_become_password: <PASSWORD>`.
   ansible_ssh_user_local
- edit the file ansible-vault edit /.config/basic/ansible-vault.yml and add ansible_ssh_user_local: "your user name"
## Install

0. 
1. ansible-playbook 00_basic_setup_playbook.yml  --ask-vault-pass  ( install all os deps )
2. ansible-playbook 01_platform_playbook.yml  --ask-vault-pass. This playbook wilkl fail because of     because of [issue](https://github.com/suikast42/nomadder/issues/165) 
3. ansible-playbook 01_platform_playbook.yml  --ask-vault-pass --extra-vars="uninstall_all=true, update_certificates=true"
    because of [issue](https://github.com/suikast42/nomadder/issues/165)


## Troubleshoot 

### Vagrant not starts 

#### Encountered error: Failed to open TCP connection to 127.0.0.1:9922 (No connection could be made because the target machine actively refused it. - connect(2) for "127.0.0.1" port 9922)

copy the content into a file `utility-fix.reg`
```
Windows Registry Editor Version 5.00

[HKEY_LOCAL_MACHINE\SOFTWARE\WOW6432Node\VMware, Inc.]
"Core"="VMware Workstation"

[HKEY_LOCAL_MACHINE\SOFTWARE\WOW6432Node\VMware, Inc.\VMware Workstation]
"InstallPath"="C:\\Program Files\\VMware\\VMware Workstation\\"
"ProductVersion"="26.0.0.25388281"
```

Adopt your vmware version and double click on that file for making the registry update. 

Restart the vmware utility service. 
