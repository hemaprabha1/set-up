

Priority 1
Search your machine for:
Plain Text
ojdbc6.jar
 how to search this 


Tell me whether Remove is enabled for:
Plain Text
json-taglib-0.4.1.jar
jdt-compiler-3.1.1.jar remove button is enabled 


Priority 3
Check :
Plain Text
Does the folder exist? this folder doesn't exist

Perfect. We now know exactly what to do.

1. Search for ojdbc6.jar
In Windows:

Open File Explorer
Click This PC
In the search box (top right), type:


ojdbc6.jar
Wait for the search to finish.

Also search:



ojdbc*.jar
Sometimes you'll find:



ojdbc6.jar
ojdbc7.jar
ojdbc8.jar
Since you already have:



D:\client32 12c
check these folders manually too:



D:\client32 12c
D:\ORACLEXE
Look for:



jdbc
lib
product
instantclient
2. Remove the old json-taglib and jdt entries
Since Remove is enabled:

Go to:



Project Properties
→ Java Build Path
→ Libraries
Remove:



json-taglib-0.4.1.jar
jdt-compiler-3.1.1.jar
Reason:

json-taglib-0.4.1.jar is already available in Maven Dependencies.
jdt-compiler-3.1.1.jar is an old external reference from another developer's laptop.
Then:



Apply
→ Apply and Close
3. Ignore D:\Product for now
Since:



D:\Product
doesn't exist, those jars were from someone else's machine.

Remove these build path entries too:



edb-jdbc18.jar
postgresql-42.7.0 1.jar
We can add the correct drivers later when your team gives the DB setup details.

After removing all 4 entries
Remove:



json-taglib-0.4.1.jar
jdt-compiler-3.1.1.jar
edb-jdbc18.jar
postgresql-42.7.0 1.jar
Then run:



Right Click Project
→ Maven
→ Update Project
Then:



Project
→ Clean
Expected result
The remaining errors should likely become only:



Missing artifact oracle:ojdbc6:11.2.0.3
Can not find tag library descriptor for FusionCharts
Tomcat runtime unbound (if not configured)
Tell me how many errors remain after removing those 4 library entries and cleaning the project.






Description	Resource	Path	Location	Type
Can not find the tag library descriptor for "http://www.fusioncharts.com/jsp/core"	incidentDashboard.jsp	/Ujjivan/src/main/webapp/WEB-INF/dashboard	line 4	JSP Problem
Missing artifact oracle:ojdbc6:jar:11.2.0.3	pom.xml	/Ujjivan	line 432	Maven Dependency Problem
oracle:ojdbc6:jar:11.2.0.3 was not found in http://forplay.googlecode.com/svn/mavenrepo during a previous attempt. This failure was cached in the local repository and resolution is not reattempted until the update interval of forplay-legacy has elapsed or updates are forced	pom.xml	/Ujjivan	line 432	Language Servers
oracle:ojdbc6:jar:11.2.0.3 was not found in https://repo.maven.apache.org/maven2 during a previous attempt. This failure was cached in the local repository and resolution is not reattempted until the update interval of Central has elapsed or updates are forced	pom.xml	/Ujjivan	line 432	Language Servers
The container 'Maven Dependencies' references non existing library 'C:\Users\hemaprabhag\.m2\repository\oracle\ojdbc6\11.2.0.3\ojdbc6-11.2.0.3.jar'	Ujjivan		Build path	Build Path Problem
The project cannot be built until build path errors are resolved	Ujjivan		Unknown	Java Problem
 these are the errors now

Excellent. 🎉 You've gone from a broken project to only 6 errors, and really there are only 2 actual issues left.

Remaining Issue 1: Oracle JDBC Driver (Main Blocker)
Current errors:



Missing artifact oracle:ojdbc6:jar:11.2.0.3


The container 'Maven Dependencies' references non existing library
C:\Users\hemaprabhag\.m2\repository\oracle\ojdbc6\11.2.0.3\ojdbc6-11.2.0.3.jar
Do this now
Search your system for:



ojdbc6.jar
or



ojdbc*.jar
Especially check:



D:\client32 12c
D:\ORACLEXE
If you find:



ojdbc6.jar
tell me the full path.

If you don't find it, ask your teammate:

Can you share the ojdbc6.jar (version 11.2.0.3) used by the project? Maven cannot resolve oracle:ojdbc6:11.2.0.3.

This is the only dependency currently preventing Maven from building successfully.

Remaining Issue 2: FusionCharts JSP Library
Error:



Can not find the tag library descriptor for
http://www.fusioncharts.com/jsp/core
This does not stop the whole project from building.

It means:



jsp isn’t fully supported. Syntax highlighting is based on Plain Text.

<%@ taglib prefix="fc" uri="http://www.fusioncharts.com/jsp/core" %>
exists in:



incidentDashboard.jsp
but the FusionCharts JSP jar is missing.

We'll handle this after the Oracle driver issue, because right now Oracle is the true blocker.

What NOT to worry about anymore
✅ AWS jars fixed

✅ Jackson jars fixed

✅ HTTPClient jars fixed

✅ json-taglib fixed

✅ PostgreSQL/EDB manual references removed

✅ KMS Patch references removed

Also Configure Tomcat
I noticed earlier:



Apache Tomcat v8.0 (unbound)
If not already done:



Window
→ Preferences
→ Server
→ Runtime Environments
→ Add
→ Apache Tomcat v8.0
Point it to:



D:\apache-tomcat-8.0.32
Then Apply and Close.

Next Step
Please search:



ojdbc*.jar
on your laptop and tell me exactly what files you find and their locations.

Once we get ojdbc6.jar, we can likely reduce the errors to just the FusionCharts warning and be ready to deploy.






ojdbc6.jar this is not present in D:\client32 12c
D:\ORACLEXE but i have other bank setup in my system and when i search ojdbc6.jar in m pc i am getting multiple search result
Perfect! That's actually what I hoped to hear. ✅

If Windows is showing multiple ojdbc6.jar files, then you probably don't need to download anything.

Do this
When you search for:



ojdbc6.jar
send me either:

A screenshot of the search results, or
The full paths of the files found.
For example:



D:\SomeBank\lib\ojdbc6.jar
D:\AnotherProject\WEB-INF\lib\ojdbc6.jar
C:\Oracle\...
What we'll do next
If one of the results is:



ojdbc6.jar
we can copy it into Maven's expected location:



C:\Users\hemaprabhag\.m2\repository\oracle\ojdbc6\11.2.0.3\
and rename it to:



ojdbc6-11.2.0.3.jar
Then run:



Right Click Project
→ Maven
→ Update Project
and the Oracle error should disappear.

Important
Do not randomly choose one yet.

Some projects use:



ojdbc6.jar
ojdbc7.jar
ojdbc8.jar
and the version matters.

Send me the search results (or screenshot), and I'll tell you which file is the safest one to use for this Java 1.7 project. Since your project is configured for:



<java-version>1.7</java-version>
an ojdbc6.jar from another Java 7-era banking application is usually exactly what we need.






image.png
i am getting like this
Perfect! 🎉 This screenshot shows exactly what we need.

I can see:



D:\SadadRecon\.m2_5.5.9\repository\oracle\ojdbc6\11.2.0.3\ojdbc6-11.2.0.3.jar
and it is a real JAR file (size ~2.58 MB), not just a .lastUpdated file.

Fix Oracle Error
Step 1: Open this folder


D:\SadadRecon\.m2_5.5.9\repository\oracle\ojdbc6\11.2.0.3\
You should see:



ojdbc6-11.2.0.3.jar
Step 2: Create the target folder
Go to:



C:\Users\hemaprabhag\.m2\repository\oracle\ojdbc6\
If folders don't exist, create:



oracle
└── ojdbc6
    └── 11.2.0.3
So final path becomes:



C:\Users\hemaprabhag\.m2\repository\oracle\ojdbc6\11.2.0.3
Step 3: Copy the JAR
Copy:



D:\SadadRecon\.m2_5.5.9\repository\oracle\ojdbc6\11.2.0.3\ojdbc6-11.2.0.3.jar
to



C:\Users\hemaprabhag\.m2\repository\oracle\ojdbc6\11.2.0.3\
Step 4: Refresh Maven
In Eclipse:



Right Click Ujjivan
→ Maven
→ Update Project
→ Force Update of Snapshots/Releases
→ OK
Then:



Project
→ Clean
Expected Result
These errors should disappear:



Missing artifact oracle:ojdbc6:jar:11.2.0.3


The container 'Maven Dependencies' references non existing library
C:\Users\hemaprabhag\.m2\repository\oracle\ojdbc6\11.2.0.3\ojdbc6-11.2.0.3.jar
After that, you will most likely be left with only:



Can not find the tag library descriptor for
http://www.fusioncharts.com/jsp/core
which is a separate FusionCharts JSP library issue and usually much easier to fix.

👉 Copy the JAR, run Maven Update + Clean, and tell me how many errors remain afterward.






Description	Resource	Path	Location	Type
Can not find the tag library descriptor for "http://www.fusioncharts.com/jsp/core"	incidentDashboard.jsp	/Ujjivan/src/main/webapp/WEB-INF/dashboard	line 4	JSP Problem
Compiling for Java version '1.7' is no longer supported. Minimal supported version is '1.8'	Base64.java	/Ujjivan/src/main/java	line 0	Java Problem
Compiling for Java version '1.7' is no longer supported. Minimal supported version is '1.8'	LoggerUpdater.java	/Ujjivan/src/test/java	line 0	Java Problem
oracle:ojdbc6:jar:11.2.0.3 was not found in http://forplay.googlecode.com/svn/mavenrepo during a previous attempt. This failure was cached in the local repository and resolution is not reattempted until the update interval of forplay-legacy has elapsed or updates are forced	pom.xml	/Ujjivan	line 432	Language Servers
oracle:ojdbc6:jar:11.2.0.3 was not found in https://repo.maven.apache.org/maven2 during a previous attempt. This failure was cached in the local repository and resolution is not reattempted until the update interval of Central has elapsed or updates are forced	pom.xml	/Ujjivan	line 432	Language Servers

Very good progress. The Oracle JAR is now being picked up because the original "Missing artifact oracle:ojdbc6:jar:11.2.0.3" error is gone. You're down to 3 real issues:

1. Java 1.7 is not supported (Current blocker)
You now have:



Compiling for Java version '1.7' is no longer supported.
Minimal supported version is '1.8'
This means your Eclipse/Maven compiler is using a newer JDK that refuses to compile Java 7 source level.

Check your Java version
Open Command Prompt and run:



java -version
and



javac -version
Tell me the output.

Also check installed JDKs
Look in:



C:\Program Files\Java
and tell me what folders are there.

Examples:



jdk1.8.0_202
jdk-17
jdk-21
2. Oracle warning remains in Maven cache
These two messages:



oracle:ojdbc6:jar:11.2.0.3 was not found...
are usually cached messages.

After we fix Java, run:



Right Click Project
→ Maven
→ Update Project
→ Force Update of Snapshots/Releases
If the jar is correctly copied, these warnings normally disappear.

3. FusionCharts JSP library


Can not find the tag library descriptor for
http://www.fusioncharts.com/jsp/core
This is likely due to a missing FusionCharts JSP jar.

Don't spend time on it yet.

First let's fix the Java version issue because the project cannot build until that is resolved.

Next step
Send me:



java -version
javac -version
and tell me what is inside:



C:\Program Files\Java
Once I know your installed JDK versions, I'll tell you exactly how to configure Eclipse for this Java 7-era project.






java version "17.0.4.1" 2022-08-18 LTS
Java(TM) SE Runtime Environment (build 17.0.4.1+1-LTS-2)
Java HotSpot(TM) 64-Bit Server VM (build 17.0.4.1+1-LTS-2, mixed mode, sharing) this result in cmd for java -version 


jdk 1.8.0_291 
jdk-17.0.4.1
jdk 1.8.0_291

You've used your daily chat limit. Please try again tomorrow.Share feedback
