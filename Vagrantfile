Vagrant.configure("2") do |config|

  # config.vm.provision "shell", inline: "apt update"
  
  config.vm.provision "ansible_local" do |al|
  al.install_mode = "apt"
  al.playbook = "time.yml"
end 

  config.vm.define "controle" do |controle|
    controle.vm.box = "shekeriev/debian-12"
    controle.vm.network "private_network", ip: "192.168.56.100"
    controle.vm.network "forwarded_port", guest: 8081, host: 8081
    controle.vm.hostname = "controle"
    controle.vm.provision "ansible_local" do |al|
      al.playbook = "installdocker.yml" 
      al.install_mode = "apt"
    end
    controle.vm.provision "ansible_local" do |al|
      al.playbook = "installjenkins.yml"
      al.install_mode = "apt"
    end 
    controle.vm.provider "virtualbox" do |vb|
      vb.name = "controle"
      vb.memory = "6000"
      vb.cpus = 2
    end
  end
config.vm.define "web" do |web|
    web.vm.box = "shekeriev/debian-12"
    web.vm.network "private_network", ip: "192.168.56.101"
    web.vm.hostname = "web"
    web.vm.provider "virtualbox" do |vb|
      vb.name = "web"
      vb.memory = "512"
      vb.cpus = 2
    end
  end

config.vm.define "db" do |db|
    db.vm.box = "shekeriev/debian-12"
    db.vm.network "private_network", ip: "192.168.56.102"
    db.vm.hostname = "db"
    db.vm.provider "virtualbox" do |vb|
      vb.name = "db"
      vb.memory = "512"
      vb.cpus = 2
    end
  end

end
