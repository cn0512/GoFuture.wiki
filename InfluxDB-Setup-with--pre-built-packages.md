InfluxDB v1.5.1
 OS X (via Homebrew)
brew update
brew install influxdb
--------------------------------------------------------------------------------

Docker Image
docker pull influxdb
--------------------------------------------------------------------------------

Ubuntu & Debian 
SHA256: e2fc5e0ece48deff60fe01b5e18c6f05884ad8e7cab3c3399ec333798cd67428
wget https://dl.influxdata.com/influxdb/releases/influxdb_1.5.1_amd64.deb
sudo dpkg -i influxdb_1.5.1_amd64.deb
--------------------------------------------------------------------------------

RedHat & CentOS 
SHA256: aa9a90e6f61c26118f96e8e44c930cd2a51ee0c534cb80286dd5b9f063b92832
wget https://dl.influxdata.com/influxdb/releases/influxdb-1.5.1.x86_64.rpm
sudo yum localinstall influxdb-1.5.1.x86_64.rpm
--------------------------------------------------------------------------------

Windows Binaries (64-bit) 
SHA256: 63fac171d5f940b95ced470133ee20b9fd16bd71fedc1f6a155081a38cef286c
wget https://dl.influxdata.com/influxdb/releases/influxdb-1.5.1_windows_amd64.zip
unzip influxdb-1.5.1_windows_amd64.zip
--------------------------------------------------------------------------------

Linux Binaries (64-bit) 
SHA256: 79d924a0846146f08c608cdb05715d44d374cc7e6ade701992cb6f83d8b37088
wget https://dl.influxdata.com/influxdb/releases/influxdb-1.5.1_linux_amd64.tar.gz
tar xvfz influxdb-1.5.1_linux_amd64.tar.gz
--------------------------------------------------------------------------------

Linux Binaries (64-bit, static) 
SHA256: 6baea803b56feb4e3319b52b701cbb8cac4491c4378c23b6f282dc9d616910e3
wget https://dl.influxdata.com/influxdb/releases/influxdb-1.5.1-static_linux_amd64.tar.gz
tar xvfz influxdb-1.5.1-static_linux_amd64.tar.gz
--------------------------------------------------------------------------------

Linux Binaries (32-bit) 
SHA256: 62b980d1c3449709f3ae9e80ec54410a90193ac26762b19dbb438dba7da39d52
wget https://dl.influxdata.com/influxdb/releases/influxdb-1.5.1_linux_i386.tar.gz
tar xvfz influxdb-1.5.1_linux_i386.tar.gz
--------------------------------------------------------------------------------

Linux Binaries (ARM) 
SHA256: 8ecb41296333411a6fb7e47f4b4ac817564af9e4b72f0206b21f619b81af9850
wget https://dl.influxdata.com/influxdb/releases/influxdb-1.5.1_linux_armhf.tar.gz
tar xvfz influxdb-1.5.1_linux_armhf.tar.gz