**## Step 1: System Requirements**

* JAVA
* Eclipse (Editor)
* MAVEN
* TOMCAT
* POSTGRES

Add Git hub repositories to the Eclipse and Import project as general project

![img1](https://cloud.githubusercontent.com/assets/17126710/17383107/0b88365c-5989-11e6-89cb-06abd3f7f311.png)

Once the project is imported you will be seeing the following folder structure

![image](https://cloud.githubusercontent.com/assets/17126710/17490579/52adba8e-5d58-11e6-8dd1-543d06526501.png)

The goal here is to convert the project in to Maven (Mavenize the project). Download maven and set up environment variables

![image](https://cloud.githubusercontent.com/assets/17126710/17490666/c487d6da-5d58-11e6-8bd0-df72e39cfd89.png)

## Mavenize Project

* Right click on the project and go to Configure and Convert to Maven Project. It creates a POM (A Project Object Model or POM is the fundamental unit of work in Maven. It is an XML file that contains information about the project and configuration details used by Maven to build the project) file with default jars.
* Make sure to update pom file with all dependency jars. Once jars are added right click on project and go to Maven and     click on Update Project. If you see any errors in pom.xml file clear errors before we go to next step
* The structure of Maven project is based on below folder structure

![image](https://cloud.githubusercontent.com/assets/17126710/17600999/e4e4d7ac-5fba-11e6-8a5a-0313e9bd4191.png)

Place all .java classes under src/main/java, all properties files under src/main/resources
and all.jsp files under src/main/webapp etc.

![image](https://cloud.githubusercontent.com/assets/17126710/17601052/24b79982-5fbb-11e6-9854-5dc809f180c1.png)

Now gohead and build the project, To build on local here is the setup

Right click on project ->Run As->Run Configurations . Add new configuration as follows

![image](https://cloud.githubusercontent.com/assets/17126710/17601134/7a08e954-5fbb-11e6-9d78-876e008e17ac.png)

Maven starts the build process. If the BUILD SUCCESS , go head and run the Tomcat server.
In case of BUILD FAILURE clear all the compilation errors.

Before running Tomcat Server make sure the metadata configuration file is placed under following path
C:\Users\Innovate\apache-tomcat-6.0.45\conf\Catalina\localhost

Here is the metadata.xml file content

<!-- Context configuration file for the Geoportal Web App -->

<Context docBase="metadata" path="/metadata" debug="0" reloadable="true" crossContext="true">
    <Resource name="jdbc/gpt" auth="Container" type="javax.sql.DataSource"
              driverClassName="org.postgresql.Driver"
              url="jdbc:postgresql://localhost:5432/postgres"
              username="geoportal"
              password="geoportal"
              maxActive="20"
              maxIdle="10"
              maxWait="-1" />
</Context>

Now run the Tomcat server and access the following link to check the application.

localhost:8080/metadata/catalog/main/home.page

### Search Page

* Setup Lucene index and assertion in local drive (C:\lucene)
* Update gpt.xml with jndiName, and lucene and assertion paths also enable <SimpleAdapter> for authentication.
* Populate inno_collection_member table with data on Database















