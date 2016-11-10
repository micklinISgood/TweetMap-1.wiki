Installation, [download](http://maven.apache.org/install.html)
```
unzip apache-maven-3.3.9-bin.zip
```
	
```
vim ~/.bash_profile
```
Append bin location to ~/.bash_profile

```
export PATH=/Users/micklin/Downloads/apache-maven-3.3.9/bin:$PATH
``` 
update bash_profile
```
source ~/.bash_profile
```

Try the maven-exec-plugin. From there:
```
mvn exec:java -Dexec.mainClass="com.example.Main"
```
This will run your class in the JVM. You can use -Dexec.args="arg0 arg1" to pass arguments.

If you're doing this regularly, you can add the parameters into the pom.xml as well:
```
<plugin>
  <groupId>org.codehaus.mojo</groupId>
  <artifactId>exec-maven-plugin</artifactId>
  <version>1.2.1</version>
  <executions>
    <execution>
      <goals>
        <goal>java</goal>
      </goals>
    </execution>
  </executions>
  <configuration>
    <mainClass>com.example.Main</mainClass>
    <arguments>
      <argument>foo</argument>
      <argument>bar</argument>
    </arguments>
  </configuration>
</plugin>
```