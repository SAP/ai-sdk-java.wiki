This guide explains how to integrate the _SAP Cloud SDK for AI_ into your Java project.

In `pom.xml` add the necessary dependencies as you see fit.
```xml
  <dependencies>
    <!-- scope "compile" -->
    <dependency>
      <groupId>com.sap.ai.sdk</groupId>
      <artifactId>core</artifactId>
    </dependency>
    <dependency>
      <groupId>com.sap.ai.sdk.foundationmodels</groupId>
      <artifactId>openai</artifactId>
    </dependency>
    <dependency>
      <groupId>com.sap.ai.sdk</groupId>
      <artifactId>orchestration</artifactId>
    </dependency>
```

Options:

* **~Released artifacts on Maven Central~**

  Currently we're still in development.
  We have not yet released the product.

* **Local Repository Checkout**

  Download repository for a specific branch, tag or `main` by default. Compile the project locally.
  Let Maven install the compiled code to local Maven repository.

* **Use SNAPSHOT Version** (internal only)

  Connect to SAP Common Artifactory, by adjusting the local user `settings.xml` file.
  SNAPSHOT releases are done with inconsistent schedule / on demand.
  
  <details><summary>Step 1: Create an identity token via Artifactory Common website user interface.</summary>
  
  Login to the web UI via certificate or credentials. Click on the _"Generate an Identity Token"_ button. Store the secret 64 char reference token somewhere safe, it will be used in Step 2.
  
  ![image](https://github.com/user-attachments/assets/b8797ac5-75d3-430c-95e0-39782c4afe06)
  
  </details>
  
  <details><summary>Step 2: Locate and alter the <code>~/.m2/settings.xml</code> file to feature the credentials.</summary>
  
  The `settings.xml` file defines server credentials globally and repository URLs according to profile `artifactory.common` (active by default):
    
  ```xml
  <settings xmlns="http://maven.apache.org/SETTINGS/1.0.0" xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance" 
  xsi:schemaLocation="http://maven.apache.org/SETTINGS/1.0.0 http://maven.apache.org/xsd/settings-1.0.0.xsd">
    <servers>
        <server>
            <username>[D/I number]</username>
            <password>[token ~64chars]</password>
            <id>artifactory-common</id>
        </server>
    </servers>
    <profiles>
        <profile>
            <id>artifactory.common</id>
            <pluginRepositories>
                <pluginRepository>
                    <id>artifactory-common</id>
                    <url>https://common.repositories.cloud.sap/artifactory/build-snapshots-cloudsdk/</url>
                </pluginRepository>
            </pluginRepositories>
            <repositories>
                <repository>
                    <id>artifactory-common</id>
                    <url>https://common.repositories.cloud.sap/artifactory/build-snapshots-cloudsdk/</url>
                </repository>
            </repositories>
        </profile>
    </profiles>
    <activeProfiles>
        <activeProfile>artifactory.common</activeProfile>
    </activeProfiles>
  </settings>
  ```
  
  </details>