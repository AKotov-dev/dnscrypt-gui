DNSCrypt-GUI - GUI for managing the dnscrypt-proxy server
--
**Announcement:** Starting with `dnscrypt-gui-v1.1` - switching to self-contained RPM/DEB packages. If `dnscrypt-proxy` is currently installed `from the repository`, remove it to avoid conflicts! On Ubuntu-like systems, port 53 may be in use. Either change the dnscrypt-proxy port or finally throw out systemd-resolved.

**RPM dependencies**: systemd, libcap-utils, gtk2  
**DEB dependencies:** systemd, libcap2-bin, libgtk2.0-0

+ /opt/dnscrypt-gui - *dnscrypt-gui directory + sources*
+ /etc/systemd/user/dnscrypt-proxy.service - *startup service*
+ ~/.config/dnscrypt-gui/dnscrypt-gui.conf - *dnscrypt-gui configuration*
+ ~/.config/dnscrypt-gui/dnscrypt-proxy.toml - *dnscrypt-proxy configuration*
+ ~/.config/dnscrypt-gui/public-resolvers.md - *up-to-date resolver list and signature*

Starting with **v1.6**, DNS forwarding rules for specified domains have been added ("bypass" button). This prevents blocks from government websites that require a sovereign (national) DNS. If you don't need forwarding rules and want to encrypt all DNS traffic, simply delete these rules.  
  
![](./Screenshot3.png)  
  
![](./Screenshot7.png)  
  
**Motivation for the switch self-contained RPM/DEB packages**
----
On different Linux systems, `dnscrypt-proxy` packages are built with different startup services: Fedora has one, LUbuntu-22.04 has two (including a socket, which needs to be disabled before stopping `dnscrypt-proxy` and generally monitored), and LUbuntu-25.04 has three services (I haven't specified the purpose of the third, as using this useful tool with two services is quite problematic). Accordingly, the decision was made to throw out everything unnecessary and build everything necessary, including the GUI.

Now the `dnscrypt-proxy` package is **no longer needed** in the system (if installed, remove it immediately, it will only ruin everything), **nor are root privileges required** to run the service. Just a lightweight GUI, the latest version of `dnscrypt-proxy` from the [developer's GitHub](https://github.com/DNSCrypt/dnscrypt-proxy/releases), and security.

Description
----
`dnscrypt-proxy` encrypts the communication channel between you and the DNS server. Encryption of DNS traffic will protect you from man-in-the-middle (MITM) attacks, in which an attacker is wedged into the communication channel. Now the provider will not be able to freely read and log the history of your work on the Internet.

The `DNSCrypt-GUI` settings are optimal by default. All you need to do is specify the address (127.0.0.1 by default) in your network adapter's DNS settings and start the local proxy server using the `Restart` button. If the server is up, it is automatically put into auto-upload. `Green` indicator - the server is running, `Yellow` - waiting/problem. The `Stop` button stops the server and disables its autoloading.

By clicking on the `Test1 / Test2` links, you can immediately check which DNS servers are used in the system. `DNS Leak Test 2` is more aggressive than `Test1` and can leak your IP unless `WebRTC` is disabled in your browser. Using a WebRTC blocker extension is recommended for better security.

Testing was carried out by the `WireShark` network analyzer and showed high encryption efficiency. Without encryption with the `dns` filter, visited sites are easily and clearly tracked. With encryption enabled, this type of traffic disappears and turns into a chaotic stream of characters. Such encryption does not affect the performance in any way, but it has a positive effect on security.

