## **Step-by-Step Guide: Install Splunk on Ubuntu Server (Main Splunk Server)**
#### **Step 1: Install Splunk on Main Server**
 1.  Download and install Splunk Enterprise:
  ```
  wget -O splunk-9.4.0-6b4ebe426ca6-linux-amd64.deb "https://download.splunk.com/products/splunk/releases/9.4.0/linux/splunk-9.4.0-6b4ebe426ca6-linux-amd64.deb"
  sudo dpkg -i splunk-9.4.0-6b4ebe426ca6-linux-amd64.deb
  cd /opt/splunk/bin
  sudo ./splunk start
  ```
2. Make splunk accesible via internet (optional)
```
  vim /opt/splunk/etc/splunk-launch.conf
  SPLUNK_BINDIP=0.0.0.0 //add this
```
3. Add port 8000 in firewall
   ```
   ufw allow 8000/tcp
   ```
4. Access Splunk via the web interface:
  ```
  http://<Splunk_Server_IP>:8000
```
