Import to Eclipse
==========================

1. Execute in shell: mvn clean install -DskipTests 
2. edit pom.xml
   - remove license check
   - add os.detected.classifier
```xml
    <profiles>
        <profile>
            <id>default</id>
            <activation>
                <activeByDefault>true</activeByDefault>
            </activation>
            <properties>
            	<os.detected.name>linux</os.detected.name>
      	        <os.detected.arch>x86_64</os.detected.arch>
      		<os.detected.classifier>linux-x86_64</os.detected.classifier>
            </properties>
        </profile>
    </profiles>
    ...
                        </lifecycleMappingMetadata>
                    </configuration>
                </plugin>
<!--                 <plugin> -->
<!--                     <groupId>com.mycila</groupId> -->
<!--                     <artifactId>license-maven-plugin</artifactId> -->
<!--                     <version>3.0</version> -->
<!--                     <configuration> -->
<!--                         <header>${main.dir}/license-header-template.txt</header> -->
<!--                         <properties> -->
    ...
<!--                     </executions> -->
<!--                 </plugin> -->
            </plugins>
        </pluginManagement>
        <plugins>
<!--             <plugin> -->
<!--                 <groupId>com.mycila</groupId> -->
<!--                 <artifactId>license-maven-plugin</artifactId> -->
<!--             </plugin> -->

```
3. edit application/pom.xml
   - remove org.xolstice.maven.plugins protobuf-maven-plugin, org.codehaus.mojo build-helper-maven-plugin
```xml
                </executions>
            </plugin>
<!--             <plugin> -->
<!--                 <groupId>org.xolstice.maven.plugins</groupId> -->
<!--                 <artifactId>protobuf-maven-plugin</artifactId> -->
<!--             </plugin> -->
<!--             <plugin> -->
<!--                 <groupId>org.codehaus.mojo</groupId> -->
<!--                 <artifactId>build-helper-maven-plugin</artifactId> -->
<!--             </plugin> -->
        </plugins>
    </build>
```