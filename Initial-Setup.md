This initial setup will include the network configuration for the centos 7 machine as well as changing the system hostname. This will allow the machine to connect to the network and be able to ping on the outwards interface. 

### Step One: Network Configuration
- Login to the machine with the given credentials. 
- Run the `nmtui` command to access the network configuration, which will show an interface similiar to the one in _figure 3.1_.

![image](https://user-images.githubusercontent.com/45649109/177468715-b4d27911-7ddd-4d46-8463-f8ed8974d7be.png)

- Select the _Edit a Connection_ option and choose the first network. 
- This connection is the LAN connection, which we will need to set a static IP, subnet mask, and DNS and gateway. 
- Configure the network settings listed above and the configuration should look like the following in _figure 3.2_.

![image](https://user-images.githubusercontent.com/45649109/177469175-532c1298-1d3e-41fc-a3d1-eed07b5bfea5.png)

