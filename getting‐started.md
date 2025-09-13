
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