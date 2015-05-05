**You may want to provide parameters to your build**. For example, these parameters can be 
* server url to deploy/test application 
* download repository url
* login/password to connect a repository
* whether or not to run code coverage while testing
* ....

Say you want to inject "mavenRepoUrl" with value "http://my.maven/repo".

**Jerkar provides 3 ways to inject the parameters**, each corresponding to a level of configuration :

1. add `mavenRepoUrl=http://my.maven/repo` to [Jerkar install dir]/options.properties 

2.  or add `mavenRepoUrl=http://my.maven/repo` to[User home]/.jerkar/options.properties

3.  or mention `-mavenRepoUrl=http://my.maven/repo` in the command line while running Jerkar

3) will override 2) and 2) will override 1). 

**Jerkar provides 2 ways to get the injected parameters :**  
* use `org.jerkar.JkOption.get("mavenRepoUrl")` to get the value
* or add a field called "mavenRepoUrl" annotated with @JkOption in your script as 

```java
public class MyScript extends JkBuild {

   String mavenRepoUrl = "http://my.default.repo";
   ....
} 
```
 
Jerkar will auto-cast string option to the target field type. See `JkUtilsString#parse(Class,String)` method implementation for details.