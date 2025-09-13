
---

## 🚀 **2. GETTING STARTED (`Getting-Started.md`)**
```markdown
# 🚀 Guía Rápida

## 1. Agregar el plugin

```xml
<build>
    <plugins>
        <plugin>
            <groupId>io.github.tyrone1987</groupId>
            <artifactId>speeder-jpa-maven-plugin</artifactId>
            <version>1.0.1</version>
            <configuration>
                <modelFile>src/main/resources/model.xml</modelFile>
                <databaseType>mysql</databaseType>
            </configuration>
        </plugin>
    </plugins>
</build>

## 2. Crear archivo modelo

```xml
<!-- src/main/resources/model.xml -->
<model>
    <entities>
        <entity name="User">
            <field name="id" type="Long" primaryKey="true"/>
            <field name="name" type="String" length="100"/>
            <field name="email" type="String" unique="true"/>
        </entity>
    </entities>
</model>```
