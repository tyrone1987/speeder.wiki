
---

## 🚀 **2. GETTING STARTED (`Getting-Started.md`)**
```markdown
# Getting Started 🚀

## Prerrequisitos

- Java 17+
- Maven 3.6+
- Base de datos compatible (MySQL, PostgreSQL, etc.)

## Instalación rápida

### 1. Agregar el plugin a tu pom.xml

```xml
<build>
    <plugins>
        <plugin>
            <groupId>io.github.tyrone1987</groupId>
            <artifactId>speeder-jpa-maven-plugin</artifactId>
            <version>1.0.2</version>
            <configuration>
                <modelFile>src/main/resources/model.xml</modelFile>
                <outputDirectory>target/generated-sources</outputDirectory>
                <databaseType>mysql</databaseType>
            </configuration>
        </plugin>
    </plugins>
</build>