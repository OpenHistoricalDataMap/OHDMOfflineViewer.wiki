## If you just want to download and use the app on your smartphone or tablet
1. Download the [latest version](https://github.com/OpenHistoricalDataMap/OHDMOfflineViewer/wiki/Download) of the app.
2. 

## If you want to contribute to the project or just want to look into the code
1. ```git clone https://github.com/OpenHistoricalDataMap/OfflineViewer.git```
2. [Install Android Studio](https://developer.android.com/sdk/index.html).
3. Import the project. Open Android Studio, click `Open an existing Android
   Studio project` and select the project. Gradle will build the project.
4. Connect your Android Device with your Computer.
5. Run the app. Click `Run > Run 'app'`. After the project builds you'll be
   prompted to build or launch an emulator. You then can choose your mobile phone. 
6. Open ```View > Tool Windows > Device File Explorer``` and place your maps in your mobile phone device storage. There should be a ```OHDM``` (In the android emulator, you may have to create it: `Device Explorerer > sdcard > New`) directory in the internal storage. 

## Follow these instructions to run the download server
1. ```git clone https://github.com/OpenHistoricalDataMap/OfflineViewer.git``` 
2. ```git clone https://github.com/OpenHistoricalDataMap/DowloadWebService```.
3. Follow the instructions ```DowloadWebService/Readme.md```.
4. Change the Variables in ```OfflineViewer/ServerCommunication/Variables``` to your needs.