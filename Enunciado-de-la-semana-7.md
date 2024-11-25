# Proyecto Pruebas Automatizadas

## Semana 7: Llegó la hora

Los resultados obtenidos la semana pasada nos convencen más de que debemos continuar con nuestro proyecto para automatizar las pruebas de GHOST. Ahora queremos avanzar en evaluar los mecanismos de validación de datos en nuestros formularios y el manejo de entradas inválidas. Por lo tanto, queremos que construyan escenarios de validación de datos haciendo uso de estrategias y herramientas para generación de datos.

---

### Resumen de las actividades

En particular, queremos que usen las siguientes estrategias:
1. **Pool de datos a-priori**
2. **Pool de datos (pseudo) aleatorio dinámico**
3. **Escenario aleatorio**

Para esto, usen el modelo de dominio creado cuando realizaron las pruebas exploratorias. Con base en la información del modelo, creen 120 escenarios diferentes de validación que usen las estrategias de generación de datos mencionadas anteriormente. Noten que pueden reusar escenarios existentes, siempre y cuando estos puedan ser adaptados a las estrategias de generación de datos.

Su equipo tiene libertad para construir los escenarios usando cualquiera de las herramientas para pruebas E2E que han utilizado y cualquiera de las herramientas existentes para generación de datos. No olviden generar un documento que describa las estrategias de generación de datos usadas para la automatización de los 120 escenarios.

---

### Detalles de la entrega:

Se deben entregar en el repositorio:
- Los artefactos de código que generen los 120 escenarios,
- Una descripción de cómo los 120 escenarios son generados,
- Una entrada en la wiki,
- Un reporte (en el sistema de registro) de las incidencias encontradas.

**Nota:** Solo se calificará el último commit hecho antes de la fecha/hora de entrega. La hora de actualización de las incidencias y la entrada en la wiki deben ser antes de la fecha/hora de entrega; de lo contrario, esta parte no será calificada.

---

### Criterios de evaluación:

1. **Código de los escenarios de prueba:**
   - Usan las tres estrategias de generación de datos y permiten generar 120 escenarios diferentes.
   - Los escenarios son funcionales y en el README del repositorio se detallan las instrucciones para ejecutarlos.
   - Estas instrucciones deben llevar a la ejecución de los escenarios.  
   **[60 puntos]**

2. **Descripción de las estrategias usadas:**
   - Explica cómo se integran estas estrategias en los escenarios de prueba.
   - Se debe evidenciar en la descripción que se usan las tres estrategias solicitadas: pool de datos a-priori, pool de datos (pseudo) aleatorio dinámico y escenario aleatorio.  
   **[20 puntos]**

3. **Reporte de incidencias:**
   - Se reportan, en el sistema de registro de incidencias, por lo menos 10 defectos por manejo de datos inválidos.  
   **[20 puntos]**

---

### Nota:
La evaluación tendrá en cuenta la inclusión de la totalidad de componentes solicitados y la calidad de cada uno de acuerdo con la rúbrica establecida.
