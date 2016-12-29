If you want to develop new components for kPAX, you can follow the next steps to install a local copy of the platform to work. Bash scripts have been developed to ease the installation in the latest Ubuntu versions:

**kPAX installation in Ubuntu 16.04 LTS**

First, install the elgg frontend and the needed infrastructure:

1. Download the [kPAX2 elgg frontend core](https://github.com/drierat/kPAX2_elgg_frontend_core/) code.

2. Download the [kPAX2 server](https://github.com/drierat/kPAX2_server/) code.

3. Run the bash script called **InstallElgg1604LTS.sh** found in kPAX2_elgg_frontend_core/install.

Second, configure elgg, including the modules in the right order:

1. Open http://localhost/kPAX2/install.php in a browser and follow the installation wizard.

2. Now you should see the kPAX (elgg) interface. Go to _Administration_ and start including modules in the following order. Notice that you should have moved the modules from kPAX2_elgg_frontend_core/plugins into the /var/www/html/kpax2/mod directory.

3. The first module to be moved to the top and activated is _Elgg developer tools_. You can configure it in _Develop - Settings_. I uncheck the caches and activate the display of PHP fatal errors, and keep the Warning trace level.

4. The second module to be moved up (to the second position) and activated is _Web services_.

5. The third, _API_admin_. This module will allow us to generate API keys to include some security to kPAX.

6. The fourth, _loginrequired_.

7. The fifth, _HTML5_.

8. The sixth, _kPAX_core_. Notice that this module contains the information about the API keys in the file var/www/html/kpax2/mod/kpax_core/lib/kpaxSrv.php. You should generate a new one from the _API_admin_ module and copy it into the $apikey variable in this file.

9. Finally, move the _kPAX_Theme_ module to the **bottom** of the list and activate it.

Third, install the kPAX server:

1. Install NodeJs v6.0.0 or higher.

2. Install npm (Node Packege Manager) v3.8.6 or higher

3. Install MongoDB Server (mongod v.2.6.10 or higher, only if you want to work on a local database)

4. Unzip the [kPAX2 server](https://github.com/drierat/kPAX2_server/) file on the installation folder of your choice

5. Move to the /server folder.

6. Run `npm install`. Notice that `npm install` will install automatically all project dependencies.

7. In the terminal, execute (one of the following):

* If using a remote database server, try something like
    
        `MONGODB_URL="mongodb://readwrite:xxxx@ds021462.mlab.com:21462/kpax2" bin/www`

        where

                xxxx is the database pwd

                readwrite  is the database user

                ds021462.mlab.com:21462/kpax2 the database of the remote server and 21462 is the connection port.

* if using a local database:

        Either run

                npm start

                or

               /bin/www (directly from the  /server folder)