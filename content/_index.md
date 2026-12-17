---
title: "Escalado y optimización de bases de datos MySQL"
description: "Consultoría de bases de datos de Nicola Strappazzon: escalado, buenas prácticas, optimización de rendimiento y costes, migraciones y uso seguro de IA. Especialista en MySQL y ProxySQL; experiencia en PostgreSQL, ClickHouse y Elasticsearch."

nav:
  - { label: "Servicios", href: "#servicios" }
  - { label: "Casos", href: "#casos" }
  - { label: "Sobre mí", href: "#sobre-mi" }
  - { label: "Artículos", href: "blog/" }
  - { label: "Preguntas", href: "#faq" }
cta_short: "Contactar"

hero:
  eyebrow: "Consultoría especializada en bases de datos"
  title: "Que tu base de datos no sea lo que frene tu crecimiento."
  lead: "Ocúpate del negocio y del producto; del rendimiento y el escalado me ocupo yo. Trabajo codo con codo con tu equipo en MySQL y ProxySQL, con buenas prácticas, diagnóstico basado en datos y costes ajustados a lo que de verdad necesitas. Hablas siempre con quien hace el trabajo."
  pillars: ["Escalado", "Buenas prácticas", "Optimización", "Costes ajustados"]
  primary: "Pide una valoración gratuita"
  secondary: "Ver servicios"
  note: "Respuesta en menos de 24 h laborables."
  card:
    title: "Informe de salud · MySQL 8.0"
    subtitle: "Ejemplo de hallazgos de una auditoría"
    items:
      - { status: "bad",  text: "innodb_buffer_pool_size al 18 % de la RAM" }
      - { status: "bad",  text: "12 consultas sin índice en el top 20 del slow log" }
      - { status: "warn", text: "Réplica con picos de retraso de 340 s" }
      - { status: "warn", text: "ProxySQL sin reglas de lectura/escritura" }
      - { status: "ok",   text: "Backups diarios verificados con restauración" }
    footer: "Cada hallazgo incluye impacto, prioridad y solución."

clients:
  title: "Empresas que han confiado en DeBeAndo"

problems:
  eyebrow: "¿Te suena?"
  title: "Señales de que tu base de datos necesita atención"
  items:
    - { title: "La aplicación va lenta y nadie sabe por qué", text: "Consultas que antes tardaban milisegundos ahora tardan segundos, y el problema solo aparece en hora punta." }
    - { title: "Cada cambio de esquema da miedo", text: "Los ALTER TABLE bloquean tablas, obligan a ventanas de mantenimiento o simplemente se posponen." }
    - { title: "El crecimiento os pilla sin preparar", text: "Picos de tráfico que saturan el servidor, réplicas con retraso y una arquitectura que no se diseñó para escalar." }
    - { title: "Backups que nadie ha restaurado", text: "Existen copias, pero no hay certeza de cuánto se tarda en recuperar ni de si funcionarán." }
    - { title: "Recursos que no se corresponden con la carga", text: "Se sube de instancia en vez de arreglar la causa, o se paga por capacidad que nadie usa." }
    - { title: "No hay un DBA en el equipo", text: "Los desarrolladores apagan fuegos de base de datos en lugar de construir producto." }

services:
  eyebrow: "Servicios"
  title: "Lo que hago por tu base de datos"
  lead: "Puedes empezar con un proyecto acotado o contar conmigo de forma continua. Tú decides el nivel de implicación."
  items:
    - icon: "ha"
      title: "Escalado y arquitectura"
      text: "Preparo tu base de datos para crecer: más tráfico, más datos y más equipos, sin sorpresas ni paradas."
      points:
        - "Estrategias de escalado: réplicas, particionado y sharding"
        - "Replicación, failover y balanceo con ProxySQL"
        - "Planificación de capacidad y alta disponibilidad"
        - "Upgrades de versión y migraciones a la nube o entre proveedores, sin parar el servicio"
        - "Infraestructura como código (Terraform, Ansible, Kubernetes)"
      ideal: "Ideal antes de un crecimiento, un lanzamiento o un cambio de escala."
    - icon: "speed"
      title: "Optimización de rendimiento y costes"
      text: "Elimino los cuellos de botella y ajusto los recursos a la carga real: ni más, ni menos."
      points:
        - "Análisis de consultas lentas y planes de ejecución"
        - "Reescritura de consultas e indexación"
        - "Tuning de memoria, I/O y concurrencia"
        - "Dimensionado de instancias y almacenamiento"
        - "Medición antes y después de cada cambio"
      ideal: "Ideal si hay lentitud, timeouts o recursos mal dimensionados."
    - icon: "audit"
      title: "Auditoría y buenas prácticas"
      text: "Revisión completa de tu entorno de datos frente a buenas prácticas, para saber dónde estás y qué riesgos tienes."
      points:
        - "Configuración del servidor y del motor"
        - "Modelo de datos, índices y tipos de datos"
        - "Seguridad, usuarios y permisos, y apoyo en auditorías de cumplimiento (SOC 2)"
        - "Backups, replicación y recuperación ante desastres"
        - "Informe priorizado con plan de acción"
      ideal: "Ideal como primer paso o para poner orden antes de crecer."
    - icon: "support"
      title: "DBA remoto"
      text: "Un DBA senior para tu proyecto, sin el coste de contratar a tiempo completo."
      points:
        - "Monitorización y alertas (Grafana, Prometheus)"
        - "Mantenimiento y actualizaciones"
        - "Revisión de migraciones y cambios de esquema"
        - "Atención a incidentes con tiempos de respuesta pactados"
        - "Bolsa de horas mensual flexible"
      ideal: "Ideal para equipos sin DBA interno."

ai:
  eyebrow: "Inteligencia artificial"
  title: "IA aplicada a tus bases de datos, con criterio"
  lead: "La IA acelera el desarrollo y la operación, pero sin control puede llevar a producción problemas difíciles de detectar. Te ayudo a aprovecharla sin poner en riesgo tus datos."
  items:
    - icon: "code"
      title: "Revisión de código generado por IA"
      text: "Copilot, Cursor o Claude escriben esquemas, consultas y migraciones que funcionan en desarrollo pero no siempre aguantan en producción. Los reviso antes de que lleguen."
      points:
        - "Esquemas, índices y tipos de datos"
        - "Consultas y planes de ejecución"
        - "Migraciones seguras en tablas grandes"
    - icon: "spark"
      title: "Diagnóstico asistido por IA"
      text: "Uso herramientas propias con IA para analizar métricas, logs y consultas mucho más rápido. Cada conclusión la reviso y valido yo."
      points:
        - "Análisis de slow logs y métricas"
        - "Detección de patrones y anomalías"
        - "Siempre con revisión humana"
    - icon: "shield"
      title: "Agentes de IA conectados de forma segura"
      text: "Si tus equipos o productos conectan agentes de IA a la base de datos (por ejemplo, con MCP), diseño accesos seguros, limitados y auditables."
      points:
        - "Usuarios de solo lectura y permisos mínimos"
        - "Réplicas dedicadas y límites de carga"
        - "Auditoría de lo que consulta cada agente"

tech:
  eyebrow: "Tecnologías"
  title: "Especialista en MySQL y ProxySQL"
  lead: "Es mi núcleo y donde más profundo llego. Además, tengo experiencia en producción con otras bases de datos que suelen acompañarlos."
  also_title: "También con experiencia en"
  items:
    - { name: "MySQL", detail: "Percona Server, MariaDB, Amazon RDS y Aurora", featured: true }
    - { name: "ProxySQL", detail: "Balanceo, enrutado lectura/escritura, failover y caché de consultas", featured: true }
    - { name: "PostgreSQL", detail: "Rendimiento, replicación y Amazon RDS" }
    - { name: "ClickHouse", detail: "Analítica en tiempo real y modelado de datos" }
    - { name: "Elasticsearch", detail: "Búsqueda, indexación y dimensionado de clústeres" }
  infra_title: "Donde esté tu infraestructura"
  infra:
    - { name: "Amazon Web Services", detail: "RDS, Aurora y EC2" }
    - { name: "Microsoft Azure", detail: "Bases de datos gestionadas y máquinas virtuales" }
    - { name: "Servidores dedicados", detail: "Bare metal y nube privada en Europa" }
    - { name: "Kubernetes", detail: "Operadores y despliegues con Helm" }

hood:
  eyebrow: "Bajo el capó"
  title: "Conozco los trucos a bajo nivel"
  lead: "Del optimizador de consultas al planificador de I/O del kernel: el rendimiento se gana en los detalles que casi nadie mira. Yo sí los miro."
  terminal_title: "Algunas cosas que reviso"
  lines:
    - { p: "mysql>", c: "EXPLAIN ANALYZE SELECT …;", n: "tiempos reales por nodo del plan, no estimaciones" }
    - { p: "mysql>", c: "SHOW ENGINE INNODB STATUS\\G", n: "history list length, contención de mutex, page splits" }
    - { p: "mysql>", c: "SELECT * FROM sys.schema_unused_indexes;", n: "índices que solo cuestan escrituras" }
    - { p: "proxysql>", c: "SELECT * FROM stats_mysql_query_digest ORDER BY sum_time DESC LIMIT 10;", n: "las 10 consultas que más tiempo consumen" }
    - { p: "$", c: "cat /sys/kernel/mm/transparent_hugepage/enabled", n: "THP desactivado para evitar latencias" }
    - { p: "$", c: "sysctl vm.swappiness", n: "que el kernel no mande el buffer pool a swap" }
    - { p: "$", c: "numactl --hardware", n: "memoria intercalada en servidores NUMA" }
  areas:
    - { title: "Motor e InnoDB", text: "Buffer pool, redo log, change buffer, flushing y checkpoints ajustados a tu carga." }
    - { title: "Optimizador", text: "Planes de ejecución, histogramas, índices de cobertura e hints cuando hacen falta." }
    - { title: "Sistema operativo", text: "Planificador de I/O, sistema de ficheros, NUMA, huge pages y límites del kernel." }
    - { title: "ProxySQL", text: "Reglas de consulta, multiplexado, pool de conexiones y enrutado de lectura/escritura." }

cases:
  eyebrow: "Casos de éxito"
  title: "Resultados medibles"
  lead: "Proyectos que he liderado o en los que he participado a lo largo de mi carrera. Por confidencialidad, no indico la empresa de cada caso."
  challenge_label: "Reto"
  solution_label: "Qué hice"
  items:
    - metric: "10×"
      label: "más rendimiento"
      sector: "Plataforma educativa global"
      challenge: "Un servicio crítico, con miles de peticiones por segundo, se degradaba con cada pico de uso."
      solution: "Localicé el cuello de botella en la base de datos y lideré la refactorización. Una actualización segura de servidores redujo además los costes un 25 %."
    - metric: "−95 %"
      label: "en costes de datos"
      sector: "SaaS de analítica en tiempo real"
      challenge: "Una infraestructura de datos cara y difícil de operar, con millones de eventos por segundo y procesos nocturnos que acumulaban retrasos."
      solution: "Modernicé la infraestructura por iteraciones, sin parar el servicio. Los retrasos del procesamiento nocturno bajaron un 99 %."
    - metric: "−50 %"
      label: "en costes de infraestructura"
      sector: "Distribución de contenido digital"
      challenge: "Bases de datos en servidores propios, costosas de mantener y sin visibilidad de lo que pasaba."
      solution: "Migré la base de datos a la nube y monté un sistema de observabilidad. El esfuerzo de mantenimiento bajó un 30 %."

oss:
  eyebrow: "Open source"
  title: "Herramientas propias, abiertas y auditables"
  lead: "Cuando un problema se repite, lo convierto en una herramienta. Todas son open source: tú y tu equipo podéis revisar cada línea antes de ejecutarlas en vuestros servidores."
  more: "Ver todas en GitHub"
  items:
    - { name: "mysql-chunker", url: "https://github.com/debeando/mysql-chunker", text: "Modifica o borra grandes volúmenes de datos por lotes, con pausas entre ellos, sin bloquear la tabla ni disparar el retraso de las réplicas." }
    - { name: "skeely", url: "https://github.com/debeando/skeely", text: "Linter de esquemas para MySQL: detecta errores comunes en el modelo de datos durante la revisión de migraciones, antes de que lleguen a producción." }
    - { name: "conduit", url: "https://github.com/nicola-strappazzon/conduit", text: "Acceso a bases de datos privadas mediante túneles de AWS SSM o Azure Bastion, sin puertos SSH públicos ni claves que gestionar." }
    - { name: "dacfy", url: "https://github.com/nicola-strappazzon/dacfy", text: "Data as Code para ClickHouse: bases de datos, tablas y vistas materializadas, con su carga y backfill, definidas en un YAML y desplegadas en un paso." }
    - { name: "agent-mysql · agent-proxysql", url: "https://github.com/debeando/agent-mysql", text: "Agentes ligeros que recogen métricas de MySQL, ProxySQL y Amazon RDS, preparados para Kubernetes." }
    - { name: "mysql2parquet", url: "https://github.com/debeando/mysql2parquet", text: "Exporta datos de MySQL a ficheros Parquet para analítica y data lakes." }

process:
  eyebrow: "Cómo trabajo"
  title: "Un proceso claro, de principio a fin"
  steps:
    - { title: "Conversación inicial", text: "Una llamada de 30 minutos, sin coste, para entender tu sistema, tus problemas y tus objetivos." }
    - { title: "Diagnóstico", text: "Analizo métricas, configuración y consultas reales. Nada de suposiciones: todo se apoya en datos." }
    - { title: "Plan y ejecución", text: "Propongo cambios priorizados por impacto y riesgo, y los aplico contigo de forma segura." }
    - { title: "Seguimiento", text: "Mido los resultados, documento todo y dejo a tu equipo con el conocimiento necesario." }

about:
  eyebrow: "Quién está detrás"
  title: "Hola, soy Nicola Strappazzon"
  role: "Data Systems Architect · Fundador de DeBeAndo"
  photo_alt: "Foto de Nicola Strappazzon"
  paragraphs:
    - "Llevo más de 15 años dedicado a las bases de datos. Soy licenciado en Computación y he trabajado como DBA, Database Reliability Engineer y responsable técnico de datos en empresas con mucho tráfico y grandes volúmenes de datos, en la nube y en servidores dedicados."
    - "DeBeAndo soy yo: no hay comerciales, juniors ni intermediarios. Quien analiza tu base de datos es quien te propone los cambios y quien los aplica contigo."
    - "Escribo sobre bases de datos desde 2010 y, cuando no estoy con MySQL, probablemente estoy programando en Go."
  facts:
    - "Barcelona · trabajo en remoto"
    - "Español, inglés e italiano"
    - "MySQL, ProxySQL, AWS y Go"
  links:
    - { label: "LinkedIn", key: "linkedin" }
    - { label: "GitHub", key: "github_personal" }
    - { label: "Web personal", key: "website_personal" }
    - { label: "X", key: "x" }
    - { label: "Artículos", href: "blog/" }

why:
  eyebrow: "Por qué DeBeAndo"
  title: "Especialista, no generalista"
  lead: "Aplico buenas prácticas probadas y soluciones que ya he visto funcionar en producción, en empresas que procesan millones de peticiones."
  items:
    - { title: "Experiencia real en producción", text: "Sistemas con mucho tráfico y grandes volúmenes de datos, en la nube y en servidores dedicados." }
    - { title: "Cambios sin parar el negocio", text: "Priorizo operaciones online y un plan de vuelta atrás para cada intervención." }
    - { title: "Sin dependencias", text: "Documento y explico cada cambio. Tu equipo entiende su base de datos y no depende de mí." }
    - { title: "Confidencialidad", text: "Accesos mínimos, auditables y bajo acuerdo de confidencialidad (NDA) si lo necesitas." }
    - { title: "Trabajo en equipo", text: "Me integro en tu Slack, tus repositorios y tu forma de trabajar, como uno más del equipo. En español, inglés o italiano." }
    - { title: "Flexibilidad", text: "Proyecto cerrado, bolsa de horas o soporte continuo: ajusto la dedicación a lo que necesites en cada momento." }

faq:
  eyebrow: "Preguntas frecuentes"
  title: "Resolvemos tus dudas"
  items:
    - { q: "¿Cuánto cuesta?", a: "Depende del alcance, y lo acordamos en la primera reunión, en cuanto entiendo qué necesitas. Las tarifas son competitivas: sin estructura de consultora ni intermediarios, pagas solo por el trabajo técnico. Las auditorías y proyectos concretos van a precio cerrado, y el servicio de DBA remoto funciona con una bolsa de horas mensual." }
    - { q: "¿Trabajas solo? ¿Qué pasa si no estás disponible?", a: "Sí, DeBeAndo es una consultoría de una sola persona, y eso significa que hablas siempre con quien hace el trabajo. Para que no dependas de mí, todo queda documentado en tus repositorios y tu equipo conoce cada cambio. Las ausencias se avisan con antelación y la cobertura del soporte queda pactada en el contrato." }
    - { q: "¿Cuál es tu disponibilidad?", a: "Trabajo por proyectos y fuera del horario laboral habitual. El alcance, los plazos y las franjas de trabajo se acuerdan desde el principio, y las reuniones con tu equipo se programan con antelación. Por eso no ofrezco guardias 24/7: si necesitas soporte ante incidentes, lo pactamos en el contrato con tiempos de respuesta realistas." }
    - { q: "¿Necesitas acceso a nuestros servidores? ¿Cómo lo gestionas?", a: "Sí, pero siempre por los canales que tú controlas: la seguridad es lo primero. Lo habitual es que me des acceso a un equipo o escritorio virtual de tu empresa, con tu inicio de sesión corporativo (SSO y doble factor), desde el que llego a la base de datos por AWS Systems Manager (SSM), Azure Bastion o tu VPN. Nada de puertos abiertos ni contraseñas compartidas: un usuario nominal, con permisos de lectura y escritura para la auditoría y el trabajo (o solo de lectura para un análisis inicial), que tu equipo puede auditar y revocar en cualquier momento. Si tu política lo requiere, también puedo trabajar solo con métricas, logs y salidas que tu equipo me comparta." }
    - { q: "¿Dónde puede estar alojada nuestra base de datos?", a: "En cualquier sitio: Amazon Web Services (RDS, Aurora, EC2), Microsoft Azure, servidores dedicados o tu propio centro de datos, con o sin Kubernetes." }
    - { q: "¿Qué bases de datos soportas?", a: "Mi núcleo es MySQL (incluidos Percona Server, MariaDB, RDS y Aurora) junto con ProxySQL. Además, tengo experiencia en producción con PostgreSQL, ClickHouse y Elasticsearch." }
    - { q: "¿Atiendes urgencias e incidentes?", a: "Sí, pero solo dentro de un contrato de soporte firmado previamente, con los tiempos de respuesta y la disponibilidad acordados de antemano. Así conozco tu sistema antes de que algo falle y puedo reaccionar con garantías. No atiendo urgencias sin contrato previo." }
    - { q: "¿Usas IA con los datos de nuestra empresa?", a: "Solo si me lo autorizas y en las condiciones que acordemos. Lo más habitual es que la empresa me dé acceso a sus propias herramientas de IA corporativas, por ejemplo su cuenta de Claude para empresas: así los datos se quedan dentro de sus contratos y políticas de privacidad, y no en cuentas externas. Trabajo con métricas, logs y estructuras siempre que es posible, nunca envío datos sensibles a servicios externos sin tu permiso y toda conclusión la reviso yo." }
    - { q: "¿Puedes ayudarnos a optimizar los costes de infraestructura?", a: "Sí. Reviso consultas, índices, configuración y dimensionado para que la infraestructura se ajuste a la carga real. Según el caso, eso supone ahorrar o invertir mejor para crecer sin sobresaltos." }

contact:
  title: "Hablemos de tu base de datos"
  text: "Cuéntame qué está pasando: qué base de datos usas, dónde está alojada y qué problema quieres resolver. Te responderé con los siguientes pasos."
  button: "Escríbeme"
  subject: "Consulta sobre consultoría de bases de datos"

footer:
  tagline: "Consultoría especializada en bases de datos."
  rights: "Todos los derechos reservados."
---
