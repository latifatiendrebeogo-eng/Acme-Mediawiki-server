# Acme-Mediawiki-server
# Built and configured an internal MediaWiki 1.43 wiki on Ubuntu Server 24.04 (Apache, MariaDB, PHP 8.1), managed with Webmin, in a VMware lab network.
This project documents the deployment of an internal company wiki for a fictional organization, Acme.edu. I built an Ubuntu Server 24.04 virtual machine in VMware Workstation with a static IP, then installed and secured the LAMP stack (Apache, MariaDB, PHP 8.1) and MediaWiki 1.43. I managed the server with SSH (PuTTY) and Webmin, and set up DHCP and DNS records on the lab network.

On the wiki itself, I locked down access so only logged-in users can read or edit, created administrator accounts, blocked a former employee's account, and customized the site with a logo, a main page, a news page, an events calendar, and departmental pages with contact tables and network documentation.
