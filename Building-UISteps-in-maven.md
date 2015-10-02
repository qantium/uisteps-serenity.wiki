### 1. Using serenity maven archetype
Create maven projet from **serenity-junit-archetype** or **serenity-jbehave-archetype**.
Add to your project pom.xml:
#### To section repositories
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