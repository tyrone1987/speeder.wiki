# Speeder JPA Generator 🚀

**Generador de código JPA basado en Maven Plugin con soporte para múltiples bases de datos**

## ✨ Características

- ✅ Generación automática de entidades JPA
- ✅ Soporte para MySQL, PostgreSQL, SQL Server, Derby
- ✅ Plantillas Freemarker personalizables
- ✅ Integración con Maven y Gradle
- ✅ Código abierto (GPL v2.0)

## 📦 Módulos Principales

- **speeder-jpa-maven-plugin** - Plugin Maven principal
- **speeder-jpa-data-model** - Modelo de datos central
- **speeder-jpa-provider-tpl-freemarker** - Motor de plantillas
- **speeder-jpa-provider-script-*** - Generadores para cada BD

## 🎯 Quick Start

```xml
<plugin>
    <groupId>io.github.tyrone1987</groupId>
    <artifactId>speeder-jpa-maven-plugin</artifactId>
    <version>1.0.2</version>
</plugin>