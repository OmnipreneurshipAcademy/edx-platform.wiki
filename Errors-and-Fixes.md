# Errors and Fixes

This page contains issues faced while setup and afterwards and the solution for the issues. Check if someone has already faced the issue you facing or update and add the issue and fix that you faced.

***

## Issues and Fixes:

### 1. _No module named mandrill_
Follow these steps:
* **make lms-shell**
* **pip install -r requirements/adg/base.txt**
* exit from the lms and run **docker ps** and find lms from the list and then **docker commit container_id image** by using the container_id and image name of lms.

### 2. _RuntimeError: Set changed size during iteration_
There isn't a permanent solution for this one but this is just irritating. If you are facing this issue then temp fix is whenever you get this error, change any file e.g. add new empty lines in a file. Let the server reload It may or may not work fine for the first time and will show that error again and try this again and again by removing or adding lines so that server reloads and it will run at some point.

### 3. _FileNotFoundError: [Errno 2] No such file or directory: Path('/edx/app/edxapp/edx-platform/themes/adg-edx-theme/edx-platform/')_
* This is because you have not cloned adg-theme in edx-platform/themes. Follow devstack readme from [here](https://github.com/OmnipreneurshipAcademy/devstack/tree/waqar/LP-2340#enable-adg-theme).

### If you are facing issues with the static files you can try these.
**make static** or **paver update_assets** or **npm install --all**
If none of these works, you can run **make dev.down** then **docker stop $(docker ps -aq)** and then **docker rm $(docker ps -aq)** and then you can start containers by running **make dev.up**

