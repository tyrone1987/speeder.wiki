# 🚀 Getting Started with Speeder JPA Generator

<div align="center">
  
![Speeder JPA](https://via.placeholder.com/800x200/2D3748/FFFFFF?text=Speeder+JPA+Generator)
*Generación inteligente de código JPA para tus proyectos*

[📖 Full Documentation](https://github.com/tyrone1987/speeder/wiki) | 
[🐛 Report Issues](https://github.com/tyrone1987/speeder/issues) |
[💬 Discussions](https://github.com/tyrone1987/speeder/discussions)

</div>

## 📦 Quick Installation

### 1. Add the Maven Plugin

```xml
<!-- Add to your pom.xml -->
<build>
    <plugins>
        <plugin>
            <groupId>io.github.tyrone1987</groupId>
            <artifactId>speeder-jpa-maven-plugin</artifactId>
            <version>1.0.1</version>
            <configuration>
                <modelFile>src/main/resources/model.xml</modelFile>
                <outputDirectory>target/generated-sources</outputDirectory>
                <databaseType>mysql</databaseType>
            </configuration>
            <executions>
                <execution>
                    <phase>generate-sources</phase>
                    <goals>
                        <goal>generate</goal>
                    </goals>
                </execution>
            </executions>
        </plugin>
    </plugins>
</build>