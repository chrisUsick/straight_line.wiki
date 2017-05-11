# Getting started

## 1. Fork and clone repo
The repo is found on github at <https://github.com/chrisUsick/straightline-php-starter>.
Fork the repo and then clone your fork.

## 2. Setup and Run initialization tasks
Run the following commands to get straightline installed and to provision a vagrant virtual machine.

 - Ensure you have a recent version of Ruby (2.2.3+ has been tested) and vagrant installed
 - Install Bundler if you haven't already: `gem install bundler`
 - Now provision a VM by running the straightline provision task: `rake sl:provision`
 - You're done! You can access the box with `vagrant ssh`

## 3. Deploy code to vagrant virtual machine
The vagrant box you deployed in the last step is set up like an actual server, not a development environment. As such, we can deploy our code to it just like we'd deploy to a production server.

 - Get the IP of the VM: `vagrant ssh -c "ifconfig"`
   - There may be more than 1 network interface listed
   - To determine the right IP address use the IP address that you can ping: `ping <ip address>`
   - Note: Don't try `ping 127.0.0.1` That will ping your own computer!
 - Deploy Your code: `rake sl:deploy IP=172.28.128.3` (remember to replace the IP address with the one you found)
 - test your code: `curl 172.28.128.3/index.php` or visit the page in your browser (Replace IP address with yours)

# Background

Now that you see how Straightline works you may want to learn about how straightline works and how to extend it.  

Documentation is [here](https://github.com/chrisUsick/straight_line). 
The [recipes](https://github.com/chrisUsick/straight_line/wiki#recipes) will give you a hands on idea of how to use and extend straightline.