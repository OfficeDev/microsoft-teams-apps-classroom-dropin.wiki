# Getting started

The Classroom Drop-in applications provide an easy way for System leaders who can find classrooms and add themselves to it with a specified drop-in period. This will add them to corresponding team or class.
They can also assign others (substitute teachers, evaluators etc.) to a class for a short period, as needed.
This walkthrough includes:
1. Classroom Drop-in : System leaders (Principals, Board directors, HODs)
2. Classroom Drop-in : Substitute teachers, evaluators

## Architecture Model
![DropIn_ArchiModel](/Wiki/Images/DropIn_ArchiModel.png)

## Reference Data
The application can be tailored by System leaders (Principals, Board directors, HODs) for your organization using the Classroom Drop-in app.
## Settings
It is important that System leaders configure key settings using the Classroom Drop-in App. To configure settings:
In **Timeslot** SharePoint list, user will have to add default time periods
Like 1, 2, 3 etc. (hours). Only numeric values will be allowed. Values entered in this list will be shown as default time for drop-in time selection.
![DropIn_TimeSlot](/Wiki/Images/DropIn_TimeSlot.png)
**Indexing in SharePoint List for better performance**
Please follow below instructions for Indexing.
1. Navigate to your SharePoint List (URL looks like
https://m365edu748418.sharepoint.com/sites/Classroom_DropIn).
2. Select Schools list and click on List settings (Right hand side of the screen).
![DropIn_ListSetting](/Wiki/Images/DropIn_ListSetting.png)
3. After clicking on List Setting option, it navigates to the setting screen. Scroll down and select "Indexed Columns".
![DropIn_ListS_IndxdCol](/Wiki/Images/DropIn_ListS_IndxdCol.png)
4. New screen will open for Creating Indexes.
![DropIn_CreateIndex](/Wiki/Images/DropIn_CreateIndex.png)
5. Select Primary column (Title) for Indexing and click on Create button.
![DropIn_CreateIndex01](/Wiki/Images/DropIn_CreateIndex01.png)
6. SharePoint will create index for selected column, looks like
![DropIn_CreatedIndex](/Wiki/Images/DropIn_CreatedIndex.png)
7. There are option to create up to 20 indexes for each List.
![DropIn_MultiIndexedCol](/Wiki/Images/DropIn_MultiIndexedCol.png)
For every list, select **Title** column for Indexing.
**Repeat same process for remaining lists.**
## Create Classroom Drop-in
To create new classroom drop-in,
1. Navigate to Classroom Drop-in App.
2. Click on New Drop-in
![DropIn_NewDropIn](/Wiki/Images/DropIn_NewDropIn.png)
3. Select School for drop-in
![DropIn_SelectSchool](/Wiki/Images/DropIn_SelectSchool.png)
4. Select Team for drop-in
![DropIn_SelectTeams](/Wiki/Images/DropIn_SelectTeams.png)
5. Select drop-in duration (Start and end time) and assigned Teacher
![DropIn_Settings](/Wiki/Images/DropIn_Settings.png)
6. Click on "Schedule drop-in Button"
![DropIn_Settings](/Wiki/Images/DropIn_Settings.png)
7. After click on Drop-in button ,success message and flow notification will be sent to dropped-in teacher.
![DropIn_Success_Schedule](/Wiki/Images/DropIn_Success_Schedule.png)
![DropIn_Suc_FlowNtify](/Wiki/Images/DropIn_Suc_FlowNtify.png)
8. After successful notification, system leaders can message to dropped-in user or go back to the welcome screen of app.
![DropIn_MessTeacher](/Wiki/Images/DropIn_MessTeacher.png)
![DropIn_OpenApp](/Wiki/Images/DropIn_OpenApp.png)
## View/Extend/Delete Classroom Drop-ins
1. Navigate to Classroom Drop-in app.

  

2. Click on "Scheduled drop-in" button.

  

3. All the scheduled drop-in will be listed here.

  

![DropIn_Scheduled](/Wiki/Images/DropIn_Scheduled.png)

  

4. To extend drop-in, click on 3 dots at right hand side in the screen and click on "Extend Drop-in".

  

![DropIn_Extend](/Wiki/Images/DropIn_Extend.png)

  

5. Enter time and notes if any, then click on "Extend" Button.

  

![DropIn_ExtndSetting](/Wiki/Images/DropIn_ExtndSetting.png)

  

6. After click on Extend button, success message and flow notification will be sent to teacher.

  

![DropIn_Suc_Extnd](/Wiki/Images/DropIn_Suc_Extnd.png)

  

![DropIn_ExtdFlowNotify](/Wiki/Images/DropIn_ExtdFlowNotify.png)

  

7. To delete the drop-in, navigate to Classroom Drop-in App

  

8. Click on "Scheduled drop-in"

  

9. All the scheduled drop-ins are listed here.

  

![DropIn_Scheduled](/Wiki/Images/DropIn_Scheduled.png)

  

10. To delete drop-in, click on 3 dots at right hand side in the screen and click on "End drop-in" option.

  

![DropIn_Delete](/Wiki/Images/DropIn_Delete.png)

  

11. After click on End drop-in option, a success floater message is shown to teacher.

  

![DropIn_Delete_Sucess](/Wiki/Images/DropIn_Delete_Sucess.png)

  

12. A flow notification is also sent to Teacher and access from the class is revoked.

  

![DropIn_DeleteFlowNotify](/Wiki/Images/DropIn_DeleteFlowNotify.png)

  

  

## Updating the Applications

  

  

If you have already completed the steps for installing the apps, it is not necessary to redo every step again. Follow these steps to import the individual app or flow which you would like to update.

  

  

Start by downloading the new Classroom Drop-in.zip file from this GitHub repository. See the Latest Update section for a table of the latest versions.

  

**Important:** Updating an app will replace any customizations you have made to the template. Please document any revisions to menus and formulas separately before proceeding. You can also save the original app to your computer as an .msapp file and open it in another browser tab to copy content over to the new version. Note that you can always revert to a previous version by accessing the version history of an app.

  

  

## To update the app:

  

  

1. Extract an app you would like to update. For example, if you want to update the Classroom Drop-in app.

  

2. Go to make.powerapps.com

  

3. From the left pane, click Apps.

  

4. From the top menu, click Import canvas app.

  

5. In the Import package screen, click on Upload and browse for Classroom DropIn.zip.

  

6. Once you have selected the file, the screen will change to the import experience.

  

7. Instead of creating a new app as done in the deployment instructions, click Create new to reveal more options.

  

8. Change the setup dropdown to Update.

  

9. Select the existing app that you want to update. In this case Classroom DropIn App.

  

10. Click Save.

  

11. Within related resources if you have any associated flow. Click Create as new to reveal more options.

  

12. Change the setup dropdown to Update.

  

13. Select from the existing flows the flow to update. In this case, BARCreateRequests.

  

14. Click import and wait for the import to complete.

  

15. When the import is complete, open the app in PowerApps studio.

  

16. Click Save.

  

17. From the ribbon, click View > Data sources. In the left pane for Data sources, remove the existing connections to SharePoint.

  

18. In the same left pane for Data sources, type 'SharePoint' into the search bar at the top.

  

19. Select SharePoint and your connection. A pane will appear on the right to browse for the exact site and lists.

  

20. In the right pane, select the SharePoint site where your lists for Classroom Drop-in are located. If the site does not appear in this list, type its URL in the field at the top of the pane.

  

21. Click Connect.

  

22. Save and publish the app: File > Save. Publish.

  

  

## To update a flow:

  

  

1. Extract the flow you would like to update. Note that if you have already deployed the SharePoint lists using the DeployDropInLists flow, it is not necessary nor possible to create them again in the same site as they already exist.

  

2. Go to [flow.microsoft.com](https://flow.microsoft.com/)

  

3. Sign in.

  

4. From the left pane, click 'My flows.'

  

5. From the top menu, click Import.

  

6. Browse for the zip file you extracted. The page will change to the import experience.

  

7. Instead of creating a new flow as done in the original setup instructions, click "Create new" to reveal more options.

  

8. A pane appears on the right. Below Setup, change the drop down menu to "Update."

  

9. A list of flows in the environment appears in the right pane. Select the flow which you would like to update.

  

10. Select a connection for each connection required.

  

11. Click import and wait for the import to complete.
12. Flows that are imported for the first time may be disabled. It may be necessary to edit the flow and in its details page, click Turn on from the top menu.
13. Follow the steps in the deployment guide to update triggers and Site Url variables to the Url of the SharePoint site where your lists for Classroom Drop-in are located.

### Import and set up the 'ImportingDatas Flow' Power Automate (Optional)
Create Excel with proper data and save it in OneDrive.
Refer for sample (Download the excel file DropIn_ListData.xlsx. it is available under /Deployment/Power Apps.)

### Import the 'ImportingDatas Flow' Power Automate
- Go to [https://flow.microsoft.com](https://flow.microsoft.com/).
- Select My flows from the left navigation pane.
- Select Import on the command bar.
- Upload the **ImportingDatasFlow.zip** package - this is available under /Deployment/Flows.
- Add a SharePoint connection for the new flow by selecting the Select during import link and completing the form.
- If you need to create a new SharePoint connection, select Create new in the Import setup pane and follow the instructions as before.
### Edit the 'ImportingDatas Flow' Power Automate
- After the import is done, go to My flows and refresh the list of flows.
- Select the newly imported flow, ImportingDatas Flow
- Select Edit on the command bar.
- Select the trigger "List rows present in a table School" step card.
- Change the **File** with your data Excel
- Change the **table** with your data Excel table(schools) name
![DropInDeployment35](/Wiki/Images/DropInDeployment35.png)
Repeat above step for Teams and Permissions List.

# Language translations

The application have been designed to be translated to a language of choice. All the language translations are managed using the colTranslations.xlsx file that can be downloaded from the GitHub repository.

## Understanding translations
Here is some key information about the translation file
1. Download and extract the ClassroomDrop-inApp.zip.
2. And open the ClassroomDropin.xlsx file.
3. The file contains a sheet which in turn constitutes of translation table.
4. Each table is made up of 2 key columns i.e. Locale and IsSupported. PowerApps rely on these columns to decide which language to use.
5. Rest of the columns are labels that are translated.
#### PowerApp translation formulas
1. All PowerApps manage translation on App start using the Language() function.
![Translations1](/Wiki/Images/Translations1.png)
2. The excel table data sources are then filtered using the language detected.
![Translations2](/Wiki/Images/Translations2.png)

#### Updating the translations
Some of the translations might not be accurate, as they have been generated using an automated process. In this case, you can choose to update them. To update:
1. Download and extract the ClassroomDrop-in App.zip.
2. And open the ClassroomDropin.xlsx file.
3. Open the PowerApp (Classroom Drop-in app) where the translation for the label needs to be updated.
4. Select the component label for which needs to be updated.
![Translations3](/Wiki/Images/Translations3.png)
5. In the image above lblSelectTeam has been selected.
6. The text property states column name to be updated within the excel file. In this case SelectClassLbl.
7. Search for SelectClassLbl within the colTranslation table in the excel file.
8. Update the column value for your locale row.
![Translations4](/Wiki/Images/Translations4.png)
9. Save the file.
10. Switch to the data sources section of the Classroom Drop-in App.
11. Remove colTranslation excel data source.
12. In the data source section search for excel and select Import from Excel.
![Translations5](/Wiki/Images/Translations5.png)
13. Browse and select the excel file you modified.
14. Once selected, you will be asked to select the table to import the data from.
![Translations6](/Wiki/Images/Translations6.png)
15. Select colTranslation
16. Press Connect.
17. New Data source appears.
![Translations7](/Wiki/Images/Translations7.png)
18. Switch to Tree View section.
19. Click Run on Start to run formulas on App Start and load the labels.
![Translations8](/Wiki/Images/Translations8.png)
20. Save and Publish
**Note**
1. Currently excel data source can read first 100 columns from the excel table.
2. If your translation table exceeds 100 columns, your Power App might not be able to read the column value.
## Testing Translations
Once the translations have been configured, you can validate this by configuring browser language or changing app language within Microsoft Teams client application.
#### Changing Browser Language
1. Open Microsoft teams within Microsoft Edge.
2. Navigate to Classroom Drop-in App.
![Translations9](/Wiki/Images/Translations9.png)
3. Click on elipisis(…) on the top right corner of the browser and click on Settings.
4. Click on Languages on the left-hand side menu.
![Translations10](/Wiki/Images/Translations10.png)
5. Click Add Languages and Select Language of your choice and Click Add.
![Translations11](/Wiki/Images/Translations11.png)
6. Once language has been added, click ellipsis(…) next to the Language.
7. Select Move on the top.
![Translations12](/Wiki/Images/Translations12.png)
8. Once you see the language on top, click ellipsis(…) next to the Language and select the option to make this the default language in the browser
9. Restart the browser. It should now be translated to the selected language.
![Translations15](/Wiki/Images/Translations15.png)
#### Change Microsoft teams App language
To test app translations within Microsoft Teams client app:
1. Click on your photo on the top right of the Teams application and click settings.
![Translations13](/Wiki/Images/Translations13.png)
2. Under General Settings, change the App language to language of your choice.
3. Click Save and Restart.
![Translations14](/Wiki/Images/Translations14.png)
4. The App will load in the language selected.
![Translations15](/Wiki/Images/Translations15.png)