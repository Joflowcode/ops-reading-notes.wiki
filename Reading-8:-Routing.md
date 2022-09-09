Routing

Reading

[VirtualBox Network Settings Guide](https://www.nakivo.com/blog/virtualbox-network-setting-guide/)

This was a useful guide breaking down all the Virtual Box settings. 

These are the Virtual Box network setting options:

(Also to note, all the commands can be managed with the command "VBoxManage modifyvm" )

* Not Attached
* NAT
* NAT Network
* Bridged Adapter
* Internal Network
* Host-Only Adapter
* Generic Driver


Each Virtual Box can have up to 8 Nics (network adapters) which was new information for me because in the VirtualBox Gui there is only 4 tabs in Network adapter settings. But you can configure 8 via command line.


##### Types of Virtual Adapters

There are 6 types in VirtualBox.

The one I've noticed is Intel PRO/1000 MT Desktop (82540EM), which makes sense as it works great with any older versions of Windows (Vista and up), and most of Linux distributions. Haven't come across a Linux distribution it doesn't work for, but good to know there may be exceptions for it.

Another one I wanted to note to remember was Intel PRO/1000 MT Server (82545EM). Per article "This adapter model is useful to import OVF templates from other platforms and can facilitate import process."

Nice information to keep in mind when importing and if any issues pop up.

The other ones are AMD PCnet-PCI II (Am79C970A), which is based on AMD chips. Good for older Window systems.

The next is "AMD PCnet-FAST III (Am79C973). This virtualized network adapter is supported by almost all guest operating systems that can run on VirtualBox. GRUB (the boot loader) can use this adapter for network boot. Similarly to the previous network adapter, this one is based AMD chip."

And lastly "Paravirtualized Network Adapter (virtio-net) is a special case. Instead of virtualizing networking hardware that is supported by most operating systems, a guest operating system must provide a special software interface for virtualized environments"

 

Videos
[Network Topologies](https://www.professormesser.com/network-plus/n10-008/n10-008-video/network-topologies-5/)

[Routing Technologies](https://www.professormesser.com/network-plus/n10-008/n10-008-video/routing-technologies-n10-008/)

[Dynamic Routing](https://www.professormesser.com/network-plus/n10-008/n10-008-video/n10-008-dynamic-routing/)

[Network Switching Overview](https://www.professormesser.com/network-plus/n10-008/n10-008-video/network-switching-overview-n10-008/)