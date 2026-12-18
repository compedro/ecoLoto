# EcoLoto — Gestión Sostenible de Biorresiduos mediante Gamificación

**EcoLoto** es una aplicación web de código abierto diseñada para mejorar la gestión y separación en origen de los biorresiduos en el municipio de **Coslada**, concebida con una arquitectura modular orientada a su futura ampliación a nivel nacional. El proyecto combina trazabilidad de residuos, participación ciudadana y un sistema de gamificación basado en sorteos semanales auditados para alinear los incentivos económicos con el cumplimiento de los objetivos europeos de reciclaje.

---

## 1. Problema y Propuesta de Valor

La gestión de residuos urbanos en Coslada presenta un margen significativo de mejora frente a los estándares comunitarios. Según los datos del Ayuntamiento de Coslada (2025) recogidos en la documentación del proyecto, la tasa de reciclaje de residuos domésticos se sitúa en el **23%**, muy por debajo del objetivo europeo del **55%** fijado para 2024, mientras que la tasa específica de reciclaje de biorresiduos alcanza únicamente el **4%**. Esta brecha genera un impacto ambiental directo y un sobrecoste económico relevante debido al mayor coste de tratamiento de la fracción resto frente al residuo orgánico correctamente separado.

Para revertir esta situación sin imponer barreras de instalación a los ciudadanos, EcoLoto propone una plataforma web accesible que asigna un identificador único a cada domicilio registrado y vincula sus bolsas de residuos a un sorteo semanal de **1.000 €** con bote acumulable. El análisis económico del proyecto respalda la viabilidad de la iniciativa frente al modelo actual de tratamiento.

| Indicador de viabilidad | Valor estimado | Alcance e impacto |
| :--- | :--- | :--- |
| Tasa actual de reciclaje doméstico (Coslada) | 23% | Frente al objetivo europeo del 55% fijado para 2024 |
| Tasa actual de reciclaje de biorresiduos | 4% | Principal foco de mejora del sistema |
| Reubicación de materia orgánica mal clasificada | ~30% | Reducción directa de residuos en la fracción resto |
| Coste operativo anual del sistema | 92.000 € / año | Infraestructura, operación y logística del programa |
| Ahorro directo estimado para el Ayuntamiento | 587.567 € / año | Balance neto positivo para las arcas municipales |

Los datos anteriores muestran que la inversión operativa anual queda ampliamente compensada por el ahorro en el tratamiento de la fracción resto, convirtiendo la gamificación en una herramienta rentable de sostenibilidad urbana.

---

## 2. Objetivos del Proyecto

El desarrollo y análisis de EcoLoto persigue siete objetivos concretos que articulan tanto la vertiente ambiental como la técnica y económica del sistema:

1. **Incrementar la tasa de reciclaje de biorresiduos** en el municipio de Coslada.
2. **Reducir la cantidad de residuos mal clasificados** que terminan en la fracción resto.
3. **Disminuir los costes asociados** a la gestión de residuos urbanos.
4. **Fomentar la participación ciudadana** en la separación correcta de residuos.
5. **Evaluar la eficacia** del sistema de incentivos basado en gamificación.
6. **Analizar la viabilidad técnica, económica y operativa** de la aplicación web.
7. **Comprobar el impacto del sistema** en el cumplimiento de los objetivos europeos de reciclaje.

---

## 3. Mecánica del Sistema y Gamificación

El funcionamiento de EcoLoto conecta el comportamiento cotidiano del ciudadano en su domicilio con un proceso semanal transparente y auditado de lunes a domingo. Cada etapa garantiza la trazabilidad de la bolsa desde su depósito hasta la validación física del residuo:

1. **Registro de domicilio y consentimiento**: El ciudadano se da de alta introduciendo sus datos personales (DNI, nombre y apellidos, a partir de los cuales el sistema genera automáticamente un nombre de usuario), dirección completa y datos de contacto, aceptando de forma obligatoria el tratamiento de datos personales conforme al RGPD y la LOPDGDD.
2. **Asignación de identificador único**: Al completar el registro, la plataforma genera automáticamente un número de participante único (por ejemplo, `29405-P`, `19530-Z` o `46474-N` en el prototipo) asociado al domicilio.
3. **Identificación de bolsas y solicitud de etiquetas**: El usuario identifica sus bolsas de biorresiduos con su número de participante antes de depositarlas, ya sea de forma autónoma o solicitando lotes de etiquetas patrocinadas (disponibles únicamente cuando existen patrocinadores activos, como el Ayuntamiento de Coslada o el Ayuntamiento de Madrid, que financian el servicio).
4. **Selección semanal de bolsas**: Cada semana se recogen y seleccionan **100 bolsas** participantes, numeradas secuencialmente del `00` al `99` (o del `1` al `100` en la enumeración operativa), notificando a los usuarios seleccionados su participación en el sorteo.
5. **Determinación del número ganador (ONCE)**: El software cruza el número de bolsa con los **dos últimos dígitos del número premiado en el sorteo de la ONCE del jueves**, eliminando cualquier sesgo algorítmico interno.
6. **Validación física y asignación o acumulación del premio**: Un auditor o administrador inspecciona físicamente la bolsa seleccionada y registra el resultado junto con una **evidencia fotográfica**. Si el biorresiduo está correctamente separado, el ciudadano recibe el premio de **1.000 €** y el bote se reinicia a 1.000 € para la semana siguiente; si el reciclaje es incorrecto, el usuario no recibe el premio y los **1.000 € se acumulan al bote** para el siguiente sorteo semanal hasta que exista un ganador.

---

## 4. Requisitos del Sistema

La especificación de EcoLoto distingue entre las capacidades operativas que debe ofrecer la plataforma al ciudadano y al auditor, y las propiedades arquitectónicas, de rendimiento y cumplimiento legal necesarias para su despliegue municipal.

### Requisitos Funcionales

Los requisitos funcionales cubren el ciclo completo de vida del usuario, la gestión del sorteo y el cumplimiento de derechos sobre los datos:

* **Registro de usuarios y domicilios**: Alta mediante calle, número, portal, nombre del representante del domicilio y DNI.
* **Asignación de identificador único**: Generación automática del número de socio único al finalizar el registro para identificar las bolsas del domicilio.
* **Gestión del sorteo semanal**: Estructuración de ciclos de lunes a domingo con gestión de 100 bolsas por sorteo.
* **Determinación de ganadores**: Cruce automático del número de bolsa con los dos últimos dígitos del sorteo de la ONCE del jueves.
* **Lógica de asignación de premios o acumulación**: Registro de la validación física de la bolsa; asignación de 1.000 € si cumple los criterios o acumulación del importe para la semana siguiente en caso contrario.
* **Gestión de derechos de usuario**: Captura del consentimiento explícito en el registro y soporte para el ejercicio de los derechos de acceso, rectificación, cancelación y oposición (ARCO).

### Requisitos No Funcionales

Los requisitos no funcionales aseguran que la plataforma pueda escalar más allá de la fase piloto inicial sin comprometer la privacidad ni la transparencia del proceso:

* **Arquitectura modular y abierta**: Diseño basado en tecnología Open Source y estructura modular para facilitar su transferencia y adopción por otros municipios con mínima configuración.
* **Escalabilidad**: Capacidad para evolucionar desde la fase inicial de validación (100 bolsas semanales) hacia un modelo de auditoría distribuida por barrios según el volumen de participación.
* **Rendimiento y capacidad de infraestructura**: Servidores dimensionados para soportar eficientemente al menos **15.000 usuarios activos**.
* **Seguridad y cumplimiento normativo**: Tratamiento confidencial de los datos bajo estricto cumplimiento del **RGPD** y la **LOPDGDD**, restringiendo totalmente la cesión de datos a terceros.
* **Transparencia y trazabilidad**: Vinculación directa con el sistema externo de la ONCE y registro digital mediante fotografías del proceso de validación e inspección de la bolsa ganadora.

---

## 5. Arquitectura y Modelado UML / Base de Datos

Todo el modelado del sistema se ha elaborado con **StarUML**, estructurando el análisis y diseño desde los casos de uso hasta el esquema relacional y las clases de diseño.

### 5.1. Diagrama de Casos de Uso

El sistema **App Eco-Incentivo** interactúa con tres actores principales: **Ciudadano**, **«system» Sistema de la ONCE** y **Auditor / Administrador**. Cabe señalar que el diagrama UML general agrupa el flujo en los códigos `CU01`–`CU07`, mientras que el plan de pruebas (sección 7) desglosa las etapas finales hasta `CU08` (separando la recolección de bolsas, la notificación de participación, la obtención del número ONCE y la validación final). La siguiente tabla resume los casos de uso del diagrama general y sus relaciones:

| Código | Caso de Uso | Actores | Relaciones y condiciones |
| :--- | :--- | :--- | :--- |
| **CU01** | Registrar domicilio | Ciudadano | Incluye (`«include»`) a CU02 |
| **CU02** | Asignar número de usuario | Ciudadano (vía CU01) | Incluido obligatoriamente al completar CU01 |
| **CU03** | Identificar bolsa (N° de Usuario) | Ciudadano | Extendido (`«extend»`) por CU04 |
| **CU04** | Usar etiquetas de patrocinadores | Ciudadano | Condición `{extend}`: solo se aplica si hay patrocinadores |
| **CU05** | Ejecutar sorteo semanal | Sistema de la ONCE, Auditor / Administrador | Cruce con el número oficial del sorteo |
| **CU06** | Validar bolsa premiada | Auditor / Administrador | Incluye (`«include»`) a CU07 |
| **CU07** | Asignar premio / Acumular bote | Auditor / Administrador (vía CU06) | Ejecuta el reparto o la acumulación según validación |

### 5.2. Diagramas de Clases de Análisis

Para el análisis de los casos de uso con interacción en la aplicación se emplea el patrón frontera–control–entidad, mientras que **CU04** (identificar bolsa con número de usuario) no requiere diagrama de análisis al tratarse de una acción puramente física sin interacción directa con la pantalla en ese instante:

* **CU01 y CU02 (Registrar domicilio y Asignar número)**: El actor `Ciudadano` interactúa con `PantallaRegistro`, que delega en `GestorRegistro` para crear y gestionar `UsuarioDomicilio`, asociado en relación `1` a `1` con `ConsentimientoDatos`.
* **CU03 (Solicitar etiquetas patrocinadas)**: El `Ciudadano` accede a `PantallaSolicitudEtiquetas`, comunicándose con `GestorEtiquetas`, el cual consulta `Patrocinador` y registra `SolicitudEtiqueta`.
* **CU05, CU06 y CU07 (Ejecutar sorteo, Validar bolsa y Asignar premio)**: Tanto `Sistema Externo ONCE` como `Auditor / Administrador` interactúan con `PantallaSorteoAuditoria`, cuya lógica coordina `GestorSorteo` sobre las entidades `SorteoSemanal` y `BolsaValidada`.

### 5.3. Modelo Entidad-Relación

La base de datos sigue una **arquitectura relacional** diseñada para evitar redundancias, garantizar la trazabilidad completa de las 100 bolsas semanales y aislar los datos personales del ciudadano de los registros públicos del sorteo en cumplimiento del RGPD y la LOPDGDD.

| Entidad | Clave Primaria (PK) | Atributos principales y Claves Foráneas (FK) | Relaciones |
| :--- | :--- | :--- | :--- |
| `USUARIO` | `DNI` | `Nombre_Representante`, `Calle`, `Numero`, `Portal`, `Num_Usuario_Unico` | Realiza `1:N` `SOLICITUD_ETIQUETA`; Deposita `1:N` `BOLSA_PARTICIPANTE` |
| `BOLSA_PARTICIPANTE` | `ID_Bolsa` | `Numero_Bolsa`, `Es_Ganadora`, `Reciclaje_Correcto`, `Foto_Evidencia`, FK `DNI_Usuario`, FK `ID_Sorteo` | Depositada por `USUARIO`; Evaluada en `N:1` `SORTEO` |
| `SORTEO` | `ID_Sorteo` | `Fecha_Sorteo`, `Numero_ONCE`, `Bote_Acumulado`, `Estado` | Evalúa `1:N` `BOLSA_PARTICIPANTE` |
| `SOLICITUD_ETIQUETA` | `ID_Solicitud` | `Fecha_Peticion`, `Cantidad_Lotes`, `Estado_Envio`, FK `DNI_Usuario`, FK `ID_Patrocinador` | Realizada por `USUARIO`; Financiada por `N:1` `PATROCINADOR` |
| `PATROCINADOR` | `ID_Patrocinador` | `Nombre_Empresa`, `Presupuesto_Gastado` | Financia `1:N` `SOLICITUD_ETIQUETA` |

### 5.4. Diagrama de Clases de Diseño

El diseño orientado a objetos separa las clases gestoras (`GestorRegistro`, `GestorSorteo`, `GestorEtiquetas`) de las clases de dominio, estableciendo una relación de agregación de `1` `Sorteo` sobre `100` `Bolsa` y asociaciones directas para el consentimiento, depósito y financiación de etiquetas.

| Clase | Atributos principales | Métodos principales |
| :--- | :--- | :--- |
| `GestorRegistro` | — | `procesarRegistro(datos: Object): void`, `validarDatosCompletos(datos: Object): boolean` |
| `Usuario` | `dni`, `nombreRepresentante`, `direccion`, `numUsuarioUnico` | `Usuario(dni, nombre, dir)`, `generarNumUsuarioUnico(): String`, `getDni(): String` |
| `ConsentimientoDatos` | `fechaConsentimiento: LocalDate`, `aceptado: boolean` | `ConsentimientoDatos(aceptado: boolean)`, `registrarConsentimiento(): void` |
| `GestorSorteo` | `historialSorteos: List<Sorteo>` | `seleccionarGanador(sorteoActual, bolsas)`, `validarPremio(bolsaGanadora, sorteoActual)`, `calcularNuevoBote(sorteoActual, ganadorValido)` |
| `Sorteo` | `idSorteo`, `fecha: LocalDate`, `numeroONCE`, `boteDisponible: double`, `estado` | `Sorteo(fecha, boteInicial)`, `setNumeroONCE(numero)`, `getBoteDisponible()`, `actualizarBote(nuevoBote)` |
| `Bolsa` | `idBolsa`, `numeroBolsa: int`, `numUsuarioUnico`, `reciclajeCorrecto: boolean`, `evidenciaFotografica` | `Bolsa(numeroBolsa, numUsuario)`, `auditarReciclaje(estado: boolean)`, `isReciclajeCorrecto(): boolean` |
| `GestorEtiquetas` | — | `procesarSolicitud(numUsuario: String, lotes: int): void`, `generarOrdenPatrocinador(sol: SolicitudEtiqueta): void` |
| `Patrocinador` | `idSocioComercial`, `nombreEmpresa`, `presupuestoConsumido: double` | `Patrocinador(id, nombre)`, `descontarCosteLogistico(coste: double): void` |
| `SolicitudEtiqueta` | `idSolicitud`, `fechaSolicitud: LocalDate`, `cantidadLotes: int`, `estadoEnvio` | `SolicitudEtiqueta(lotes: int)`, `actualizarEstado(estado: String): void` |

---

## 6. Prototipo Front-end

La maqueta web preliminar se ha desarrollado en **HTML, CSS y JavaScript** con asistencia de **OpenAI Codex (2026)**, siguiendo un diseño minimalista en tonalidades verdes coherente con la identidad visual del logotipo de EcoLoto (un diseño circular inspirado en la lotería con una bolsa de reciclaje en su interior). La interfaz contempla el flujo completo de usuario a través de las siguientes vistas:

| Vista / Sección | Propósito y funcionalidades clave |
| :--- | :--- |
| **Inicio de sesión y recuperación** | Acceso mediante DNI y contraseña, enlace a creación de cuenta y recuperación de credenciales vía teléfono o correo electrónico. |
| **Crear cuenta (3 fases)** | Formulario dividido en *Datos personales* (DNI, nombre, apellidos), *Domicilio de residencia* (tipo de vía, nombre, número, piso, comunidad autónoma, localidad, código postal) y *Contacto y acceso* (teléfono, correo, contraseña y casilla obligatoria de consentimiento). |
| **Pantalla principal (Panel)** | Muestra el número de participación asignado, acceso directo a solicitud de etiquetas, instrucciones permanentes del sorteo, panel de notificaciones y barra lateral de navegación. |
| **Historial de sorteos** | Consulta de sorteos semanales en curso y finalizados, mostrando fecha, número de la ONCE, bote y agrupación de 100 bolsas (`1:100`). |
| **Mis bolsas** | Seguimiento de las bolsas registradas a nombre del participante, indicando identificador de bolsa, sorteo, fecha y estado de validación (*Correcto* o *Incorrecto*). |
| **Mis solicitudes de etiquetas** | Listado de peticiones de lotes de etiquetas, fecha, patrocinador financiador (p. ej., Ayuntamiento de Coslada o Ayuntamiento de Madrid) y estado del envío (*Enviado*, *Preparando*). |
| **Perfil de usuario** | Edición de datos personales y domicilio mediante desplegables, manteniendo el campo DNI como no editable para evitar errores. |
| **Configuración** | Personalización de accesibilidad y apariencia: cambio de tema (claro/negro), tamaño de letra e idioma. |
| **Notificaciones** | Historial cronológico de actividad de la cuenta y avisos semanales del sorteo desde el alta del usuario. |
| **Footer institucional** | Logotipos de los patrocinadores y acceso directo de contacto para entidades interesadas en participar como patrocinadoras. |

---

## 7. Módulo Java y Estrategia de Pruebas

La fase de verificación y pruebas combina análisis de caja blanca, pruebas funcionales de caja negra y pruebas unitarias automatizadas con **JUnit** en **NetBeans** sobre el paquete `ecoloto`.

### 7.1. Clases implementadas en Java (`package ecoloto`)

Para validar la lógica central de análisis de bolsas y reparto o acumulación del bote se ha implementado un programa en NetBeans compuesto por cuatro clases:

* **`Bolsa.java`**: Gestiona la lista de residuos (`List<String> residuos`) mediante `agregarResiduo(String residuo)`, `getResiduos()`, `mostrarContenido()` y `estaMalReciclada()`, considerando mal reciclada toda bolsa que contenga más de un tipo de residuo (`residuos.size() > 1`).
* **`Sorteo.java`**: Mantiene el estado del `bote` (inicializado en `1000.0`), la `semana` (inicializada en `1`) y la entrada por consola mediante `Scanner`. Incluye `iniciar()` para ejecutar el ciclo semanal hasta que haya ganador, `crearBolsa()` para introducir residuos separados por coma, `procesarBolsa(Bolsa bolsa)` para reiniciar el bote a `1000.0` si está bien reciclada o sumar `1000.0` en caso contrario, y `getBote()`.
* **`ECOLOTO.java`**: Clase principal con el método `main(String[] args)` que instancia `Sorteo` y ejecuta `sorteo.iniciar()`.
* **`SorteoTest.java`**: Suite de pruebas unitarias JUnit (`org.junit.Test` y `org.junit.Assert.assertEquals`).

### 7.2. Pruebas de Caja Blanca y Caja Negra

En las **pruebas de caja blanca** se evaluaron los caminos lógicos y validaciones internas del flujo completo (`CU01`–`CU08` en la numeración del plan de pruebas): control de campos vacíos, duplicidad de domicilios, verificación de usuario activo, selección aleatoria sin duplicados de 100 bolsas (`CU05`), recorrido de notificaciones (`CU06`), extracción de los dos últimos dígitos de la ONCE con `% 100` o `substring` (`CU07`), y evaluación del premio (`CU08`). El método propuesto para la lógica de validación y actualización del bote en `CU08` sigue esta estructura:

```java
public double procesarBolsaGanadora(boolean reciclajeCorrecto, double boteActual) {
    double nuevoBote;
    // Nodo 1: Evaluación de la bolsa
    if (reciclajeCorrecto == true) {
        // Nodo 2: El reciclaje es correcto
        entregarPremio();
        nuevoBote = 1000.0; // El bote se reinicia
    } else {
        // Nodo 3: El reciclaje es incorrecto
        nuevoBote = boteActual + 1000.0; // El premio se acumula
    }
    // Nodo 4: Fin de la ejecución
    return nuevoBote;
}
```

Por su parte, las **pruebas de caja negra** validaron las entradas y salidas esperadas desde la perspectiva del usuario final para registro con datos válidos/vacíos, solicitud de etiquetas por usuarios registrados y no registrados, identificación de bolsas con o sin identificador, notificación de selección entre las 100 bolsas, obtención de los dos últimos dígitos de la ONCE y resolución de ganador o no ganador.

### 7.3. Pruebas Unitarias JUnit (`SorteoTest.java`)

La suite `SorteoTest` verifica automáticamente los escenarios de validación de bolsa y acumulación del premio en NetBeans, alcanzando un **100% de pruebas superadas**:

| Método de prueba | Escenario evaluado | Resultado esperado (`assertEquals`) | Estado |
| :--- | :--- | :--- | :--- |
| `testBolsaBienReciclada()` | Bolsa con un único residuo (`"plastico"`) procesada en `Sorteo` | `1000.0` (bote reiniciado tras premio) | Superado (0,116 s) |
| `testBolsaMalReciclada()` | Bolsa con dos residuos (`"plastico"`, `"vidrio"`) | `2000.0` (acumulación de 1.000 € al bote) | Superado (0,086 s) |
| `testAcumulacion()` | Semana 1 con bolsa correcta (`b1`) y semana 2 con bolsa mal reciclada (`b2`) | `2000.0` (bote acumulado tras fallo en semana 2) | Superado (0,084 s) |

---

## 8. Equipo, Tutoría y Referencias

Este proyecto ha sido desarrollado en el marco académico bajo la supervisión docente indicada y apoyado en fuentes oficiales de gestión de residuos del Ayuntamiento de Coslada y bibliografía técnica de pruebas de software.

* **Autores**: Lucía Fernández Lozano, Alberto Pedro Lima Cerezo y Alejandro Merino Rivas.
* **Tutor**: Andrés Chillón.
* **Fecha**: 14/05/2026.

### Referencias principales

La documentación técnica, las métricas de reciclaje y la metodología de verificación del proyecto se fundamentan en las siguientes fuentes y herramientas de apoyo:

* **Ayuntamiento de Coslada (2018)**: *Estudio ambiental estratégico anexo V. Estudio de generación y gestión de residuos urbanos: Propuesta de modificación puntual del PGOU de Coslada "Barrio de El Jarama"*.
* **Ayuntamiento de Coslada (2025)**: *Recogida de residuos urbanos*. Portal de Transparencia de Coslada, junto con el tratamiento de datos proporcionados en el mismo portal.
* **Chillón, A. (s.f.)**: *Diseño y realización de pruebas*. Aula Virtual Entornos de Desarrollo (IES Luis Braille, Coslada).
* **Pérez, L. R. (2021)**: *TdP_03: Pruebas de caja negra y caja blanca*. Eduterna.
* **Herramientas de apoyo empleadas**: StarUML (diagramas UML y entidad-relación), NetBeans / JUnit (implementación y pruebas unitarias Java), OpenAI Codex (2026) para el prototipado HTML/CSS/JS y ChatGPT (2026) para consultas sobre documentación de pruebas.
