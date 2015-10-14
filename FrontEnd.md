This chapter collects information about the front end part.



# Running Tests:

For writing automatic tests we can use the Jasmine test framework and the Karma test runner. Additionally we install Protractor in case we want to do end-to-end tests later. Firstly, we need to install NodeJS from 
> http://www.nodejs.org

and attach it to our PATH variable. We may need to restart the computer. Secondly we open a console and use the command
> npm -g install karma protractor phantomjs http-server karma-cli karma-phantomjs-launcher karma-jasmine@2_0 karma-ng-html2js-preprocessor

to install Jasmine, Karma and Protractor. In case you get the error "Error: ENOENT, stat 'C:\Users\_username_\AppData\Roaming\npm", try to create the npm folder manually. This is a bug with some NodeJS versions under Windows.

How to write the unit tests:
Have a look at the official Jasmine documentation (http://jasmine.github.io/2.3/introduction.html) to learn about the basics of testing. After that you can look at the existing tests to see how they are structured.

How to run the unit tests:
In the project folder: double-click the file runTests.bat, this should open two consoles. One of them shows the test results and updates every time a javascript file (production code and test code) will be changed. 

Later we can use the command
> npm protractor run

to run the end-to-end tests, however we focus on unit tests right now since end-to-end tests are complex and need valid credentials for certain functionalities.


Example path variables found on one Windows machine where NodeJS was installed in C:\Users\[username]\Programme\nodejs
User-defined "PATH" variable contains:
C:\Users\[username]\AppData\Roaming\npm
System-defined "Path" variable contains:
C:\Users\[username]\Programme\nodejs\