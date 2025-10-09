Applicability of the document: **From release 0.4.0**

## General

This guide aims at helping a new user that just installed the extension finish the setup and start using extension.

If you uses the official [Python extension](https://marketplace.visualstudio.com/items?itemName=ms-python.python)  Python extension and want to make SDV aware of your environment for showing data, read the **"With the official Python extension"** section.

If you are a `uv` user and want the SDV extension manage its own environment, read the **"With uv"** section.

## Acronyms 

SDV = Scientific Data Viewer

## Notes

You can open the Command Palette via : <kbd>Ctrl</kbd>+<kbd>Shift</kbd>+<kbd>P</kbd> 

Meaning of links:
- The "🎮" emoji indicates the use of a VSCode command for a link.
- The "🔗" emoji indicates an external link.

Version numbers in screenshots may not be up-to-date.

## With the official Python extension

### Ensure the official Python extension is installed 

This mode delegates most of the work to the **Python extension**. Its installation is a requirement.

- For VSCode users: [🔗 Python extension (VSCode Marketplace)](https://marketplace.visualstudio.com/items?itemName=ms-python.python)
- For Cursor users: [🔗 Python extension (Open VSX Registry)](https://open-vsx.org/extension/ms-python/python)

### Virtual environment creation

First, let's create an virtual environment from scratch in the project's directory for demonstrations purposes:

<img width="575" height="64" alt="Screenshot from 2025-10-06 10-34-54" src="https://github.com/user-attachments/assets/9a66a115-1d69-4b3d-8926-0f616761aba1" />

Screenshot: Command Palette → "Python: Select Interpreter"

<img width="590" height="79" alt="Screenshot from 2025-10-06 10-35-02" src="https://github.com/user-attachments/assets/fcb458ab-c16b-464d-a6aa-e5c2a254e9fe" />

Screenshot: "+ Create Virtual Environment..."

<img width="591" height="61" alt="Screenshot from 2025-10-06 10-35-10" src="https://github.com/user-attachments/assets/7138240d-0be9-472e-a8de-f33af3521cf8" />

Screenshot: "Venv" environment type

<img width="586" height="456" alt="Screenshot from 2025-10-06 10-35-18" src="https://github.com/user-attachments/assets/472c996b-5374-4d4a-9208-b0e44ae6e63c" />

Screenshot: Interpreter selection (Python 3.12.3)

<img width="335" height="92" alt="Screenshot from 2025-10-06 10-35-30" src="https://github.com/user-attachments/assets/750d020b-c9c1-402f-8c63-96225792c42c" />

Screenshot: Notification (Source: Python): "The following environment is selected: ~/work/scientific-data-viewer/sample-data/.venv/bin/python"

### Open a supported file

At this moment, the SDV extension is not activated. Indeed, the extension only activates when a supported file is opened.

In this example, we open a NetCDF file (on of the supported formats). An error message should be shown:

<img width="763" height="663" alt="Screenshot from 2025-10-06 14-21-11" src="https://github.com/user-attachments/assets/3ce898d7-e314-4dea-9763-04dc45e7024a" />

Screenshot: Error message in SDV Webview Panel: "**Message:** **Python environment not ready**"

Now the extension has been activated, the Status Bar has been updated with a new dedicated SDV Status Bar Item. Check the "About the Status Bar Item" section for more information on its meaning.

The Status Bar Item should display the following:

<img width="148" height="28" alt="Screenshot from 2025-10-06 14-20-06" src="https://github.com/user-attachments/assets/7ecf92a3-45bc-40aa-9d04-e83020afea76" />

Screenshot: Status Bar Item: "❌ SDV python-extension"

The cross icon indicates that the initialization of the SDV Python capabilities failed. The "python-extension" string tells that the SDV extension tried to use the official [Python extension](https://marketplace.visualstudio.com/items?itemName=ms-python.python) to determine the Python environment.

When hovering the Status Bar Item, more information is revealed, telling the same thing as the shown error message: the environment is not ready.

The error message contains many links to help troubleshooting the situation. 

First, click on "🎮 Install xarray and matplotlib" to install the required packages.

Wait a bit for the installation to proceed. You can consult the extension's logs by clicking on the "🎮 Check VSCode Output panel" link

```log
2025-10-06T10:28:56.862Z [ INFO] 🔧 Executing command: scientificDataViewer.python.installPackages
2025-10-06T10:28:56.865Z [ INFO] 🎮 📦 Command: Installing Python packages
...
2025-10-06T10:29:06.915Z [ ERROR] 🩹 Error in ui-1.getDataInfo: Data processing error: Missing dependencies for NetCDF files: netCDF4, h5netcdf, scipy
```

After the installation, and if it was successful, the Status Bar Item should have been updated to reflect the current state.

<img width="142" height="24" alt="Screenshot from 2025-10-06 14-13-41" src="https://github.com/user-attachments/assets/ce85574f-a936-4275-a4cb-a34637e75a31" />

Screenshot: Status Bar Item: "✅ SDV python-extension"

However, the error message is still there, but is updated:

<img width="763" height="661" alt="Screenshot from 2025-10-06 14-22-07" src="https://github.com/user-attachments/assets/661be158-529e-4774-82ed-2ba530cefbc1" />

Screenshot: Error message in SDV Webview Panel: "**Message:** **Data processing error: Missing dependencies for NetCDF files: netCDF4, h5netcdf, scipy**"

Since packages for NetCDF are missing, click "🎮 Install netCDF4, h5netcdf and scipy" to install the additional packages.

Wait a bit for the installation to proceed. You can consult the extension's logs by clicking on the "🎮 Check VSCode Output panel" link

<details><summary>Installation logs for additional packages</summary>

```log
2025-10-06T10:28:56.862Z [ INFO] 🔧 Executing command: scientificDataViewer.python.installPackages
2025-10-06T10:28:56.865Z [ INFO] 🎮 📦 Command: Installing Python packages
...
2025-10-06T10:35:59.408Z [    INFO] 🐍 🛡️ validatePythonEnvironment: Validating Python environment. Is initialized: false | Python path: /home/eschalk/work/scientific-data-viewer/sample-data/.venv/bin/python
2025-10-06T10:35:59.408Z [   DEBUG] 🐍 🔍 Checking required packages
2025-10-06T10:35:59.428Z [   DEBUG] 🐍 📦 ✅ Package available: xarray
2025-10-06T10:35:59.449Z [   DEBUG] 🐍 📦 ✅ Package available: matplotlib
2025-10-06T10:35:59.472Z [   DEBUG] 🐍 📦 ✅ Package available: netCDF4
2025-10-06T10:35:59.492Z [   DEBUG] 🐍 📦 ✅ Package available: h5netcdf
2025-10-06T10:35:59.512Z [   DEBUG] 🐍 📦 ⚠️ Package not available: zarr
2025-10-06T10:35:59.531Z [   DEBUG] 🐍 📦 ✅ Package available: h5py
2025-10-06T10:35:59.551Z [   DEBUG] 🐍 📦 ✅ Package available: scipy
2025-10-06T10:35:59.569Z [   DEBUG] 🐍 📦 ⚠️ Package not available: cfgrib
2025-10-06T10:35:59.589Z [   DEBUG] 🐍 📦 ⚠️ Package not available: rioxarray
2025-10-06T10:35:59.610Z [   DEBUG] 🐍 📦 ⚠️ Package not available: xarray-sentinel
2025-10-06T10:35:59.610Z [   DEBUG] 🐍 📦 ℹ️ Available packages: xarray, matplotlib, netCDF4, h5netcdf, h5py, scipy
2025-10-06T10:35:59.610Z [    INFO] 🐍 📦 ✅ Python environment ready! Using interpreter: /home/eschalk/work/scientific-data-viewer/sample-data/.venv/bin/python
2025-10-06T10:35:59.611Z [   DEBUG] [refreshPanelsWithErrors] Refreshing 1 panels with errors
2025-10-06T10:35:59.611Z [   DEBUG] [refreshPanelsWithErrors] Refreshing panel: /home/eschalk/work/scientific-data-viewer/sample-data/sample_data.nc
```
</details>

Now, all the required packages and additional packages are available, and the extension will finally be able to open the file:

<img width="760" height="941" alt="Screenshot from 2025-10-06 12-37-48" src="https://github.com/user-attachments/assets/2ec37bb6-e08f-4cf4-9bd1-d1a854ad8fdf" />

Screenshot: `sample_data.nc` Webview panel

## With uv

First, open the extension settings:

<img width="572" height="57" alt="Screenshot from 2025-10-06 14-13-02" src="https://github.com/user-attachments/assets/e924e568-a504-4001-8f96-0a684400a7aa" />

Screenshot: Command Palette → "Scientific Data Viewer: Show Settings"

<img width="944" height="250" alt="Screenshot from 2025-10-06 14-13-57" src="https://github.com/user-attachments/assets/1b6d0ef8-0ed7-4265-be0d-e1cea81c3eae" />

Screenshot: "Scientific Data Viewer: Use Extension Own Environment" is false

Enable the setting:

<img width="951" height="250" alt="Screenshot from 2025-10-06 14-15-37" src="https://github.com/user-attachments/assets/f0d71dd0-5082-4e57-82a4-875f43e0d957" />

Screenshot: "Scientific Data Viewer: Use Extension Own Environment" is true

The extension should react to the configuration change and attempt to use `uv` to manage the extension's own Python environment.

In this guide, `uv` is not yet installed on the machine, so an error notification appears:

<img width="337" height="137" alt="Screenshot from 2025-10-06 12-39-55" src="https://github.com/user-attachments/assets/6c8290cd-17b3-43ab-8903-582a4441e4d4" />

Screenshot: Error notification: "Failed to create extension environment: You tried to activate the usage of the extension's own environment, but it seems that uv is not installed. Please install uv from https://docs.astral.sh/uv/getting-started/installation/ and try again."

Follow the installation instructions of the `uv` documentation. For example on Ubuntu:

```bash
$ curl -LsSf https://astral.sh/uv/install.sh | sh
```

Once installed, uncheck and recheck the setting to trigger the automatic uv-backed environment creation.

The Status Bar Item should be updated accordingly:

<img width="112" height="32" alt="Screenshot from 2025-10-06 14-16-06" src="https://github.com/user-attachments/assets/9ca233fc-ec10-4ddb-ae20-ea47151e3111" />

Screenshot: Status Bar Item: "✅ SDV own-uv-env"

The source has changed from python-extension to own-uv-env, indicating the extension is now using its own environment.

You can now manage the extension environment:

<img width="575" height="181" alt="Screenshot from 2025-10-06 14-16-35" src="https://github.com/user-attachments/assets/70125672-b09b-4e5f-a033-cdaf888c615f" />

Screenshot: Command Palette → "Python: Manage Own Extension Environment" (manage view)

If you delete the environment, the SDV extension will refresh its state to fall back on the python-extension interpreter source.

<img width="576" height="101" alt="Screenshot from 2025-10-06 14-16-44" src="https://github.com/user-attachments/assets/e621529c-d25f-4e71-95af-ce1e2e781917" />

Screenshot: Command Palette → "Python: Manage Own Extension Environment" (delete confirmation)

You can recreate an environment via this same command:

<img width="582" height="108" alt="Screenshot from 2025-10-06 14-17-55" src="https://github.com/user-attachments/assets/ddaf4ff0-65fe-4c79-b374-c8ba9dcfecb2" />

Screenshot: Command Palette → "Python: Manage Own Extension Environment" (create view)

Once re-created, the environment switches back to own-uv-env interpreter source.

When using uv to handle the extension own environment, all required and additional dependencies are pre-installed. Any supported file can be opened immediately after environment creation.

<img width="773" height="969" alt="Screenshot from 2025-10-06 12-51-08" src="https://github.com/user-attachments/assets/3a23231a-b0af-403d-9b2d-a0df38f940be" />

Screenshot: `sample_data.geotiff` Webview panel

## About the status bar item

Once the extension activated, it will display a Status Bar Item at the bottom-right of the screen to reflect the current extension state. 

Here is the meaning:

```
[status-icon] SDV [environment-source]
```

---

The extension is not initialized.

<img width="98" height="26" alt="Screenshot from 2025-10-06 14-20-33" src="https://github.com/user-attachments/assets/6a66ed85-71e6-4942-8882-cac1769bccc7" />

Screenshot: Not initialized yet: the icon is a question mark

---

The extension is ready to open files.

<img width="142" height="24" alt="Screenshot from 2025-10-06 14-13-41" src="https://github.com/user-attachments/assets/863678a7-1dab-4a0f-b9a5-57e36b4212a3" />

Screenshot: Initialized and ready (all core packages installed): the icon is a check

---

The extension still requires core packages to be installed in order to open files.

<img width="148" height="28" alt="Screenshot from 2025-10-06 14-20-06" src="https://github.com/user-attachments/assets/7ecf92a3-45bc-40aa-9d04-e83020afea76" />

Screenshot: Initialized but not ready (missing core packages): the icon is a cross

---

You can hover with the mouse the Status Bar Item to get the status, environment source, as well as the environment Python interpreter path:

The environment source and the current python interpreter path are determined during the initialization process.

Note: There is a known issue when deleting manually a virtual environment, eg `rm -rf .venv`: the extension will not be able to detect it and therefore the Status Bar Item will be out of sync. This is likely an issue with VSCode internals. If that happens, you need to perform again the "Python: Select Interpreter" command to select a valid interpreter, so the SDV extension can refresh its state. You can also try to run a manual refresh: <kbd>Ctrl</kbd>+<kbd>Shift</kbd>+<kbd>P</kbd> → "Scientific Data Viewer: Refresh Python Environment".

_Dev Note: I tried using manually the File System Watcher API, but unsuccessully. I can only assume that the Python Extension API is itself using it, hence not detecting the `.venv` folder manual deletion. I will not attempt to fix it as it is a VSCode issue. See a [similar problem:](https://github.com/microsoft/vscode/issues/60813)_

