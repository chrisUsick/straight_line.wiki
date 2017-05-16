# Deploying to Digital ocean with vagrant

This recipe will add deployment to Digital Ocean to the [Straightline PHP Starter](https://github.com/chrisUsick/straightline-php-starter).  

## 1. Modify Vagrantfile

Update the `Vagrantfile` to contain the following: 

```ruby
Vagrant.configure("2") do |config|
  config.vm.box = "ubuntu/xenial64"
  config.vm.network "private_network", type: "dhcp"
  config.vm.provision 'shell', path: 'scripts/vagrant-provision.sh'
  config.vm.provider :digital_ocean do |provider, override|
    override.ssh.private_key_path = '~/.ssh/id_rsa'
    override.vm.box = 'digital_ocean'
    override.vm.box_url = "https://github.com/devopsgroup-io/vagrant-digitalocean/raw/master/box/digital_ocean.box"
    provider.token = 'YOUR TOKEN'
    provider.image = 'ubuntu-16-04-x64'
    provider.region = 'nyc1'
    provider.size = '512mb'
  end
end
```

Replace `'YOUR TOKEN'` with your digital ocean API token.

## 2. Install the Vagrant digital Ocean plugin. 

```bash
vagrant plugin install vagrant-digitalocean
```

## 3. Provision Droplet

The `provision.sh` script is already set up to deploy to digital ocean or locally. Use the following command:  

```bash
rake sl:provision PROVIDER=digital_ocean
```