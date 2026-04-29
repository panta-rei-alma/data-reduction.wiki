# Getting started
### Joining & navigating
The first step is to give Dan Walker your email address that you used to register with Globus. Once added, you will receive an invitation to our `Panta Rei` group. Follow the link and register to join the group. Once this has been approved, you should see `Panta Rei` under the `Groups`. If you navigate the the "Collections" tab, you should see `Panta Rei root`.

To navigate the directories containing Panta Rei data and related products, go to `File Manager > Collection:Panta Rei root > Path:/` and you should see something like this:

<img width="512" height="486" alt="Screenshot 2026-01-16 at 15 57 02" src="https://github.com/user-attachments/assets/0dc775cc-9671-45ec-96d3-b038bd9b407d" />

### Setting up a personal endpoint
In order to download and upload files you need to set up a personal endpoint on the machine that you will be using to inspect/reduce the data. 

#### On Linux 
The installation instructions can be found here: [https://docs.globus.org/how-to/globus-connect-personal-linux/#globus-connect-personal-cli](https://docs.globus.org/how-to/globus-connect-personal-linux/#globus-connect-personal-cli). To summarise, you should run the following from the command line:

`wget https://downloads.globus.org/globus-connect-personal/linux/stable/globusconnectpersonal-latest.tgz`

`tar xzf globusconnectpersonal-latest.tgz`

`cd globusconnectpersonal-x.y.z`

`./globusconnectpersonal`

This will then take you through the steps to log in and set up your personal end point.
If you are doing this over ssh with no GUI available, then you should instead run:

`./globusconnectpersonal -setup --no-gui`

### Connecting your personal endpoint
Your personal endpoint needs to be online any time you want to transfer files to/from the `Panta Rei root` endpoint. This can be done via:

`./globusconnectpersonal &` (GUI)

or

`./globusconnectpersonal -start &` (no GUI)

#### On MacOS

On a Mac, installation, setup, and connection are easy -- simply download the app and follow the instructions: https://docs.globus.org/globus-connect-personal/install/mac/

### Using the Command Line Interface (CLI)
File transfers using Globus can be done via web browser. If you'd prefer to do things directly from the command line, you can install the CLI Python package: [https://docs.globus.org/cli/](https://docs.globus.org/cli/).

# Transferring data
### Using the web browser
_Note: You can do this from any browser on any machine. As long as your personal endpoint it connected, you can use a different machine to submit the transfer request to your endpoint._

To transfer file(s) from the `Panta Rei root` endpoint to your personal endpoint:
* Go to the file manager tab and navigate to the relevant path on `Panta Rei root`
* Select the files or directories you wish to transfer and select "Transfer or Sync to ..." on the right-hand pop-out pane.
    * Note: at the time of writing, only a subset of the 7m + TP cubes are available. These can be found in `/data/group*`
* Select your personal endpoint and the destination directory, then hit the "Start >" button to initiate the transfer request. (In the examples below, my personal endpoint is called `ACES_reduction`.)
* Note that you can transfer multiple files/directories in a single transfer.

<img width="1497" height="700" alt="Screenshot 2026-01-16 at 16 02 45" src="https://github.com/user-attachments/assets/199acdf9-3f15-4075-b68d-66f781123555" />

* You can also do a direct download of a single file at a time (not directories) in the web browser without a personal endpoint by selecting the file and clicking the download button in the right hand pane.

### Using the CLI
You can also transfer files directly from the command line using the CLI. You can find some examples on the [official CLI documentation](https://docs.globus.org/cli/examples/). There are also some examples that we used for ACES, e.g., [here](https://github.com/ACES-CMZ/reduction_ACES/blob/main/aces/retrieval_scripts/globus_cli_template.sh).

### Finding the data you want
Here's a brief guide on directory structure and file naming conventions to find the files you want: https://github.com/panta-rei-alma/data-reduction/wiki/Panta-Rei-file-naming-convention