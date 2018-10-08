Vou adicionar o passo a passo:

* - Instalação do ansible:

`sudo add-apt-repository ppa:ansible/ansible`

`sudo apt-get install ansible`

* - Instalação do vagrant:

`sudo apt-get install vagrant`

* - Arquivos importantes:

1. ansible.cfg:

`# config file for ansible -- https://ansible.com/`
`[defaults]`

`host_key_checking = False`

`inventory = ./hosts`

`roles_path = ./roles`

1. hosts:

`# This is the default ansible 'hosts' file.`

`[vagrant]`

`samba ansible_ssh_host='192.168.8.21'`

`[vagrant:vars]`

`ansible_user="vagrant"`

`ansible_ssh_private_key_file="~/.vagrant.d/insecure_private_key"`


* - Fazer download da VM:

`ansible-galaxy init syb.samba`

* - Iniciando a VM:

`vagrant init`

* - Teste da VM:

`vagrant up`

`vagrant ssh`

OBS: foi preciso instalar o VirtualBox

* - Configuração da VM:

Vagrantfile:

`Vagrant.configure("2") do |config|`

  `config.vm.define "samba" do |host|`

    `host.vm.box = "debian/stretch64"`

    `host.vm.network :private_network, ip: "192.168.8.21"`

    `config.ssh.insert_key = false # important`

    `host.vm.provider :virtualbox do |v|`

      `v.name = "samba"`

      `v.memory = 512`

      `v.cpus = 1`

      `v.customize ["modifyvm", :id, "--natdnshostresolver1", "on"]`

      `v.customize ["modifyvm", :id, "--ioapic", "on"]`

      `v.customize ["modifyvm", :id, "--natdnsproxy1", "on"]`

    `end`

  `end`

`end`


* - Teste de novo da VM:

`vagrant up`

`vagrant ssh`

* - Se quiser remover (e depois recriar com o `up`):

`vagrant destroy -f`

* - Clonando o projeto:

`git clone https://github.com/uspdev/ansible-role-install-samba.git`

* - Criando o playbook:

playbook.yml:

`- name: instalar samba`

  `become: yes`

  `hosts: samba`

  `vars:`

    `install_samba_version: samba-4.8.2`

  `roles:`

    `- ansible-role-install-samba`



* - Aplicando o playbook:

`ansible-playbook playbook.yml`

