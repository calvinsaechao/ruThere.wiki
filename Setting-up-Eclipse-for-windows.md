# Setting Eclipse for this Project for Windows
***
## 1) Set default workspace location to **"C:\Users\NAME\IdeaProjects"**
### * NAME varies on the username of the computer
***
***
## 2) Create new Gradle Project
- Press **CTRL N** on keyboard
- Select "**Gradle**" folder
- Select "**Gradle Project**" and click next
- Set the Project Name to "**ruThere**"
- Check the box "**Use default location**" under Project Location
- Click finish
***
## 3) Setting up Github repository
- Right click the Gradle project "**ruThere**" from project explorer then select **Team** -> **Share Project**
- Check the box "**Use or create repository in parent folder of project**"
- Click the **project folder** inside the box below and click "**Create Repository**" button
- Click Finish
***
***
## 4) Adding the java files into the "ruThere" project
- Right click the "**src/main/java**" source folder under the"**ruThere**" project and Select **New** -> **Package**
- Set the name to "**ruTherePackage**" and click finish
- Right click "**ruThere**" Project then select **Show In** -> **System Explorer**
- Navigate to **ruThere** -> **src** -> **main** -> **java** -> **ruTherePackage** and paste the file **"ruThere.java"**
- Navigate to **ruThere** -> **src** -> **main** and create a folder name "**resources**" and paste the file "**client_secret.json**" file
***
***
## 5) Setting up the servlet project
- Click file at the top menu and select "**Import**"
- Select "**Web**" folder and select "**WAR File**" on import window and click next
- For WAR File, browse for the file "**ruThereServlet.war**"
- Click Finish
***
***
## 6) Adding files to the servlet project
- Right click on the "**ruThere**" servlet project and select **Show in** -> **System explorer**
- Navigate to **ruThereServlet** -> **src** -> **net** -> **codejava** -> **servlet** and paste the file "**ruThereServlet.java**"
- Navigate to **ruThereServlet** -> **WebContent** -> and paste the file "**index.jsp**"
- Navigate to **ruThereServlet** -> **WebContent** -> **WEB-INF** and paste the file **web.xml**
- Navigate to **ruThereServlet** -> **WebContent** -> **WEB-INF** -> **lib** and paste all the jar files
***
***
## 7) Connecting the java project and servlet project together
- Right click on the "**ruThere**" project and select **Properties**
- Select **Java Build Path** on the left side of the window and select the third tab **Libraries** on the right
- Click **Add library** button on the right side and select **Web App Libraries** then click next
- Click the dropdown arrow box and select the servlet project **ruThereServlet** and click finish
- Click "**Apply and close**" to the next window
- Right click on the "**ruThereServlet**" project and select **Properties**
- Select **Java Build Path** on the left side of the window and select the second tab **Projects** on the right
- Click **Add** button on the right side and check the box **ruThere** project and click OK
- Click "**Apply and close**" to the next window
***
***
## 8) Create ruThere jar file for the servlet project
- Right click on the "**ruThere**" project and select **Export**
- Select **Java** folder and select **JAR file** then click next
- At the bottom part of the window click **browse** and select the location of the servlet WebContent folder by navigating to **ruThereServlet** -> **WebContent** -> **WEB-INF** -> **lib**
- Click finish

**NOTE: It will export with warnings. Just click ok.**
***
***
## 9) Creating a server file with Tomcat v9.0
- Right click on the **ruThereServlet.java** under the **ruThereServlet** project and select **Run as** -> **Run on Server**
- Select **Apache** folder and select **Tomcat v9.0 Server**
- Set Server's Host Name to **localhost**
- Set Server name to **Anything you want** then click next
- For tomcat installation directory, browse for the **Core Folder** of your tomcat v9.0
- For JRE, use the **JRE 1.8.0** version of JRE and click next
- Click Finish

**NOTE: At this point, all the error marks from the main java file and the servlet java file should be resolved**

***
***
## 10) Deleting extra files
- Right click src/test/java folder under ruThere project and select delete
- Open src/main/java folder under ruThere project and delete (default package)
***
