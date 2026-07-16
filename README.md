# ControlEscolar-Lab

## 📚 Objetivo del Laboratorio

ControlEscolar-Lab es un laboratorio de aprendizaje integral para un curso de **Ingeniería de Software** que sigue el **SDLC (Software Development Life Cycle)**. Durante este curso, se desarrollará una aplicación completa de gestión escolar aplicando principios de ingeniería de software, buenas prácticas de desarrollo y metodologías profesionales.

## 📋 Descripción del Proyecto

El proyecto consiste en desarrollar un **Sistema de Gestión Escolar (Control Escolar)** que permitirá administrar:
- Información de estudiantes
- Calificaciones y evaluaciones
- Horarios y asignaturas
- Reportes académicos

Este sistema servirá como vehículo educativo para aprender y practicar:
- Análisis y diseño de software
- Arquitectura de aplicaciones
- Desarrollo con Entity Framework Core
- Gestión de bases de datos
- Control de versiones con Git
- Metodologías de desarrollo profesional

## 🛠️ Tecnologías

El proyecto utilizará las siguientes tecnologías y herramientas:

| Tecnología | Versión | Propósito |
|-----------|---------|----------|
| **C#** | 12.0+ | Lenguaje de programación |
| **.NET** | 8.0 | Framework principal |
| **Windows Forms** | - | Interfaz de usuario (UI) |
| **Entity Framework Core** | 8.0+ | ORM para acceso a datos |
| **SQL Server** | 2019+ | Motor de base de datos |
| **Git** | 2.40+ | Control de versiones |
| **GitHub** | - | Repositorio remoto y colaboración |

## 🔄 Metodología SDLC

El desarrollo seguirá las fases del SDLC:

1. **Planificación**: Definición de requisitos y alcance
2. **Análisis**: Estudio detallado de necesidades
3. **Diseño**: Creación de arquitectura y modelos (UML, ER)
4. **Implementación**: Desarrollo del código
5. **Pruebas**: QA y validación
6. **Despliegue**: Entrega de la solución
7. **Mantenimiento**: Soporte y mejoras continuas

## 📁 Organización del Repositorio

```
ControlEscolar-Lab/
│
├── README.md                 # Este archivo
├── .gitignore              # Exclusiones para Git
│
├── docs/                   # Documentación del proyecto
│   ├── requerimientos/     # Especificaciones y requisitos
│   ├── uml/                # Diagramas UML y diseño
│   ├── base-datos/         # Documentación de BD
│   └── evidencias/         # Reportes y evidencias del curso
│
├── src/                    # Código fuente (futuro)
│   └── README.md           # Instrucciones sobre la solución
│
├── database/               # Artefactos de base de datos
│   ├── scripts/            # Scripts SQL y migraciones
│   └── backups/            # Respaldos de BD
│
└── resources/              # Recursos complementarios
    └── README.md           # Materiales de apoyo
```

### Descripción de Carpetas

- **docs/**: Almacena toda la documentación del proyecto (requisitos, diseños, diagramas)
- **src/**: Contendrá la solución de Visual Studio y los proyectos C#
- **database/**: Scripts SQL, migraciones y respaldos
- **resources/**: Imágenes, PDFs, materiales de apoyo y referencias

## 📝 Convenciones de Commits

### Formato de Mensaje de Commit

```
<tipo>: <descripción corta>

<descripción detallada (opcional)>

<referencias (opcional)>
```

### Tipos de Commits Permitidos

- `feat`: Nueva funcionalidad
- `fix`: Corrección de bugs
- `docs`: Cambios en documentación
- `style`: Cambios de formato (sin afectar código)
- `refactor`: Refactorización de código
- `perf`: Mejoras de rendimiento
- `test`: Adición o modificación de pruebas
- `chore`: Cambios en herramientas o configuración

### Ejemplos

```
feat: agregar módulo de calificaciones
docs: actualizar diagrama ER de base de datos
fix: corregir validación en formulario de estudiantes
refactor: organizar estructura de carpetas
```

### Reglas

✅ **Hacer**:
- Escribir en español o inglés (ser consistente)
- Usar imperativos ("agregar", "corregir", no "agregado", "corregido")
- Mantener mensajes concisos pero descriptivos
- Referenciar issues o PRs cuando sea relevante

❌ **No hacer**:
- Mensajes genéricos ("update", "fix stuff")
- Mensajes en mayúsculas innecesarias
- Cambios no relacionados en un solo commit

## 📂 Convenciones de Ramas

- `main`: Rama principal (versión estable)
- `develop`: Rama de desarrollo
- `feature/<nombre>`: Para nuevas funcionalidades
- `bugfix/<nombre>`: Para correcciones
- `docs/<nombre>`: Para cambios de documentación

## 📄 Licencia

Este proyecto está bajo licencia **MIT**. Consulta el archivo [LICENSE](LICENSE) para más detalles.

```
MIT License

Permission is hereby granted, free of charge, to any person obtaining a copy
of this software and associated documentation files (the "Software"), to deal
in the Software without restriction, including without limitation the rights
to use, copy, modify, merge, publish, distribute, sublicense, and/or sell
copies of the Software, and to permit persons to whom the Software is
furnished to do so, subject to the following conditions:

The above copyright notice and this permission notice shall be included in all
copies or substantial portions of the Software.
```

## 🎯 Próximos Pasos

Este repositorio contiene la estructura base del proyecto. Durante el curso, se irán completando:

1. Documentación detallada de requisitos
2. Diagramas UML (casos de uso, clases, secuencias)
3. Modelo de base de datos (ER)
4. Solución y proyectos de Visual Studio
5. Código C# con Entity Framework Core
6. Scripts SQL y migraciones
7. Pruebas unitarias e integración
8. Reportes y evidencias de aprendizaje

## 👨‍💻 Autor

**Curso de Ingeniería de Software**

---

**Última actualización**: 2024 | Versión: 1.0
