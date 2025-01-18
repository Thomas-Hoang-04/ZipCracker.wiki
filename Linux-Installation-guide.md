This guide will demonstrate how to install ZipCracker on Linux (Ubuntu)  

**Step 1:** Download the Debian `.deb` file in the Releases section of this repo

**Step 2:** Open a Terminal instance (with `Ctrl+Alt+T` shortcut or through "Show Apps" menu

**Step 3:** Point to your Downloads folder with `cd`. Replace `your_download_folder` with the name of the directory that contains your downloaded files
<pre> cd $HOME/your_download_folder </pre>

**Step 4:** Install ZipCracker with `sudo` privileges using the following command
<pre> sudo dpkg -i zipcracker_1.0.0_amd64.deb </pre>
_Note: You will be prompt for your login password at this step. Please provide it to complete the installation_

**Once the installation complete, close the Terminal and you can then find the App in the "Show Apps" menu**

---

**Uninstall:** To uninstall the app, open the terminal and enter the following command
<pre> sudo dpkg -r zipcracker </pre>
_Note: You will be prompt for your login password at this step. Please provide it to complete the uninstallation_