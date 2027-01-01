# Diagnóstico del Caso y Registro de Supuestos

## 1. Contexto y síntesis del problema
Un profesional del área de Ingeniería en Logística en etapa inicial busca desarrollar soluciones tecnológicas para pequeñas empresas en la ciudad de **Talca**. Al no contar todavía con un producto comercial definido ni un rubro objetivo cerrado, necesita identificar prospectos, levantar problemas reales, proponer colaboraciones y ejecutar pruebas piloto a bajo costo o mediante acuerdos. Actualmente no existe un proceso ni una herramienta formal para gestionar la prospección ni la validación de oportunidades.

## 2. Hechos confirmados
- El emprendimiento se encuentra en etapa inicial, sin producto comercial definido ni segmento específico de empresas.
- El alcance geográfico inicial corresponde a pequeñas empresas ubicadas en Talca.
- Las necesidades potenciales abarcan actividades logísticas y operacionales como gestión de inventario, almacenamiento, transporte, distribución, pedidos y coordinación con proveedores.
- No existe hoy un mecanismo formal para registrar prospectos, organizar acercamientos, documentar conversaciones ni mantener seguimiento de resultados.
- Tampoco existe un mecanismo formal para transformar necesidades detectadas en oportunidades, presentar propuestas de colaboración, coordinar pruebas piloto ni evaluar sus resultados.
- El proyecto académico no busca construir un sistema de gestión de proyectos de software ni el producto logístico final, sino facilitar la prospección y la validación inicial junto con empresas reales.

## 3. Preguntas pendientes (por levantar con el emprendimiento)
- ¿Qué canales de contacto se utilizan o priorizan actualmente (presencial, teléfono, correo, WhatsApp, LinkedIn)?
- ¿Qué criterios concretos definen a una «pequeña empresa» objetivo (cantidad de trabajadores, ventas, bodegas, volumen de pedidos)?
- ¿Cuál sería la duración típica y las métricas de éxito de una prueba piloto?
- ¿Existirá un formato estándar de acuerdo de colaboración (acuerdo simple, confidencialidad o gratuidad temporal)?
- ¿Operará únicamente el emprendedor o se sumarán colaboradores/asesores en entrevistas y evaluaciones técnicas?

## 4. Supuestos justificados
| ID | Supuesto | Fundamento | Decisión que habilita | Impacto en el diseño |
| :--- | :--- | :--- | :--- | :--- |
| S1 | El emprendedor ejecuta inicialmente todo el flujo (prospección, contacto, evaluación y piloto) sin equipo comercial separado. | Los antecedentes describen a «un profesional» en etapa inicial y sin producto definido. | Modelar un único rol humano principal (*Emprendedor Logístico*) en los diagramas BPMN. | Mantiene simples los carriles y formularios; si se incorporan más roles, se pueden añadir nuevos *lanes* o permisos. |
| S2 | La operación actual ocurre de forma manual y dispersa (llamadas, visitas, correos o apuntes sueltos). | El documento confirma que no existe un mecanismo formal ni herramientas establecidas. | En `AS-IS.bpmn` no se atribuyen CRM, ERP ni plataformas previas; se documenta como gestión manual *ad hoc*. | El `TO-BE.bpmn` centraliza historial de interacciones, estados y trazabilidad. |
| S3 | La clasificación inicial de prospectos puede apoyarse en reglas deterministas (severidad del dolor, frecuencia, área logística, ciudad Talca y disposición a piloto). | La prospección busca clasificar cada empresa en descartada, seguimiento u oportunidad que requiere evaluación. | Implementar `prospecto-evaluacion-service` (`POST /api/v1/prospectos/evaluacion-inicial`) para sugerir puntaje y clasificación. | Automatiza y estandariza la priorización inicial, conservando la decisión humana en la etapa de propuesta y piloto. |
| S4 | Una prueba piloto exitosa concluye en una validación técnica/comercial, fuera del ciclo de desarrollo de producto completo. | El caso excluye explícitamente la gestión de proyectos de software y la creación de un producto logístico completo. | Cerrar `TO-BE.bpmn` en los estados de oportunidad descartada, solución validada o potencial futuro cliente. | Acota el alcance a los procesos clave y mantiene viable la implementación durante el bimestre. |
