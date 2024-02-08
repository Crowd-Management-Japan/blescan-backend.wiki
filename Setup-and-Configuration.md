## Setup

Here are some more detailed information that may be helpful to scientists, who are not that fluent with linux or software in general.  
To mark commands for the command line they will start with a `$` (which has not to be typed in).

The installation process is already described shortly in the main readme file.  
By running `$ ./etc/install.sh` the backend will be installed.
To get an overview over what exactly is happening, here is a step by step explanation.

Here are some more detailed information that may be helpful to scientists, who are not that fluent with linux or software in general.  
To mark commands for the command line they will start with a `$` (which has not to be typed in)

- Cloning the repository  
 execute the command `$ git clone https://github.com/Crowd-Management-Japan/blescan-backend`  
 and then navigate into it `$ cd blescan-backend`

- Creating a python virtual environment (optional)  
  You can do this to keep your python environment clean. With this an isolated environment will be created where all dependencies will be installed.  
  With `$ python -m venv .venv` a virtual environment is created in the `.venv` folder.   
  You can activate it with `$ source .venv/bin/activate`, deactivate with `$ deactivate`.
  After this the `python` and `pip` command will be run in this environment which means that every pip package you install is only available when activating this environment.  
  Note that you _could_ use other virtual environments if you are used to them, but all scripts rely on activating the venv in the `.venv` folder

- Install requirements
  All requirements can be installed by running `$ pip install -r requirements.txt`

- Configure server
  see Configuration section

- Running the Backend
  you can run the server with `$ python blescan.py`  
 or by `$ ./etc/start.sh` which will automatically activate the venv first.


- Make the backend autostart
  Another part in the `install.sh` script, is adding a systemd service.
  There is already a `blescan-backend.service` file present in the `etc/` folder, but it is specific to be run in the home directory of a user called `blescan`.   
  Modify the file, such that in the `[SERVICE]` part `ExecStart` and `WorkingDirectory` match the location of your local installation.  
  After that you can copy it to the systemd folder with `$ sudo cp etc/blescan-backend.service /lib/systemd/system/`.  
  With `$ sudo systemctl enable blescan-backend.service` it will be set to autostart when booting.
  Either reboot or start it with `$ sudo systemctl start blescan-backend.service`


## Configuration

Configuration can be split into two parts: Configuration of the server itself and changing the default configuration of the raspberry blescan.

### Server Configuration

Before starting the server you should edit the file `config.py`. 
It defines the `hostname`, `port` and `IP-address` which will be used to fill up variables when sending to raspberries.  
Hostname `0.0.0.0` makes the server available from the internet.  
`SERVER_IP` should match the IP of the server. Together with `PORT` it is the server url that is saved in the raspberries.

Make sure, that the `PORT` is not already in used, and you open at in the firewall.  
On Linux you can use `ufw` with `$ sudo ufw open <PORT>/tcp`

There are also other values in the config file, but they are not necessary to change when running the backend.  
Refer to the comments in the file for detailed explanation about their effect.
With setting up these values you can run the backend.

#### creating an admin user

The server is basically a simple Flask-API.
To protect some sensitive parts (i.e. changing the configuration of raspberries) you have to log into an admin user first.
To be able to log into an admin user, you will have to create one first.  
After activating the virtual env, run `$ flas --app blescan createadmin`.
Then a prompt for username and password will appear.


### Blescan Installation

You can see and edit `etc/install_script.txt` to change specific parts for the raspberry installation.
This file will be downloaded and executed by raspberries, when requesting the installation script.
It fills in the server url with the in `config.py` specified IP address and port.

### Default blescan config

The file `etc/default_config.ini` is served to the raspberries when requesting the current configuration.  
It contains variables (`$XYZ`) that will be filled with values entered at the configuration page.  
But the interface does not (yet) contain all values. For example `internet_for_counting` is always 1, because we want it to be used everytime when it is available. So is the xbee `port` and `baud_rate` a fixed value and the storage paths are constant aswell. 
Edit these values for your needs.  
For detailed information about the config values see the corresponding entry in the [blescan wiki](https://github.com/Crowd-Management-Japan/blescan) (TODO set correct link).