# .yml files and workflows #

A .yml is a runner file. the workflow (runner) is on a virtual machine provided by github. (everything here i described needs to be defined inside the workflow file) it will clone the contents of the repository and then use vcpkg to clone all the required libraries. Then it create a build folder, cd into it and run the proper cmake and build commands. after that it will package up the output and upload it to the artifacts.

(Explanation by Allie/Bruhmoent)