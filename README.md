# SistemaDelta

Sistema web para automatizar los procesos administrativos y académicos de una universidad pública que hasta ahora los llevaba de forma manual.

Proyecto semestral de la materia **Calidad de Software**, cursada en el primer semestre de tercer año de la Licenciatura en Ingeniería de Software (Universidad Tecnológica de Panamá).

---

## Problema y objetivo

En la universidad que tomamos como caso de estudio, la matrícula, el registro de notas y asistencia, la comunicación entre profesores y estudiantes y la creación de carreras y grupos se hacían manualmente. Esto genera errores, retrasos y poca trazabilidad.

**SistemaDelta** centraliza esos procesos en una sola aplicación con tres portales según el rol del usuario: estudiante, profesor y administrador.

## Funcionalidades

### Portal del estudiante
- Consultar sus notas por materia, con la nota final calculada automáticamente.
- Solicitar inscripción o retiro de una materia y ver el estado de sus solicitudes.
- Enviar mensajes a los profesores que dictan clase en su carrera y recibir notificaciones.
- Ver los avisos publicados para él.

### Portal del profesor
- Ver sus grupos y los estudiantes asignados, e identificar estudiantes en riesgo académico.
- Registrar notas por componente (parcial 1, parcial 2, proyecto y examen final).
- Registrar la asistencia diaria de cada grupo.
- Publicar avisos para un grupo o de forma general.
- Enviar y recibir mensajes internos.
- Dashboard de inicio con sus grupos activos y notas pendientes reales.

### Portal del administrador
- Aprobar o rechazar solicitudes de inscripción y retiro.
- Crear carreras (con facultad, materias y salones), grupos con horario y aula, y usuarios estudiantes y profesores.
- Reasignar o quitar profesores de grupos, y ajustar la capacidad de los grupos y los créditos de las materias.
- Autorizar modificaciones extra de notas y consultar el historial de cambios.
- Publicar, editar y archivar avisos institucionales.
- Reportes: promedio de notas por materia y por carrera, aprobados y reprobados, inscritos y cupos disponibles, carga académica de profesores, porcentaje de asistencia y un dashboard con estadísticas generales.

## Reglas de negocio implementadas

| Regla | Detalle |
|---|---|
| Ponderación de la nota final | Parcial 1 (25 %), parcial 2 (25 %), proyecto (20 %) y examen final (30 %) |
| Modificación de notas | Máximo 3 cambios por componente y estudiante; más requieren autorización del administrador |
| Historial de notas | Cada cambio guarda la nota anterior, la nueva y la fecha |
| Materias activas | Un estudiante puede tener como máximo 6 materias activas |
| Retiro de materias | El retiro conserva notas y asistencia; la inscripción pasa a estado "retirado" |
| Carreras | Cada carrera se crea con exactamente 6 materias |
| Salones | Máximo 3 salones por materia; no se permite choque de aula ni de profesor en el mismo horario |
| Mensajería | Un estudiante solo puede escribir a profesores de su propia carrera (validado en el servidor) |
| Contraseñas | Se almacenan cifradas con SHA-256 |
| Acceso | Cada servlet valida la sesión y el rol antes de responder |

## Tecnologías

| Capa | Tecnología |
|---|---|
| Lenguajes | Java 21, JSP, HTML, CSS, JavaScript y SQL |
| Servidor | Apache Tomcat 9 (Servlets 4.0 / JSP) |
| Base de datos | MySQL (XAMPP), conexión mediante JDBC |
| IDE | Eclipse |
| Calidad | SonarQube (análisis estático) |

## Arquitectura

Aplicación web en capas, con separación entre presentación, control y acceso a datos:

```
src/main/
├── java/com/delta/
│   ├── servlet/   Controladores: login, logout, admin, matrícula, notas,
│   │              asistencia, grupos, avisos y mensajes
│   ├── dao/       Acceso a datos (patrón DAO) para cada módulo
│   ├── modelo/    Clases de dominio (Usuario, Aviso, Mensaje, Asistencia, ...)
│   └── util/      Conexión a la base de datos y utilidades de matrícula
├── resources/     Scripts SQL de apoyo
└── webapp/        Vistas JSP de los tres portales y configuración (web.xml)
database/          Scripts SQL: esquemas, llaves foráneas y datos iniciales
docs/              Documentación de calidad y planes de diseño
```

## Calidad de software

Al ser un proyecto de la materia Calidad de Software, el repositorio incluye la documentación de aseguramiento de calidad, verificada contra el código fuente:

- [`docs/matriz_trazabilidad_corregida.md`](docs/matriz_trazabilidad_corregida.md): 40 requisitos funcionales trazados a sus casos de prueba.
- [`docs/matriz_no_funcional.md`](docs/matriz_no_funcional.md): 18 requisitos no funcionales (seguridad, integridad de datos, usabilidad, mantenibilidad, etc.) con su nivel de cobertura.
- [`docs/casos_prueba_corregidos.md`](docs/casos_prueba_corregidos.md): casos de prueba con sus pasos y resultados esperados.
- [`docs/plan_carreras_salones_horarios.md`](docs/plan_carreras_salones_horarios.md): diseño del módulo de carreras, salones y horarios.
- Análisis estático con **SonarQube** (`sonar-project.properties`).

## Instalación y ejecución

**Requisitos:** JDK 21, Apache Tomcat 9, MySQL (por ejemplo con XAMPP) y Eclipse con las herramientas de desarrollo web (o cualquier IDE que despliegue en Tomcat).

1. Clona el repositorio:
   ```bash
   git clone https://github.com/LKing14/SistemaDelta.git
   ```
2. Crea la base de datos `sistema_delta` en MySQL y ejecuta los scripts de la carpeta `database/` (y `src/main/resources/crear_usuarios_schema.sql`) para crear y completar las tablas.
3. Revisa los datos de conexión en `src/main/java/com/delta/util/ConexionDB.java`. Por defecto usa `jdbc:mysql://localhost:3306/sistema_delta`.
4. Importa el proyecto en Eclipse como proyecto web dinámico y asócialo a un servidor Apache Tomcat 9.
5. Inicia Tomcat y abre `http://localhost:8080/` en el navegador.

## Alcance y limitaciones conocidas

SistemaDelta es un proyecto académico y está pensado para correr en un entorno local. Estas limitaciones están documentadas en la matriz de requisitos no funcionales:

- La comunicación usa HTTP sin cifrar (sin HTTPS).
- La conexión a la base de datos usa las credenciales por defecto de XAMPP.
- No hay bloqueo de cuenta tras intentos fallidos de inicio de sesión.
- No se realizaron pruebas de carga ni de alta disponibilidad.

## Autores

Proyecto desarrollado en equipo para la materia Calidad de Software, Universidad Tecnológica de Panamá.
