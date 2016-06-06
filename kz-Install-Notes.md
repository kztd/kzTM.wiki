1. Use clone button to download .zip
2. Open eclipse w/o a project
3. Import existing project from .zip
4. Now select the project -> Project/Properties  

   -> Java Build Path  

          -> Source Tab make sure the following 6 folders are included: /config, /core/src, /core/test, /trade/src,
                   /trade/test and /strategies.   

          -> Libraries Tab:  

                    Add Jars and select all jars in the /lib dir (lib dir missing is ok too)  

          -> add External Jars   

                select tools.jar from C:\Program Files\Java\jdk1.8.0_91\lib (current Java SE install directory)  

          -> remove missing old version of tools.jar (if needed)  

          -> Add Library and select JUnit select JUnit4 from the dropdown and finish.  

   - 