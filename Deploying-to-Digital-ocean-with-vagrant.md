# Deploying to Digital ocean with vagrant

This recipe will add deployment to Digital Ocean to the [Straightline PHP Starter](https://github.com/chrisUsick/straightline-php-starter).  

## 1. Modify Vagrantfile

Update the `Vagrantfile` to contain the following: 

```ruby
Vagrant.configure("2") do |config|
  config.vm.box = "ubuntu/xenial64"
  config.vm.network "private_network", type: "dhcp"
  config.vm.provision 'shell', path: 'scripts/vagrant-provision.sh'
  config.vm.synced_folder ".", "/vagrant", disabled: true, type: 'rsync'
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

## 4. Deploy to Droplet
First modify the `scripts/deploy.sh` script as follows:  

```bash
#! /usr/bin/env bash

if [ -z "$PROVIDER" ]; then
    PROVIDER=virtualbox
fi

if [ "$PROVIDER" = "virtualbox" ] ; then 
  SSH_KEY=.vagrant/default/virtualbox/private_key
  $USER=ubuntu
else
  SSH_KEY=~/.ssh/id_rsa
  USER=root
fi
scp -r -i $SSH_KEY web/* $USER@$IP:/var/www/html
```

The vagrant digital ocean plugin uses the `root` user instead of ubuntu. Also, since you configured Vagrant to use your private key, when deploying to digital ocean you must use it.

Next, you need to get the IP address of the digital ocean droplet. Do this by running   

```bash
vagrant ssh-config
```
The IP address will be in the `HostName` field.

Now you are ready to deploy to the droplet: 

```bash
rake sl:deploy IP=<the IP address> PROVIDER=digital_ocean
```

After the command completes try going to `http://<IP of droplet>/index.php`.  If you get the Hello World page then it worked.

## Troubleshooting

If something isn't working, generally what you can do is try running the scripts individually and see if they provide any insight. 
Note: This recipe assumes a basic knowledge of vagrant to complete. Vagrant can have some inconsistent platform specific requirements. It is beyond the scope of this recipe to cover **all** configuration issues. 