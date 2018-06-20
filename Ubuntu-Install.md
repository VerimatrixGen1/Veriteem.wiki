# Install Veriteem Python Package
The Veriteem Ledger techology solution is distributed as a python package, and is installed with pip3.  pip3 is included in the Python3 distribution installed
on the Ubuntu system.  Python3 is installed by default on Ubuntu 17.10.  If you are using an earlier version of Ubuntu, google "install python3 Ubuntu" to find installation
instructions for the various version of Ubuntu.

As in all python packages if you use "su pip3 install veriteem", the veriteem python package will be installed in /usr/local/lib/python3.X/dist-packages/veriteem.
If you use "pip3 install veriteem", the package will be installed in your home directory/.local/lib/python3.X/sitepackages/veriteem.

When using "su pip3 install ..." you are installing the package for all users of the system.  Without the "su" option you are installing for your login account's use.

Using the "su" option requires that your account has adminstrator privileges, or that you know the root password to the server.


# Configuring the Veriteem Ledger system
After installing Veriteem on your system, you must create the Veriteem Ledger node that will run the distributed ledger blockchain application.
This is done with the VeriteemConfig.py program.  This program will setup up the node instance data needed by the Ethereum blockchain and start the miner
application that synchronizes with the ledger blockchain and provides your service with access to the ledger's data.

To run the program configure and start the services, enter the following into a terminal prompt on your Ubuntu server:

* VeriteemConfig.py -t

You will be prompted for the directory in which you want your Veriteem node created:

*  What directory should Veriteem reside in? [/home/ubuntu/Veriteem] : 

This is the directory where the ledger configuration and optionally the ledger data will be kept. If you are going to keep the configuration and database files together, 
enter a location where there is adequate storage.  The current directory is displayed/selected by default.

Next you will be promted if you want to use Generic Defaults to configure the ledger.  If this is the first time you are creating the node, select Y.  If you have
created a ledger at this location in the past, you can use the defined configuration values already specified by not selecting the Generic Defaults.

* Use Generic Defaults? [Y] :


Next you will be prompted for the BootNode to use. The BootNode is a service that aids nodes running the ledger technology to find each other.
By default the BootNode identifier for the Veriteem Ledger bootnode server is displayed.  This is a publically accessible server that provides peer lookups for the
Ethereum blockchain the Veriteem Ledger Technology service uses. You are free to configure a BootNode independently, which is advisable for test environments.  

Refer to Ethereum documentation for the details of setting up a bootnode.

* BootNode [enode://09499761.....@34.199.143.211:60303] :

Next you are prompted for the GethData Directory, which is the directory where the Ledger Database files and the logfiles are stored.  You can select the default
shown or enter a directory of your choice.  This should be a location with adequate space to hold the ledger database files.

* GethData Dir [/home/ubuntu/ComplianceLedger/GethData]:


The Keystore directory is the location where you Ethereum Wallet is located, or can be the directory where you load the ethereum account files that are used for
authorizations on accessing data in the ledger.

* Keystore Dir [/home/ubuntu/ComplianceLedger/KeyFile]:


Next you will be prompted for whether you want to create an account, or use an existing one.  If you select to use a new account, you will provide a password, and
you need to store this password in a safe place to use the account.  If you select to use an Other account, enter the account number, and you will be queried for 
the password for this account.


# Build Compliance Geth
* `mkdir Compliance`
* `cd Compliance`
* `git clone https://github.com/ethereum/go-ethereum.git`
* `git clone https://github.com/VerimatrixGen1/ComplianceLedger.git`
* `cd go-ethereum`
* `cp ../ComplianceLedger/evm.go core/vm/evm.go`
* `cp ../ComplianceLedger/udp.go p2p/discover/udp.go`
* `make all`
* `sudo cp build/bin/geth /usr/lib/go-1.9/bin/.`


# User Chain Init
* `cd ~/Compliance`
* `mkdir KeyFile`
* * Copy wallet if saved from importing from another instance.  Otherwise the LedgerConfig.py script will create an wallet file in this directory
* `cd ~/Compliance/ComplianceLedger`
* `python3 LedgerConfig.py`
* * Use Generic Default (Y):
* * * If the environment has already been sourced, then you can import the system settings instead of using the defaults.  For new installs, select Y.
* * System Type
* * * This allows for the selection of either Ethereum/Permissioned, Ethereum/Open, Quorum/Permissioned
* * Blockchain Directory
* * * This should be the absolute directory in which the blockchain repository has ben checked out.
* * BootNode
* * * This is the address of the boot node.  (Note the port numbers and verify that the miner has this port open)
* * GethData Dir
* * * Location of Geth Data.
* * Keystore directory
* * * This is the directory in which the InitGet script will copy the keyfiles into the Geth keystore folder.
* * Create Account
* * * Select Y if there are no keyfiles in the Keystore directory.  If the system has been previously set up, the current account in use is displayed, and you can use it or create a new one.  You will be prompted for a password, which you need to remember that will be associated with the created account
* `python3 InitGeth.py`
* `python3 StartMiner.py`

# Install contract repositories
* `cd ~/Compliance`
* `git clone https://github.com/VerimatrixGen1/ZigBeeDeviceCompliance.git`
* `git clone https://github.com/VerimatrixGen1/ModelInfo.git`
* `git clone https://github.com/VerimatrixGen1/DeviceSecurity.git`

# Attach to Geth and verify operation
* `cd ~/Compliance/ComplianceLedger`
* `python3 AttachGeth.py`
* `admin.peers.length`
* * return value should be greater than 0
* `eth.coinbase`
* * return value should be the account used in the LedgerConfig script
* `ZNMHF1 = '{"Cert":"ZigBee3","Name":"Acme","Model":"Boomerang","HwVer":"1.0","FwVer":"1.0"}'`
* `loadScript("LoadZigBee.js")`
* `ZigBee.ReadFamily(ZNMHF1)`
* * ["0x425fd133b04814563267cec46e360ef33a106f28", true, 0, "0x425fd133b04814563267cec46e360ef33a106f28"]
* `ZigBee.Read("0x425fd133b04814563267cec46e360ef33a106f28")`
* * ["0x6270d0914e22fa7f8fb48942b8b3c663f412b2e8", "0xa8f77fc608378ed9961d71ac34fe23279a7c21e1", "0/0/0", "{\"Name\":\"Acme\",\"Model\":\"Boomerang\",\"HwVer\":\"1.0\",\"FwVer\":\"1.0\",\"Sku\":\"1111\",\"ApplicationType\":\"ZigBee 3.0\",\"ApplicationTypeVer\":\"1.0\",\"TechCategory\":\"ZigBee 3.0\",\"TechSubCategories\":[\"Temperature Sensor (Home)\"],\"ParentFuncCategories\":[\"Energy Efficiency\"],\"FuncSubCategories\":[\"Thermometer\",\"Temperature Sensor (Home)\",\"Simple Sensor\",\"Sensor\",\"Energy Efficiency\"],\"CertId\":\"ZIG1111\",\"CertDate\":\"1/1/2018\"}", true, "0x0000000000000000000000000000000000000000"]
* `ModelInfo.Read("0xa8f77fc608378ed9961d71ac34fe23279a7c21e1")`
* * ["{\"Name\":\"Acme\",\"Model\":\"Boomerang\",\"HwVer\":\"1.0\",\"CompanyURI\":\"www.acme.com\",\"MfgCert\":\"-----BEGIN CERTIFICATE-----MIIDSjCCAjKgAwIBAgIQRK+wgNajJ7qJMDmGLvhAazANBgkqhkiG9w0BAQUFADA/MSQwIgYDVQQKExtEaWdpdGFsIFNpZ25hdHVyZSBUcnVzdCBDby4xFzAVBgNVBAMTDkRTVCBSb290IENBIFgzMB4XDTAwMDkzMDIxMTIxOVoXDTIxMDkzMDE0MDExNVowPzEkMCIGA1UEChMbRGlnaXRhbCBTaWduYXR1cmUgVHJ1c3QgQ28uMRcwFQYDVQQDEw5EU1QgUm9vdCBDQSBYMzCCASIwDQYJKoZIhvcNAQEBBQADggEPADCCAQoCggEBAN+v6ZdQCINXtMxiZfaQguzH0yxrMMpb7NnDfcdAwRgUi+DoM3ZJKuM/IUmTrE4Orz5Iy2Xu/NMhD2XSKtkyj4zl93ewEnu1lcCJo6m67XMuegwGMoOifooUMM0RoOEqOLl5CjH9UL2AZd+3UWODyOKIYepLYYHsUmu5ouJLGiifSKOeDNoJjj4XLh7dIN9bxiqKqy69cK3FCxolkHRyxXtqqzTWMIn/5WgTe1QLyNau7Fqckh49ZLOMxt+/yUFw7BZy1SbsOFU5Q9D8/RhcQPGX69Wam40dutolucbY38EVAjqr2m7xPi71XAicPNaDaeQQmxkqtilX4+U9m5/wAl0CAwEAAaNCMEAwDwYDVR0TAQH/BAUwAwEB/zAOBgNVHQ8BAf8EBAMCAQYwHQYDVR0OBBYEFMSnsaR7LHH62+FLkHX/xBVghYkQMA0GCSqGSIb3DQEBBQUAA4IBAQCjGiybFwBcqR7uKGY3Or+Dxz9LwwmglSBd49lZRNI+DT69ikugdB/OEIKcdBodfpga3csTS7MgROSR6cz8faXbauX+5v3gTt23ADq1cEmv8uXrAvHRAosZy5Q6XkjEGB5YGV8eAlrwDPGxrancWYaLbumR9YbK+rlmM6pZW87ipxZzR8srzJmwN0jP41ZL9c8PDHIyh8bwRLtTcm1D9SZImlJnt1ir/md2cXjbDaJWFBM5JDGFoqgCWjBH4d1QB7wCCZAA62RjYJsWvIjJEubSfZGL+T0yjWW06XyxV3bqxbYoOb8VZRzI9neWagqNdwvYkQsEjgfbKbYK7p2CNTUQ-----END CERTIFICATE-----\"}", 2]
* `DeviceSecurity.Read("0xa8f77fc608378ed9961d71ac34fe23279a7c21e1",0)`
* * ["{\"ietf-mud:mud\": {\"mud-version\": 1,\"mud-url\": \"https://bms.example.com/.well-known/mud/lightbulb2001\",\"last-update\": \"2018-01-24T16:08:58+01:00\",\"cache-validity\": 48,\"is-supported\": true,\"systemSecurity\": \"The BMS Example Lightbulb\",\"from-device-policy\": {\"access-lists\": {\"access-list\": [{\"name\": \"mud-61898-v6fr\"}]}},\"to-device-policy\": {\"access-lists\": {\"access-list\": [{\"name\": \"mud-61898-v6to\"}]}}},\"ietf-access-control-list:access-lists\": {\"acl\": [{\"name\": \"mud-61898-v6to\",\"type\": \"ipv6-acl-type\",\"aces\": {\"ace\": [{\"name\": \"cl0-todev\",\"matches\": {\"l3\": {\"ipv6\": {\"ietf-acldns:src-dnsname\": \"service.bms.example.com\",\"protocol\": 6}},\"l4\": {\"tcp\": {\"ietf-mud:direction-initiated\": \"from-device\",\"source-port-range-or-operator\": {\"operator\": \"eq\",\"port\": 443}}}},\"actions\": {\"forwarding\": \"accept\"}}]}},{\"name\": \"mud-61898-v6fr\",\"type\": \"ipv6-acl-type\",\"aces\": {\"ace\": [{\"name\": \"cl0-frdev\",\"matches\": {\"l3\": {\"ipv6\": {\"ietf-acldns:dst-dnsname\": \"service.bms.example.com\",\"protocol\": 6}},\"l4\": {\"tcp\": {\"ietf-mud:direction-initiated\": \"from-device\",\"destination-port-range-or-operator\": {\"operator\": \"eq\",\"port\": 443}}}},\"actions\": {\"forwarding\": \"accept\"}}]}}]}}", "{\"s1691\":{\"sec3a1AIaa_NIST_Defects\":\"NA\",\"sec3a1AII_Upgradable\":\"True\",\"sec3a1AIIIaa_NonDepricatedCommunicationProtocol\":\"True\",\"sec3a1AIIIbb_NonDepreciatedEncryption\":\"True\",\"sec3a1AIIIcc_NonDepricatedInterconnection\":\"True\",\"sec3a1AIV_NoHardCodedCredentials\":\"True\",\"sec3a1Eii_AnticipatedEndingSecuritySupprotDate\":\"1/1/2020\"}}", "1.0", "www.acme.com/0x425fd133b04814563267cec46e360ef33a106f28/image.zip"]












