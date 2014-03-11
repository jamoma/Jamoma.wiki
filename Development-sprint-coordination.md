### A number of upcoming sprints in no particular order

These will be further coordinated and syncronised in upcoming BOD meetings etc.

* Max:
    * C++ development
        * Finalising critical externals functionalities for 0.6
            - j.in%, j.out%
            - j.in=, j.out=
            - j.node
            - j.parameter renamed j.attribute
        * Reimplement rampinp + function + dataspace support
    * Porting
        * Ensuring that all audio modules are ported
        * Ensuring that all video modules are ported
        * Ensuring that all OpenGL modules are ported
        * Ensuring that all spatialisation modules are ported
        * Ensuring that all control modules are ported
        * Ensuring that all components are ported
    * Integration tests
        * Porting all tests to Jamoma 0.6 using testpackage rather than JamomaMaxTest
    * Substitutions
        * Max GUI objects => MaxForLive GUI objects
        * camelCase => under_score renaming
        * j.parameter => j.attribute
        * sur.something~˙ => something=
        * Conclude on reviewing/simplification of attributes for j.attribute and friends
* Core
    * Getting rid of deprecation warnings throughout
