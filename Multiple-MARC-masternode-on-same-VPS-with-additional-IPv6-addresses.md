It possible to run several masternodes from one VPS. Each masternode requires its own unique IPv6 address. 
Visit https://www.tunnelbroker.net/ register there and "Create Regular Tunnel",  
Enter Your VPS IPv4 as Endpoint and select any from Available Tunnel Servers.   
Now you get IPv6 tunnel for your VPS and Client IPv6 Address.   

Using Example Configuration select "Debian/Ubuntu" , copy and paste the following into /etc/network/interfaces

`nano /etc/network/interface`

```
auto he-ipv6
iface he-ipv6 inet6 v4tunnel
        address 2001:470:xxxx:xxx::2
        netmask 64
        endpoint xxx.xxx.xxx.xxx
        local yyy.yyy.yyy.yyy
        ttl 255
        gateway 2001:470:xxx:xxx::1

// Add IPv6 addresses

up /sbin/ip -6 addr add dev he-ipv6 2001:470:xxx:xxx::3
up /sbin/ip -6 addr add dev he-ipv6 2001:470:xxx:xxx::4
up /sbin/ip -6 addr add dev he-ipv6 2001:470:xxx:xxx::5
...
```
Now save and exit nano. Hit ctrl + x, then y, then enter.

Restart networking for changes applying

`sudo systemctl restart networking`

Each masternode also requires its own transaction of exactly 1000 MARC, held in the controller wallet.

You only ever need one copy of the programs. One MARC. You can have as many nodes of a coin running on a single vps as you have IP's on that machine.

You only need to duplicate the ".marcoin" folder.

### Here is how you can do it.

First, stop the first masternode.

#### If you stop the wallet of an active masternode, you have only a few minutes to start it again before you lose you place in the queue, and have to restart the masternode. This happens after about 15-20 minutes. So make sure you have time to finish all of these commands before stopping your masternode.

`service marcoin stop`

Then you rename the **.marcoin** folder to **.marcoin01**

`cd`

`mv .marcoin .marcoin01`

Next, copy the **.marcoin01** folder

`cp -r .marcoin01 .marcoin02`

Now you need to edit the **.conf** folder for **.marcoin01**

`nano .marcoin01/marcoin.conf`

You need to check next lines. The first specifies the IP address that this node should use, the second specifies the remote protocol command port to listen to for commands. The rpc port can be any unused port on your vps. Replace the **2001:470:xxx:xxx::3** below with the ip you want to bind to this masternode.

`bind=[2001:470:xxx:xxx::3]`

`externalip=[2001:470:xxx:xxx::3]`

`rpcport=44005`


Now save and exit nano. Hit ctrl + x, then y, then enter.

Now it's time to restart the first wallet. To pass any command to the first wallet now requires that you explicitly state which node you are sending the command to. You must specify the data location, as well as the .conf file location.

So to start the first mn, type: 

`marcoind -datadir=/root/.marcoin01 -config=/root/.marcoin01/marcoin.conf -daemon`

#### As long as you completed the above steps within 15 minutes, you do not need to restart the masternode from the controller wallet.

Now, to set up your second node.

first we need to delete some things from **.marcoin02** that we copied, but don't need.

`cd .marcoin02`

`rm wallet.dat`

`rm marcoin.conf`

`rm backups -r`

Now you can copy **.marcoin02** as many times as you need to. If you have 4 masternodes to set up (and 4 IPs) type:

`cp -r .marcoin02 .marcoin03`

`cp -r .marcoin02 .marcoin04`

Do this for as many masternodes as you plan on setting up on this vps.

Now you need to set up the .conf file for the new masternodes.

`nano .marcoin02/marcoin.conf`

for each of the new **.marcoin** folders, edit the conf files and add the following lines add the conf details, including the IP, and unique RPC port. **Increment the RPC port by one for each of your masternodes**

`rpcport=44006`

`bind=[your ip address]`

`rpcuser=[your rpc user, make it long and complex, but avoid special characters]`

`rpcpassword=[your rpc password, make it long and complex, but avoid special characters]`

Save and exit nano as before: Hit ctrl + x, then y, then enter.

Now you start your new wallets. You need to specify which one you are sending commands to remember.

`marcoind -datadir=/root/.marcoin02 -config=/root/.marcoin02/marcoin.conf -daemon`

`marcoind -datadir=/root/.marcoin03 -config=/root/.marcoin03/marcoin.conf -daemon`

`marcoind -datadir=/root/.marcoin04 -config=/root/.marcoin04/marcoin.conf -daemon`

You will need to give them a few minutes to generate their wallets and catch up to the latest block.

type:

`watch marcoin-cli -datadir=/root/.marcoin02 -config=/root/.marcoin02/marcoin.conf getblockcount`

This will show up as an error about "building wallet" for a while, and then change to teh block count. Once the block count is at the latest block (check [MARC Explorer](http://explorer.marcoin.cc/)) you can move on to the next step.

Exit the "watch" with ctrl + c

Now you need to get the masternode genkey for the new wallets.

`marcoin-cli -datadir=/root/.marcoin02 -config=/root/.marcoin02/marcoin.conf masternode genkey`

Save the string that it returns to notepad

Now stop the second wallet

`marcoin-cli -datadir=/root/.marcoin02 -config=/root/.marcoin02/marcoin.conf stop`

and edit the **.conf** file

`nano .marcoin02/marcoin.conf`

add the lines:

`masternode=1`

`masternodeprivkey=[the key you just saved to notepad]`

save and exit nano.

Do this for as other masternodes as you are setting up today. Each one needs its own unique masternode genkey

Now the second wallet has become a "potential" masternode. start it with :

`marcoind -datadir=/root/.marcoin02 -config=/root/.marcoin02/marcoin.conf -daemon`

and check the status of the masternode with

`watch marcoin-cli -datadir=/root/.marcoin02 -config=/root/.marcoin02/marcoin.conf masternode status`

Once you see it change to "Hot node, waiting for remote activation" you can start the masternode from the local wallet.

After a few minutes, if everything is set up correctly, you should see the VPS change to "Masternode started", a few minutes after that it will show as enabled on the controller wallet.