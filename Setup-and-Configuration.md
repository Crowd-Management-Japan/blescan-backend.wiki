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
