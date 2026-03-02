Analizador de Procesos Web - UNACH
Descripción del Proyecto
Este sistema es una plataforma de Inteligencia Académica diseñada para la Universidad Nacional de Chimborazo (UNACH). Su función principal es el monitoreo y procesamiento masivo de heteroevaluaciones docentes, permitiendo analizar más de 1,000 registros en tiempo real mediante una arquitectura robusta y eficiente.

Características Principales
Monitor de Procesos en Tiempo Real: Visualización del estado de procesamiento (Pendiente, Procesando, Enviado) para la carga masiva de docentes.

Dashboard de Inteligencia Académica: Gráficos interactivos de rendimiento por facultad y carrera utilizando Chart.js.

Gestión Individual de Docentes: Buscador avanzado por nombre, carrera o cédula con visualización de fichas técnicas detalladas (P1-P10).

Exportación de Datos: Generación dinámica de reportes en formato CSV basados en los filtros aplicados en el dashboard.

Integración con SQL Server: Uso de procedimientos almacenados (sp_ProcesarEvaluacion) para cálculos complejos y persistencia de datos.

Tecnologías Utilizadas
Frontend: Blazor Web App con Interactive Server Render Mode.

Backend: .NET 9 Web API con controladores desacoplados.

Persistencia: Entity Framework Core con SQL Server/Azure.

Arquitectura: Implementación de Code-Behind (Partial Classes) para una separación clara entre lógica y diseño.

Diseño: Bootstrap 5 con iconos de Bootstrap e integración de animaciones personalizadas.

Estructura del Proyecto
El proyecto sigue una estructura organizada para facilitar el mantenimiento y la escalabilidad:

/Components: Páginas y layouts de la interfaz Blazor.

/Controllers: Endpoints de la API para la gestión de evaluaciones y historial.

/Models: Definición de entidades de base de datos y DTOs ligeros para optimizar el tráfico de red.

/Services: Servicios inyectados para notificaciones y comunicación entre componentes.

Configuración e Instalación
Clonar el repositorio: git clone https://github.com/Chillax1611/AnalizadorProcesosWeb.git.

Configurar la base de datos: Actualizar la cadena de conexión en appsettings.json hacia tu instancia de SQL Server o Azure.

Ejecutar migraciones: dotnet ef database update para crear el esquema de tablas (Evaluaciones, Carreras, Facultades).

Iniciar la aplicación: Presionar F5 en Visual Studio o ejecutar dotnet run.
