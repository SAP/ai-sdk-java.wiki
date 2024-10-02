This guide explains how to integrate the _SAP Cloud SDK for AI_ into your Java project.

Options:

* **~Released artifacts on Maven Central~**

  Currently we're still in development.
  We have not yet released the product.

* **Local Repository Checkout**

  Download repository for a specific branch, tag or `main` by default. Compile the project locally.
  Let Maven install the compiled code to local Maven repository.

* **Use SNAPSHOT Version**

  Connect to SAP Common Artifactory, by adjusting the local user `settings.xml` file.
  SNAPSHOT releases are done with inconsistent schedule / on demand.
  
  <details><summary>Step 1: Create an identity token via Artifactory Common website user interface.</summary>
  
  Login to the web UI via certificate or credentials. Click on the _"Generate an Identity Token"_ button. Store the secret 64 char reference token somewhere safe, it will be used in Step 2.
  
  ![image](https://github.com/user-attachments/assets/b8797ac5-75d3-430c-95e0-39782c4afe06)
  
  </details>