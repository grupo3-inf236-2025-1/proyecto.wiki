Los objetivos del proyecto llevado a cabo, son el desarrollar una plataforma web que resuelva la gestión y aplicación de ensayos PAES, permitiendo a docentes, alumnos y encargados el poder administrar los resultados de una manera eficiente y limpia al usuario. 
Dentro de este, se despliegan objetivos específicos, como lo sería el implementar una interfaz web responsiva, también desarrollar un banco de preguntas junto a un módulo de creación de ensayos e integrar con API's educativas.
Los criterios de éxito, van con realizar los objetivos específicos dentro del marco de tiempo acotado, cumpliendo con los lineamientos entregados en las distintas pautas.

## Objetivo General

Desarrollar una plataforma web funcional que permita la creación, gestión y aplicación de evaluaciones tipo PAES, con categorización de contenidos, generación automatizada de formularios y autenticación mediante las API privadas de la institución solicitante.

---

## Objetivos Específicos

1. **Diseñar y desarrollar un sistema CRUD** para la gestión de evaluaciones PAES.
2. **Implementar categorización** de asignaturas y preguntas asociadas a las evaluaciones.
3. **Desarrollar un generador de formularios aleatorios**, permitiendo establecer pesos por categoría de pregunta.
4. **Incorporar control de acceso y roles** diferenciados para usuarios "docente" y "estudiante".
5. **Integrar autenticación mediante APIs privadas** de la institución usando login por correo institucional.
6. **Sincronizar la información de usuarios (docentes y estudiantes)** con los datos provistos por las APIs institucionales.

---

## Criterios de Éxito

| Criterio                                   | Descripción                                                                              | Indicador de Éxito                                                                       |
| ------------------------------------------ | ---------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------- |
| **Funcionalidad del CRUD de evaluaciones** | La plataforma permite crear, editar, eliminar y ver evaluaciones.                        | CRUD funcional y sin errores. Pruebas unitarias aprobadas.                               |
| **Gestión de categorías**                  | Las preguntas se pueden categorizar por ramo y tipo.                                     | Las preguntas están correctamente categorizadas.                                         |
| **Generación aleatoria de formularios**    | Se pueden generar formularios automáticamente, respetando pesos asignados por categoría. | Los formularios cumplen con la distribución esperada.                                    |
| **Gestión de usuarios por rol**            | El sistema diferencia claramente entre docentes y estudiantes, con permisos adecuados.   | No se detectan violaciones de permisos en pruebas funcionales.                           |
| **Autenticación vía API institucional**    | El login con correo institucional funciona correctamente y autentica usuarios válidos.   | Todos los casos de prueba de login pasan satisfactoriamente.                             |
| **Carga de datos desde APIs**              | Los usuarios se sincronizan correctamente con los datos reales de la institución.        | La totalidad de los datos importados coinciden con la fuente (salvo casos particulares). |
