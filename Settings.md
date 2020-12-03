# Settings for edX-platform

This page contains all the settings required for the edX-platform.


***


## Enable ADG theme:
* Refer to the devstack [readme](https://github.com/OmnipreneurshipAcademy/devstack/tree/waqar/LP-2340#enable-adg-theme) to enable the theme for ADG.

## Enable language support:
* Go to the _/admin_ and open _dark lang configs table_.
* Add a new dark lang config
* Make sure the new config is enabled and add **en,ar** in **Released languages** textbox and save. Now you will see a language switch at the home page. English and Arabic is supported for now.

## Registration page settings:
Add/Update following settings in your lms container.
* After starting the container, run **make lms-shell**.
* After getting in to the shell of lms, open **../../../etc/lms.yml** and Update or Add the settings given in the description [here](https://philanthropyu.atlassian.net/browse/DDO-14).
* After adding the settings in the file lms.yml save the file and exit from the container.
* Now we want these changes to persist so we need to commit.
* Run **docker ps** locate the lms image in the list of images.
* Now run **docker commit CONTAINER_ID IMAGE**. Replace container_id and image name with the container_id and name of lms container as listed by the previous command.
* Restart lms and you will see all the changes.


## Import Error: mandrill Issue (Configuring Mandrill on local machine)
If you face **ImportError: No module named 'mandrill'** on local machine this means that you need to install and configure mandrill. For this we added mandrill in requirement file `edx-platform/requirements/adg/base.txt`. To install mandrill you need to follow following steps.
1. Go to lms shell > In terminal from devstack directory **`make lms-shell`**
2. Change user to edxapp user > **`sudo su edxapp`**
3. Activate environment > **`source /edx/app/edxapp/venvs/edxapp/bin/activate`**
4. Install requirements > **`paver install_prereqs`**
5. Add MANDRILL_API_KEY in `/edx/etc/lms.yml`
   1. vim /edx/etc/lms.yml
   2. At the end of file add 'MANDRILL_API_KEY: '[MANDRILL_API_KEY](https://docs.google.com/document/d/1yBO9OCMPCkEV256X16Uaw7nhIjDdEa16Zp6AI-aA9QQ/edit?usp=sharing)'

## Import Error: MailChimp Issue (Configuring MailChimp on local machine)

Follow the first 4 steps as mentioned for Mandrill, next two steps are:

5. Got to lms-shell and open LMS yml file and add the following keys at the end of file

You can open file with vim `vim /edx/etc/lms.yml` and add following keys

1. MAILCHIMP_API_KEY: '[MAILCHIMP_API_KEY](https://docs.google.com/document/d/1yBO9OCMPCkEV256X16Uaw7nhIjDdEa16Zp6AI-aA9QQ/edit?usp=sharing)'
1. MAILCHIMP_LIST_ID: '[MAILCHIMP_LIST_ID](https://docs.google.com/document/d/1yBO9OCMPCkEV256X16Uaw7nhIjDdEa16Zp6AI-aA9QQ/edit?usp=sharing)'

Save docker changes by using command `docker commit -m="Your Message" IMAGE_ID_HERE edxops/edxapp:juniper.master`

6. Got to studio-shell and repeat step 5 but for Studio yml file `vim /edx/etc/studio.yml`
7. Commit your docker image


