Welcome to the com.castsoftware.labs.mumps wiki!

>Warning: The Extension described in this document is delivered as-is. This Extension is made available by CAST Labs Community and governed by Open Source License. Please consider all necessary steps to validate and to test the Extension in your environment before using it in production.        
The extension is published under GNU LGPL v3 open source license

***

# Table of content
- [Introduction](#introduction)
- [In what situation should you install this extension?](#situation)
- [Use cases](#usecases)
- [CAST AIP versions compatibility](#aipcompatibility)
- [Supported DBMS servers](#supporteddbms)
- [Configuration instructions](#configuration)
- [Operation instructions](#Operation)
   - [Source preparation and analysis configuration instructions](#preparation)
   - [Analysis processing](#analysis)
   - [Checks to be performed upon analysis](#checks)
- [What results can you expect?](#expect)
   - [List of custom objects](#objects)
   - [List of links between custom objects](#links)
   - [List of links with other objects](#linksother)
   - [Sample graphical view in Enlighten](#graphical)
   - [List of quality rules](#rules)
- [Known issues](#KnownIssues)
- [Limitations and potential enhancements](#limitations)
- [Release Notes](#rn)

<a name="introduction"></a>
# Introduction 
This is an extension for the MUMPS Language.

<a name="situation"></a>
# In what situation should you install this extension?
If your application contains MUMPS source code and you want to view these object types and their links with other objects, then you should install this extension.

<a name="usecases"></a>
# Use cases

This extension provides the following support:
* **Knowledge Discovery** : a green tick indicates that Knowledge Discovery with CAST Imaging is supported, as far as links accuracy permits
* **Function Points (transactions)**: a green tick indicates that OMG Function Point counting and Transaction Risk Index are supported
* **Sizing**: a green tick indicates that the quality model can measure technical sizes
* **Quality**: a green tick indicates that a minimum set of Quality Rules exists

| Knowledge Discovery | FP count  | Sizing | Quality |
|:-------------------:|:---------:|:------:|:-------:|
| ![](https://github.com/CAST-Extend/resourceALT/blob/master/check.png) | ![](https://github.com/CAST-Extend/resourceALT/blob/master/check.png) | ![](https://github.com/CAST-Extend/resourceALT/blob/master/check.png) | ![](https://github.com/CAST-Extend/resourceALT/blob/master/check.png)| 

<a name="aipcompatibility"></a>
# CAST AIP versions compatibility

This extension is compatible with all AIP versions from 8.3.3, and will be also in future versions.
It relies on UA and Extension SDK.   
Furthermore, it has been tested with:    
- CAST AIP 8.3.49  

<a name="supporteddbms"></a>
# Supported DBMS servers

This extension is compatible with the following DBMS servers (hosting the Analysis Service):

| CAST AIP release       | CSS3 | CSS4 | PG on Linux|
| -----------------------|:----:|:------:|:--------: |
| All supported releases |   ![Supported](https://github.com/CAST-Extend/resourceALT/blob/master/check.png)  |    ![Supported](https://github.com/CAST-Extend/resourceALT/blob/master/check.png)   |    ![Supported](https://github.com/CAST-Extend/resourceALT/blob/master/error.png)    | 

<a name="configuration"></a>
# Configuration instructions

Once registered, this extension is integrated to the normal process of CAST analysis.


<a name="operation"></a>
# Operation instructions

* Download the extension from CAST Extension Downloader
  * The CAST Extension Downloader is provided along with the CAST Installation
* Install with CAST Server Manager
  * Installing an extension with new CAST Schemas
    * Launch CAST Server Manager from windows start menu and connect to the CAST Storage Service or commercial RDBMS that   is hosting your existing CAST schemas.
    * Click Schema Installation or Database Installation on the toolbar
    * Select either Application Analytics platform installation or Additional Analysis platform as per your requirements, then click Next.
    * If you have downloaded any extensions with the CAST Extension Downloader (i.e. you have extensions located in %PROGRAMDATA%\CAST\CAST\Extensions), you will see Select Extension to Install view
    * You now need to choose the Version you would like to install with CAST Server Manager. To do so use the drop down list in the Version column
    * Once extension is selected for installation, click the Next button to continue.
    * The CAST schema installation options will now be displayed.
    * Click to Proceed to start the installation.
    * On completion of the CAST schema installation process, your chosen extensions will also have been installed
* Installing an extension with existing CAST schemas
  * Launch CAST Server Manager from the Windows Start menu and connect to the CAST Storage Service or commercial RDBMS that is hosting your existing CAST schemas.
  * Existing CAST schemas are listed in the CAST Server Manager window - if they have been installed as a "combined" installation (i.e. all at the same time) then they will be grouped together. Schemas that have been installed separately, will be listed separately.
  * You must install the extensions to all the schemas used by your target Application
Simply right click the "combined group" schema and then select Manage Extensions, you will see Select Extension to Install view
  * You now need to choose the Version you would like to install with CAST Server Manager. To do so use the drop down list in the Version column
  * Once extension is selected for installation, click the Next button to continue
  * The CAST schema installation options will now be displayed
  * Click to Proceed to start the installation
  * On completion of the CAST schema installation process, your chosen extensions will also have been installed


<a name="preparation"></a>
## Source preparation and analysis configuration instructions

The following points indicate how to extract source code, give instructions for source code delivery, all elements that are to be given to a technology Subject Matter Expert who has access and authorizations to source code repositories:
The source code for MUMPS  need to be delivered with the following file extensions:

|Source Code Type                   | Required Extension |  Mandatory/Optional | Comments   |
| --------------------------------- | ----------------- |  ------------------ | -------------   |
| MUMPS Source files           | *.M;*.MPS   | Mandatory   | N/A   |



<a name="analysis"></a>
## Analysis processing

Analyze your delivered application source code in the CAST Management Studio using a User Defined UA Job by Selecting MUMPS from the technology list.


<a name="checks"></a>

## Checks to be performed upon analysis

Once the Extension has been used in the CAST AIP analysis/snapshot process, this sections describes the typical outputs, results that can be expected, depending on the extension type. It present, the typical outputs, objects and links in case of extension of technology coverage that can be displayed in CAST Enlighten


<a name="expect"></a>
# What results can you expect?

The following objects will be displayed in CAST Enlighten.

|icon|Object ID   |Object Type   | Description |  
| ---| ----------------|:----------------|:----------------|
| <img src="https://raw.githubusercontent.com/CAST-Extend/com.castsoftware.labs.MUMPSflutter/main/MUMPSFLUTTERAbstractClass.ico" alt="Abstract Class" width="32" height="32"> |MUMPSFLUTTERAbstractClass|MUMPSFLUTTER Abstract Class|
| <img src="https://raw.githubusercontent.com/CAST-Extend/com.castsoftware.labs.MUMPSflutter/main/MUMPSFLUTTERClass.ico" alt="Class" width="32" height="32" >|MUMPSFLUTTERClass|MUMPSFLUTTER Class|
| <img src="https://raw.githubusercontent.com/CAST-Extend/com.castsoftware.labs.MUMPSflutter/main/MUMPSFLUTTERMethodFunction.ico" alt="Method or Function" width="32" height="32"> |MUMPSFLUTTERMethodFunction|MUMPSFLUTTER Method or Function|
| <img src="https://raw.githubusercontent.com/CAST-Extend/com.castsoftware.labs.MUMPSflutter/main/MUMPSFLUTTERVariable.ico" alt="Variable" width="32" height="32"> |MUMPSFLUTTERVariable|MUMPSFLUTTER Variable|
| <img src="https://raw.githubusercontent.com/CAST-Extend/com.castsoftware.labs.MUMPSflutter/main/MUMPSFLUTTERLambda.ico" alt="Lambda Function" width="32" height="32"> |MUMPSFLUTTERLambda|MUMPSFLUTTER Lambda Function|
| <img src="https://raw.githubusercontent.com/CAST-Extend/com.castsoftware.labs.MUMPSflutter/main/MUMPSFLUTTERWidget.ico" alt="Widget" width="32" height="32"> |MUMPSFLUTTERWidget|MUMPSFLUTTER Widget|
| <img src="https://raw.githubusercontent.com/CAST-Extend/com.castsoftware.labs.MUMPSflutter/main/MUMPSFLUTTERUntVariable.ico" alt="Untyped Variable" width="32" height="32"> |MUMPSFLUTTERUntVariable|MUMPSFLUTTER Untyped Variable|
| <img src="https://raw.githubusercontent.com/CAST-Extend/com.castsoftware.labs.MUMPSflutter/main/MUMPSFLUTTERUntMethodFunction.ico" alt="Untyped Method or Function" width="32" height="32"> |MUMPSFLUTTERUntMethodFunction|MUMPSFLUTTER Untyped Method or Function|

 
This translates to the following in CAST Enlighten: 

<a name="links"></a>
# List of links between custom objects
| link type       | Caller type    | Callee type     | Comment                                                         | 
| ----------------|:---------------|:----------------|:----------------------------------------------------------------|
|includeLink      |SourceFile	   |MUMPSFLUTTERClass| 																   |   
|  		          |          	   |MUMPSFLUTTERAbstractClass| |   
|  		          |          	   |MUMPSFLUTTERMethodFunction| |   
|  		          |          	   |MUMPSFLUTTERVariable| |   
|  		          |          	   |MUMPSFLUTTERUntVariable| |   
|  		          |          	   |MUMPSFLUTTERUntMethodFunction| |   
|inheritExtendLink|MUMPSFLUTTERClass|MUMPSFLUTTERClass| |   
|  		          |          |MUMPSFLUTTERAbstractClass| |   
|accessLink|MUMPSFLUTTERMethodFunction|MUMPSFLUTTERClass| |   
|  		   |MUMPSFLUTTERUntMethodFunction          |MUMPSFLUTTERAbstractClass| |   
|callLink|MUMPSFLUTTERClass|MUMPSFLUTTERClass|Some searches to super calls and deep references from |
|  		          |          	   ||methods to their children variables are suppressed to  |
|  		          |          	   ||improve performances. They can be reactivated by means of  |
|  		          |          	   ||flags in Python sources.|   
|  		 |MUMPSFLUTTERAbstractClass|MUMPSFLUTTERMethodFunction||   
|  		 |MUMPSFLUTTERMethodFunction|MUMPSFLUTTERVariable||   
|  		 |MUMPSFLUTTERUntMethodFunction|MUMPSFLUTTERUntVariable||   
|  		 |MUMPSFLUTTERWidget|MUMPSFLUTTERUntMethodFunction| |   
|  		 |MUMPSFLUTTERLambda|| |   

<a name="linksother"></a>
# List of links with other  objects


<a name="graphical"></a>
# Sample graphical view in Enlighten


<a name="rules"></a>
# List of quality rules
None

<a name="knownIssues"></a>
# Known issues

- none

<a name="limitations"></a>
# Limitations and potential enhancements

- none

<a name="rn"></a>
# Release Notes

## Version 1.0.0 Release Notes
* Initial version created by Cast Labs Community.

