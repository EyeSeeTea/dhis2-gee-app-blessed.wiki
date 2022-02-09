- [Configure a DHIS2 instance](#configure-a-destination-instance)
- [Install the GEE Apps](#Install-the-GEE-Apps)

# Configure a DHIS2 instance

In order to make the app work it is necessary to install the Google Earth Engine account key. To do so, please follow these steps:
- Create the google earth engine account
- Follow the [following steps](https://developers.google.com/earth-engine/guides/app_key) to obtain the API key (json file)
- Place that API key in the server, in the same folder than the dhis.conf file for the DHIS2 instance you want to use it with the name ``dhis-google-auth.json``
- Restart the instance 
- Test it worked, by querying the following API call from a browser:`https://<your-instance-URL>/api/tokens/google`. If you receive an answer and not a failure, the configuration worked.

# Install the GEE Apps

Once the GEE api key is installed it's the turn for the GEE Apps to be installed. These are normal DHIS2 apps, and they are available from the [DHIS2 Apps Hub](https://apps.dhis2.org/)

![GEE Apps icons in DHIS2 Apps Hub](https://user-images.githubusercontent.com/10931645/99850389-92478880-2b7d-11eb-8e6a-67b9578ab745.png)

You can either install from the Apps Hub or go to this repository and get [the latest available release](https://github.com/EyeSeeTea/dhis2-gee-app-blessed/releases). If you choose option 2, don't forget to use DHIS2 apps manager to select the zip file you downloaded, to install the app.

