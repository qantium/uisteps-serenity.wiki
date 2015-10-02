### 1. Using serenity maven archetype
Create maven projet from **serenity-junit-archetype** or **serenity-jbehave-archetype**.
Add to your project pom.xml:
##### To the section repositories
```
<repository>
    <snapshots>
       <enabled>false</enabled>
    </snapshots>
    <id>central</id>
    <name>bintray</name>
    <url>http://jcenter.bintray.com</url>
</repository>
```
##### To the END of the sectiondepencies
```
<dependency>
    <groupId>com.qantium</groupId>
    <artifactId>uisteps-serenity</artifactId>
    <version>1.6</version>
</dependency>
```