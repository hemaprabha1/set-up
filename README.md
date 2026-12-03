[INFO] Scanning for projects...
[INFO] 
[INFO] [1m-----------------------< [0;36mcom.fss.recon:Ujjivan[0;1m >------------------------[m
[INFO] [1mBuilding Ujjivan 1.0.0-BUILD-SNAPSHOT[m
[INFO]   from pom.xml
[INFO] [1m--------------------------------[ war ]---------------------------------[m
[INFO] Downloading from forplay-legacy: http://forplay.googlecode.com/svn/mavenrepo/oracle/ojdbc6/11.2.0.3/ojdbc6-11.2.0.3.pom
[INFO] Downloading from Central: https://repo.maven.apache.org/maven2/oracle/ojdbc6/11.2.0.3/ojdbc6-11.2.0.3.pom
[WARNING] The POM for oracle:ojdbc6:jar:11.2.0.3 is missing, no dependency information available
[INFO] 
[INFO] [1m--- [0;32mclean:3.2.0:clean[m [1m(default-clean)[m @ [36mUjjivan[0;1m ---[m
[INFO] Downloading from Central: https://repo.maven.apache.org/maven2/org/apache/maven/shared/maven-shared-utils/3.3.4/maven-shared-utils-3.3.4.pom
[INFO] Downloaded from Central: https://repo.maven.apache.org/maven2/org/apache/maven/shared/maven-shared-utils/3.3.4/maven-shared-utils-3.3.4.pom (5.8 kB at 86 kB/s)
[INFO] Downloading from Central: https://repo.maven.apache.org/maven2/org/apache/maven/shared/maven-shared-components/34/maven-shared-components-34.pom
[INFO] Downloaded from Central: https://repo.maven.apache.org/maven2/org/apache/maven/shared/maven-shared-components/34/maven-shared-components-34.pom (5.1 kB at 84 kB/s)
[INFO] Downloading from Central: https://repo.maven.apache.org/maven2/org/apache/maven/maven-parent/34/maven-parent-34.pom
[INFO] Downloaded from Central: https://repo.maven.apache.org/maven2/org/apache/maven/maven-parent/34/maven-parent-34.pom (43 kB at 691 kB/s)
[INFO] Downloading from Central: https://repo.maven.apache.org/maven2/commons-io/commons-io/2.6/commons-io-2.6.pom
[INFO] Downloaded from Central: https://repo.maven.apache.org/maven2/commons-io/commons-io/2.6/commons-io-2.6.pom (14 kB at 348 kB/s)
[INFO] Downloading from Central: https://repo.maven.apache.org/maven2/org/apache/maven/shared/maven-shared-utils/3.3.4/maven-shared-utils-3.3.4.jar
[INFO] Downloaded from Central: https://repo.maven.apache.org/maven2/org/apache/maven/shared/maven-shared-utils/3.3.4/maven-shared-utils-3.3.4.jar (153 kB at 1.6 MB/s)
[INFO] Downloading from Central: https://repo.maven.apache.org/maven2/commons-io/commons-io/2.6/commons-io-2.6.jar
[INFO] Downloaded from Central: https://repo.maven.apache.org/maven2/commons-io/commons-io/2.6/commons-io-2.6.jar (215 kB at 1.3 MB/s)
[INFO] Deleting D:\Ujjivan Cloud\reconv5.6.0_ujjivan_cloud_dev\target
[INFO] 
[INFO] [1m--- [0;32mresources:3.3.1:resources[m [1m(default-resources)[m @ [36mUjjivan[0;1m ---[m
[WARNING] Using platform encoding (UTF-8 actually) to copy filtered resources, i.e. build is platform dependent!
[INFO] Copying 48 resources from src\main\resources to target\classes
[INFO] 
[INFO] [1m--- [0;32mcompiler:2.5.1:compile[m [1m(default-compile)[m @ [36mUjjivan[0;1m ---[m
[WARNING] File encoding has not been set, using platform encoding UTF-8, i.e. build is platform dependent!
[INFO] Compiling 904 source files to D:\Ujjivan Cloud\reconv5.6.0_ujjivan_cloud_dev\target\classes
[INFO] -------------------------------------------------------------
[ERROR] COMPILATION ERROR : 
[INFO] -------------------------------------------------------------
[ERROR] bootstrap class path not set in conjunction with -source 1.7
D:\Ujjivan Cloud\reconv5.6.0_ujjivan_cloud_dev\src\main\java\com\fss\recon\crypto\SecurityUtils.java:[1601,64] error: unmappable character for encoding UTF8
[ERROR] D:\Ujjivan Cloud\reconv5.6.0_ujjivan_cloud_dev\src\main\java\SecurityUtils.java:[1479,64] error: unmappable character for encoding UTF8
[ERROR] D:\Ujjivan Cloud\reconv5.6.0_ujjivan_cloud_dev\src\main\java\com\fss\recon\core\controller\InstitutionConfigureController.java:[648,16] error: unmappable character for encoding UTF8
[ERROR] D:\Ujjivan Cloud\reconv5.6.0_ujjivan_cloud_dev\src\main\java\com\fss\recon\core\controller\InstitutionConfigureController.java:[986,16] error: unmappable character for encoding UTF8
[ERROR] D:\Ujjivan Cloud\reconv5.6.0_ujjivan_cloud_dev\src\main\java\com\fss\recon\core\controller\InstitutionConfigureController.java:[1209,16] error: unmappable character for encoding UTF8
[ERROR] D:\Ujjivan Cloud\reconv5.6.0_ujjivan_cloud_dev\src\main\java\com\fss\recon\dashboard\util\MenuConstants.java:[4,14] error: unmappable character for encoding UTF8
[ERROR] D:\Ujjivan Cloud\reconv5.6.0_ujjivan_cloud_dev\src\main\java\com\fss\recon\core\daoimpl\InstitutionDaoImpl.java:[2031,16] error: unmappable character for encoding UTF8
[ERROR] D:\Ujjivan Cloud\reconv5.6.0_ujjivan_cloud_dev\src\main\java\com\fss\recon\core\daoimpl\InstitutionDaoImpl.java:[2323,16] error: unmappable character for encoding UTF8
[INFO] 8 errors 
[INFO] -------------------------------------------------------------
[INFO] [1m------------------------------------------------------------------------[m
[INFO] [1;31mBUILD FAILURE[m
[INFO] [1m------------------------------------------------------------------------[m
[INFO] Total time:  16.466 s
[INFO] Finished at: 2026-12-03T11:03:14+05:30
[INFO] [1m------------------------------------------------------------------------[m
[ERROR] Failed to execute goal [32morg.apache.maven.plugins:maven-compiler-plugin:2.5.1:compile[m [1m(default-compile)[m on project [36mUjjivan[m: [1;31mCompilation failure[m: Compilation failure: 
[ERROR] bootstrap class path not set in conjunction with -source 1.7
[ERROR] D:\Ujjivan Cloud\reconv5.6.0_ujjivan_cloud_dev\src\main\java\com\fss\recon\crypto\SecurityUtils.java:[1601,64] error: unmappable character for encoding UTF8
[ERROR] D:\Ujjivan Cloud\reconv5.6.0_ujjivan_cloud_dev\src\main\java\SecurityUtils.java:[1479,64] error: unmappable character for encoding UTF8
[ERROR] D:\Ujjivan Cloud\reconv5.6.0_ujjivan_cloud_dev\src\main\java\com\fss\recon\core\controller\InstitutionConfigureController.java:[648,16] error: unmappable character for encoding UTF8
[ERROR] D:\Ujjivan Cloud\reconv5.6.0_ujjivan_cloud_dev\src\main\java\com\fss\recon\core\controller\InstitutionConfigureController.java:[986,16] error: unmappable character for encoding UTF8
[ERROR] D:\Ujjivan Cloud\reconv5.6.0_ujjivan_cloud_dev\src\main\java\com\fss\recon\core\controller\InstitutionConfigureController.java:[1209,16] error: unmappable character for encoding UTF8
[ERROR] D:\Ujjivan Cloud\reconv5.6.0_ujjivan_cloud_dev\src\main\java\com\fss\recon\dashboard\util\MenuConstants.java:[4,14] error: unmappable character for encoding UTF8
[ERROR] D:\Ujjivan Cloud\reconv5.6.0_ujjivan_cloud_dev\src\main\java\com\fss\recon\core\daoimpl\InstitutionDaoImpl.java:[2031,16] error: unmappable character for encoding UTF8
[ERROR] D:\Ujjivan Cloud\reconv5.6.0_ujjivan_cloud_dev\src\main\java\com\fss\recon\core\daoimpl\InstitutionDaoImpl.java:[2323,16] error: unmappable character for encoding UTF8
[ERROR] -> [1m[Help 1][m
[ERROR] 
[ERROR] To see the full stack trace of the errors, re-run Maven with the [1m-e[m switch.
[ERROR] Re-run Maven using the [1m-X[m switch to enable full debug logging.
[ERROR] 
[ERROR] For more information about the errors and possible solutions, please read the following articles:
[ERROR] [1m[Help 1][m http://cwiki.apache.org/confluence/display/MAVEN/MojoFailureException
