I would like to explain how one can use this application. 

### Starting point: Configuration file

The starting point is to create the desired configuration. It can be done simply in Excel and saved as a CSV file. The delimiter can be comma or semicolon, and it can specified later where it is needed. 

Here, you can see the test configuration that you can find in the test folder: test/configuration.csv

[![config.png](https://s31.postimg.cc/ruxwvli5n/config.png)](https://postimg.cc/image/43yjdhhyf/)

### Create the registry file

Using the configuration file, you need to create the registry. The registry is a TDMS (technical data management system) file. There is a free Excel plugin which allows you to open the registry in Excel. 

To create the TDMS file, from the Create menu select Create Registry. It opens up the following window. Simply, route the CSV file and create the TDMS file. 

[![image.png](https://s31.postimg.cc/o14gmbb2j/image.png)](https://postimg.cc/image/sn0kunwlj/)

### Run the application

When you start the application, you need to set it up to use the CSV and TDMS files that you have created. 

The version Sheet (.ini) is for the case that the platform components writes their version automatically on this file. Then the application will grab the version directly from the version sheet file. It requires that other components uses the piece of code to write information in the desired format. Learn more about this code here https://github.com/EhsanPeymani/ChangeManagementTool/wiki/Version-Maker

When the application starts, it creates _version sheet.ini_ and places it in c:\version. So you can use this. 

In case you have versions entered in this _version sheet.ini_, press **Push** to get them written in the appropriate fields. 

### Procedure to add new registry

Select the component you want to register. Write the new version number. 

Click **Build Config**. Changes are marked down by orange circles. 

If you are happy, click **Register**. Sign it with your name. Each record is labeled with one timestamp. 

**Refresh Page** in order to see the last changes.

If you want to add comments, use **Add Comment**. This will be related to the latest registry. 

You can see the registry using **View Registry**. 
 
This is an example of the registry page: 

[![registry.png](https://s31.postimg.cc/4br879juz/registry.png)](https://postimg.cc/image/qaxmuh0p3/)

