Welcome to the com.castsoftware.uc.ms.enterprise.library.blackboxes wiki!
>Warning: The Extension described in this document is delivered as-is. This Extension is made available by CAST User Community and governed by Open Source License. Please consider all necessary steps to validate and to test the Extension in your environment before using it in production.        
The extension is published under GNU LGPL v3 open source license


>Urgent Notice 'FIXED in v2.5.0): **Since 8.3.20** (see AIPCORE-1658 = Split blackboxing of SQL injection and C/S links used by the analyzer) this extension is not sufficient for .Net accurrate C/S links.    
Each `Database.write` should be also duplicated with a definition `Database.Link`.    

# Table of content
- [Introduction](#introduction)
- [In what situation should you install this extension?](#situation)
- [CAST AIP versions compatibility](#AIPcompatibility)
- [Supported DBMS servers](#SupportedDBMS)
- [Configuration instructions](#Configuration)
- [Operation instructions](#Operation)
   - [Source preparation and analysis configuration instructions](#preparation)
   - [Analysis processing](#Analysis)
   - [Checks to be performed upon analysis](#Checks)
- [What results can you expect?](#expect)
   - [List of quality rules](#rules)
- [Known issues](#KnownIssues)
- [Limitations and potential enhancements](#Limitations)

<a name="introduction"></a>
# Introduction 
This extension provides a blackbox file used for C/S link resolution inside the .NET analyzer.     
This must be used even when the User Input Security Data Flow Analyzer is not enabled, since .NET Analyzer uses by default CASTIL for accurate C/S links resolution (dataflow mode).      

<a name="situation"></a>
# In what situation should you install this extension?
When your .NET application uses `MS Enterprise Library` to write to log files and/or to access the database.    

There have been several releases of the Microsoft Enterprise Library, each of which includes the Microsoft.Practices.EnterpriseLibrary.Data library:

* Enterprise Library 1.0: This was the first release of the `Enterprise Library`, which was released in January 2005.
* Enterprise Library 2.0: This release was released in June 2006, including the `Data Access Application Block`, which is now known as the `Microsoft.Practices.EnterpriseLibrary.Data library`.
* Enterprise Library 3.0: This release was released in January 2007.
* Enterprise Library 4.0: This release was released in June 2008.
* Enterprise Library 5.0: This release was released in April 2011.
* Enterprise Library 6.0: This release was released in October 2013.

How can one notice such a configuration is required ?   

1. When either Logging or Data MS Enterprise Library assembly is referenced in a .csproj or .vbproj file.   

Sample for Logging:  
~~~xml
    <Reference Include="Microsoft.Practices.EnterpriseLibrary.Logging, Version=5.0.414.0, Culture=neutral, PublicKeyToken=31bf3856ad364e35, processorArchitecture=MSIL">
      <SpecificVersion>False</SpecificVersion>
      <HintPath>..\Binaries\Microsoft.Practices.EnterpriseLibrary.Logging.dll</HintPath>
    </Reference>
~~~

Sample for Data:  
~~~xml
    <Reference Include="Microsoft.Practices.EnterpriseLibrary.Data, Version=6.0.0.0, Culture=neutral, PublicKeyToken=31bf3856ad364e35, processorArchitecture=MSIL">
      <SpecificVersion>False</SpecificVersion>
      <HintPath>..\External\Microsoft.Practices.EnterpriseLibrary.Data.dll</HintPath>
    </Reference>
~~~

2. When a logging or SQL access method from MS Enterprise Library is listed as not defined in the .NET analysis log :    

This is a Information type of message like the following:     
   `No implementation found for method "[Microsoft.Practices.EnterpriseLibrary.Data]Microsoft.Practices.EnterpriseLibrary.Data.Database.BeginExecuteNonQuery([System.Data]System.Data.Common.DbCommand,[mscorlib]System.AsyncCallback,[mscorlib]System.Object)" at C:\CAST\AipNode\data\deploy\my_app\main_sources\....\MyDataAccess.cs (257,13)->(267,21)`

This message means that the .Net Analyzer encoutered a call of that method and it has neither an implementation (.i.e. a .cs source file) nor a definition (standard or custom) for the method BeginExecuteNonQuery of the class Microsoft.Practices.EnterpriseLibrary.Data.Database.   

So the engine responsible to create accurate C/S links does not know it is a Database.link method.   
For each Database.link method defined, this engine tries to resolve the value of the parameter configured in the definition, and once resolved, creates assured C/S link to the tables, views and procedures found in the SQL statement.   

So when you read such Information message in log, you know there is a great chance you have a missing link to the database.  A configuration must be done, which is the purpose of this extension.   


List of supported libraries and classes (partial support) for the last release :    

| Library name             | namespace or class               | promoted in AIP since V. |promoted in .Net Analyzer since V. |
| -------------------------|:-------------------------------- |:------------------------ |:--------------------------------- |
| MS Enterprise Library    | Microsoft.Practices.EnterpriseLibrary.Data.Database     | 8.3.26  |not yet                      |
| MS Enterprise Library    | Microsoft.Practices.EnterpriseLibrary.Logging.LogWriter | 8.3.26  |not yet                      |


Upside (not yet supported) :      none    

>Warning: (from https://www.loggly.com/blog/benchmarking-5-popular-net-logging-libraries/) Microsoft recently changed the way its framework works from version 5 to 6. In version 5.0, the coder could make a static call to log functions, but we encountered numerous obstacles to get EntLib to work with version 6.0. The setup time for EntLib downgrades this library even though it was the second fastest.    




<a name="AIPcompatibility"></a>
# CAST AIP versions compatibility

This extension is compatible with **all AIP versions from 8.3.3** and above, and will be also in future versions.   
However, due to the promotion of Database.write methods in AIP 8.3.26, some definition would be in double for Security Analyzer.   
For .Net Analyzer, the definitions are required for accurate C/S links.   

<a name="SupportedDBMS"></a>
# Supported DBMS servers

This extension is compatible with the following DBMS servers (hosting the Analysis Service):

| CAST AIP release       | CSS2 and CSS3 | Oracle | Microsoft |
| -----------------------|:----:|:------:|:--------: |
| All supported releases |   ![Supported](https://github.com/CAST-Extend/resourceALT/blob/master/check.png)  |    ![Supported](https://github.com/CAST-Extend/resourceALT/blob/master/check.png)   |    ![Supported](https://github.com/CAST-Extend/resourceALT/blob/master/check.png)    | 


<a name="Configuration"></a>
# Configuration instructions

Once registered, this extension is integrated to the normal process of CAST analysis.

<a name="Operation"></a>
# Operation instructions

<a name="preparation"></a>
## Source preparation and analysis configuration instructions
Follow the process described in [Dataflow SME kit](https://extend.castsoftware.com/V2/packages/com.castsoftware.labs.dataflow.sme.kit)

<a name="Analysis"></a>
## Analysis processing

Analysis will be conducted as follow:       
Follow the process described in [Dataflow SME kit](https://extend.castsoftware.com/V2/packages/com.castsoftware.labs.dataflow.sme.kit)    
You should define all methods encountered in the dataflow search, unless they will stop the search.    

<a name="Checks"></a>
## Checks to be performed upon analysis

As for any analysis, the following checks must be performed in order to ensure correct results:       
* Check the logs described below:     
**SecurityAnalyzer.log**     
1) Check that the custom blackbox named **`MS.Enterprise.Library.Data+Logger.2.4.0`** (version will vary) has been loaded correctly as follow:              

At the begining of Security Analyzer log, or inside the .Net Anlayzer log.   

2019-09-02 19:24:30,179 [1] INFO  Adding blackbox C:\ProgramData\CAST\CAST\Extensions\com.castsoftware.uc.ms.enterprise.library.blackboxes.2.4.0\configuration\blackboxes\MS.Enterprise.Library.Data+Logger.blackbox.xml    
2019-09-02 19:24:30,180 [1] INFO  Validating MS.Enterprise.Library.Data+Logger.2.4.0    
2019-09-02 19:24:30,215 [1] WARN  A method overrides that existing method: [cast#lib]Database.write([cast#lib]!!0)    
2019-09-02 19:24:30,216 [1] WARN  A method overrides that existing method: [cast#lib]Database.write([cast#lib]!!0)    
2019-09-02 19:24:30,216 [1] WARN  A method overrides that existing method: [cast#lib]Database.write([cast#lib]!!0)    
2019-09-02 19:24:30,216 [1] WARN  A method overrides that existing method: [cast#lib]Database.write([cast#lib]!!0)    
2019-09-02 19:24:30,216 [1] WARN  A method overrides that existing method: [cast#lib]Database.write([cast#lib]!!0)    
2019-09-02 19:24:30,216 [1] WARN  A method overrides that existing method: [cast#lib]Database.write([cast#lib]!!0)    
2019-09-02 19:24:30,216 [1] WARN  A method overrides that existing method: [cast#lib]Database.write([cast#lib]!!0)    
2019-09-02 19:24:30,216 [1] WARN  A method overrides that existing method: [cast#lib]Log.write([cast#lib]!!0)    
2019-09-02 19:24:30,216 [1] WARN  A method overrides that existing method: [cast#lib]Log.write([cast#lib]!!0)    
2019-09-02 19:24:30,216 [1] WARN  A method overrides that existing method: [cast#lib]Log.write([cast#lib]!!0)    
2019-09-02 19:24:30,216 [1] WARN  A method overrides that existing method: [cast#lib]Log.write([cast#lib]!!0)    
2019-09-02 19:24:30,216 [1] WARN  A method overrides that existing method: [cast#lib]Log.write([cast#lib]!!0)    
2019-09-02 19:24:30,216 [1] WARN  A method overrides that existing method: [cast#lib]Log.write([cast#lib]!!0)    
2019-09-02 19:24:30,216 [1] WARN  A method overrides that existing method: [cast#lib]Log.write([cast#lib]!!0)    
2019-09-02 19:24:30,216 [1] WARN  A method overrides that existing method: [cast#lib]Log.write([cast#lib]!!0)    
2019-09-02 19:24:30,216 [1] WARN  A method overrides that existing method: [cast#lib]Log.write([cast#lib]!!0)    
2019-09-02 19:24:30,217 [1] WARN  A method overrides that existing method: [cast#lib]Log.write([cast#lib]!!0)    
2019-09-02 19:24:30,217 [1] WARN  A method overrides that existing method: [cast#lib]Log.write([cast#lib]!!0)    
2019-09-02 19:24:30,217 [1] WARN  A method overrides that existing method: [cast#lib]Log.write([cast#lib]!!0)    
2019-09-02 19:24:30,217 [1] WARN  A method overrides that existing method: [cast#lib]Log.write([cast#lib]!!0)    


2) Check that the search **!!!Process flaw 15 of 22: Log forging** has couple of entrypoints (the number of calls to logging target methods (info, warn, debug, fatal, verbose, ...). This is the number of flaw searches.     
**`Tested= 0 entrypoints, Found= 0 flaws`**     would be the sign that either the application does not use MS Enterprise Library logging directly, or that the blackbox did not apply correctly.    

Same with **!!!Process flaw 7 of 22: SQL injection & Second order SQL injection**.     
Note: the number of searches varies depending on your AIP release. Could be 22, 23, 25,... : "of 22" is for AIP 8.3.15.    


<a name="expect"></a>
# What results can you expect?

Flaw searches for following QRs will be enabled for .NET applications using MS Enterprise library (Logging or Data modules).     
"Avoid Log forging vulnerabilities"    
"Avoid Log forging vulnerabilities through API requests"  
"Avoid SQL injection vulnerabilities"   
"Avoid SQL injection vulnerabilities through API requests"   
"Avoid second order SQL injection"                  (do need a Database.read additional definition to work fully)   
"Avoid second order Regular expression injection"   (do need a Database.read additional definition to work fully)
"Avoid cross-site scripting (persistent)"           (do need a Database.read additional definition to work fully)


Starting from these newly defined targets, the searches will try to resolve the parameters and eventually find a tainted input.      

<a name="rules"></a>
## List of quality rules

none


<a name="KnownIssues"></a>
# Known issues

- none

<a name="Limitations"></a>
# Limitations and potential enhancements

- methods other than logging or SQL access should be defined as collection, in order to favor DF engine not to stop on undefined methods (DF inside .NET Analyzer does not use on-the-fly algorithm).    

-  define same SQL targets also for [cast#lib]Database.read, to enable correctly a series of QRs like "Avoid second order SQL injection". (QR new in AIP 8.2.15) 

- IMPORTANT findings, since AIPCORE-1585 (8.3.20 & 1.2.4), the target should be named **Database.link** for C/S links. 
Fixed in Release 2.5.0.           


## Release Notes

## Version 2.4.0 Release Notes
* Initial publication, after several private tests of first target definition
*  Defines 7 target methods for Log Forging
*  Defines 8 target methods for SQL injection

## Version 2.5.0 Release Notes
* Added **Database.link** for C/S links created by .Net Analyzer. Introduced in 8.3.20 & 1.2.4.  

## Version 2.6.0 Release Notes  
* Added **Database.link** definition for 3 additional methods for C/S links created by .Net Analyzer. 

## Version 2.6.1 Release Notes  
* Added **Database.link** definition for 1 additional method for C/S links created by .Net Analyzer. 
* Changed 1 AddInParameter() signature definition from collection to sanitization.   
* Renamed 2 backup files to avoid duplicated loading introduced in 2.6.0.   

## Version 2.6.2 Release Notes  
* Added **Database.link** definition for 1 additional method for C/S links created by .Net Analyzer.  
* Added several methods as collection   

## Version 2.7.0 Release Notes  
* Future release based on feedback and systematic research  