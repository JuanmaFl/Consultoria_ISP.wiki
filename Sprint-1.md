# Sprint 1 — Caso de Negocio (V1)

> En esta página se construye la primera versión del **Caso de Negocio** correspondiente al **Sprint 1**.  
> Para esta entrega se incluyen las secciones: **1. Descripción del Negocio**, **2. Análisis del Mercado**, **3. Producto o Servicio**.

---
# 1. Descripción del Negocio

## 1.1 Descripción del Negocio

El proyecto Consultorias_ISP nace como una respuesta concreta a una problemática operativa identificada en el sector de las telecomunicaciones: la gestión ineficiente del análisis de cobertura de infraestructura de fibra óptica. Actualmente, las organizaciones del sector administran información geoespacial crítica a través de archivos en formato KMZ, los cuales deben ser interpretados de manera manual mediante herramientas externas de visualización cartográfica, como Google Earth o software GIS de escritorio. Este proceso es lento, repetitivo y altamente dependiente del conocimiento técnico del usuario, lo que incrementa el riesgo de errores en la interpretación de datos y limita la capacidad de respuesta ante solicitudes comerciales o proyectos de expansión.

Frente a esta realidad, Consultorias_ISP propone el desarrollo de una plataforma web especializada que centraliza, procesa y visualiza información geográfica relacionada con redes de telecomunicaciones. La solución permite cargar y gestionar archivos KMZ de múltiples proveedores, consultar cobertura por dirección en tiempo real, procesar grandes volúmenes de ubicaciones mediante archivos CSV y generar reportes automáticos de factibilidad. De esta forma, el proyecto transforma un proceso artesanal, fragmentado y dependiente de herramientas genéricas en una capacidad digital propia, escalable, trazable y orientada a las necesidades reales del negocio.

El modelo de operación contempla distintos perfiles de usuario: analistas de cobertura, equipos de expansión de red, proveedores de servicios de internet (ISPs) y administradores del sistema, cada uno con accesos y funcionalidades diferenciadas que garantizan la seguridad y organización de la información. En conjunto, la plataforma se posiciona como un habilitador tecnológico que optimiza la eficiencia operativa, mejora la calidad de la información y fortalece la toma de decisiones estratégicas en organizaciones del sector telecomunicaciones.

---

## 1.2 Misión

Proveer soluciones tecnológicas innovadoras y especializadas que permitan a las empresas del sector de telecomunicaciones optimizar sus procesos de análisis de cobertura de infraestructura de fibra óptica, mediante el uso de procesamiento geoespacial, automatización de consultas y visualización inteligente de datos. La plataforma busca contribuir a la eficiencia operativa de sus usuarios y a la toma de decisiones fundamentadas en información geográfica confiable, ágil y centralizada.

---

## 1.3 Visión

Consolidarse como la plataforma de referencia en el análisis digital de cobertura de fibra óptica en el sector de telecomunicaciones a nivel regional y nacional, impulsando la modernización de los procesos de evaluación territorial y posicionándose como una solución escalable, segura y alineada con las tendencias de transformación digital que exigen los entornos empresariales actuales.

---

# 2. Análisis del Mercado

## 2.1 Investigación de Mercado

El sector de las telecomunicaciones en Colombia atraviesa un período de expansión sostenida, impulsado por el aumento de la demanda de conectividad de alta velocidad, la digitalización progresiva de los entornos empresariales y las políticas públicas orientadas a cerrar la brecha digital en el territorio nacional. Este contexto genera tanto oportunidades como presiones competitivas para los actores del sector, que se ven obligados a optimizar sus procesos operativos y fortalecer su capacidad de análisis territorial.

Según el Reporte de Industria 2024 publicado por la Comisión de Regulación de Comunicaciones (CRC), la fibra óptica alcanzó el 47,9% de participación en los accesos de internet fijo, totalizando 4,4 millones de conexiones en 2024, lo que se refleja en un aumento del 69,5% en la velocidad promedio de descarga registrada en el país. Este crecimiento evidencia una transición tecnológica acelerada que exige a los operadores contar con herramientas capaces de gestionar y analizar información de infraestructura de manera eficiente y actualizada. Adicionalmente, al cierre del cuarto trimestre de 2024, Colombia registró un total de 9,09 millones de accesos fijos a internet, con un incremento de aproximadamente 210.000 conexiones respecto al mismo período del año anterior, según el Boletín Trimestral TIC del Ministerio de Tecnologías de la Información y las Comunicaciones (MinTIC).

En este escenario de expansión, la gestión de información geoespacial se convierte en un factor crítico de competitividad. Los datos de la CRC revelan que departamentos como Vaupés, Guainía, Amazonas, Vichada y Chocó presentan la menor densidad de conexiones fijas por cada 100 habitantes, lo que evidencia un rezago estructural en la infraestructura de acceso fijo y señala zonas prioritarias de análisis y expansión para los operadores. Esta brecha de cobertura implica que los equipos de análisis territorial de los ISPs deben evaluar constantemente nuevas zonas de despliegue, lo cual demanda herramientas especializadas que agilicen ese proceso de manera confiable.

En el contexto latinoamericano, Colombia se posiciona como uno de los mercados más dinámicos de la región. El país ocupó el noveno lugar entre los países de la OCDE con mayor crecimiento en fibra óptica durante 2023, y según un estudio de Telefónica Colombia, un incremento del 10% en la penetración de fibra óptica en los municipios podría traducirse en un aumento del 0,5% del PIB per cápita, lo que subraya el alto impacto estratégico que tiene la expansión de red para el desarrollo económico del país.

Frente a este panorama, la tendencia hacia la automatización, el uso de plataformas web basadas en la nube y la adopción de analítica geoespacial aplicada al negocio confirman la existencia de una oportunidad real para el desarrollo de soluciones especializadas. Sin embargo, actualmente no se identifica en el mercado regional una herramienta que integre de forma cohesionada la carga de archivos KMZ, la consulta de cobertura, la visualización multiproveedor y la generación automatizada de reportes en un único entorno web. Esta ausencia representa tanto una necesidad insatisfecha como un espacio de posicionamiento estratégico para Consultorias_ISP.

**Referencias:**
- [Comisión de Regulación de Comunicaciones (CRC) — Reporte de Industria 2024](https://www.crcom.gov.co/es/pagina/reportes-de-industria)
- [MinTIC — Boletín Trimestral TIC Q4 2024](https://mintic.gov.co/portal/inicio/Sala-de-Prensa/Noticias/)
- [CRC — Portal de Datos Abiertos del Sector TIC (Postdata)](https://postdata.gov.co)

---

## 2.2 Segmentación del Mercado

El mercado objetivo de Consultorias_ISP está conformado por organizaciones que operan, analizan o interactúan con infraestructura de telecomunicaciones. A partir de sus características y necesidades particulares, se identifican los siguientes segmentos:

**Proveedores de Servicios de Internet (ISPs):** Empresas que administran redes de fibra óptica y requieren gestionar su información de infraestructura de forma segura, evaluar la presencia de competidores en zonas de interés y participar en procesos de análisis comparativo de cobertura.

**Empresas de consultoría tecnológica y telecomunicaciones:** Organizaciones que acompañan proyectos de expansión de red, realizan estudios de factibilidad técnica y necesitan herramientas que les permitan consolidar y analizar información de múltiples proveedores en tiempos reducidos.

**Áreas internas de planeación y expansión:** Unidades funcionales dentro de los operadores de red, responsables de identificar nuevas oportunidades de despliegue, evaluar la viabilidad de proyectos y optimizar la asignación de recursos técnicos y financieros.

**Áreas comerciales y de atención a clientes corporativos:** Equipos que necesitan verificar con rapidez y confiabilidad la disponibilidad de servicio en ubicaciones específicas para responder solicitudes de clientes o sustentar propuestas comerciales.

Cada uno de estos segmentos comparte una necesidad transversal: acceder a información geográfica confiable de manera ágil y sin depender de herramientas técnicas especializadas que requieran conocimientos avanzados en sistemas de información geográfica.

---

## 2.3 Clientes Objetivo

Los clientes objetivo de Consultorias_ISP son los perfiles que interactúan directamente con la plataforma y se benefician de sus funcionalidades de forma diferenciada:

**Analistas de cobertura:** Constituyen el usuario principal de la plataforma. Su función consiste en evaluar la disponibilidad de servicio en direcciones específicas, responder consultas de clientes y elaborar estudios de factibilidad. Sus principales necesidades son la velocidad en la obtención de resultados, la precisión en la interpretación de datos geográficos y la posibilidad de gestionar múltiples consultas de forma simultánea. Actualmente, estos usuarios invierten una cantidad considerable de tiempo en revisiones manuales que podrían automatizarse, lo que afecta directamente su productividad y la calidad de su trabajo.

**Equipos de expansión de red:** Responsables de identificar zonas de crecimiento, analizar la densidad de infraestructura existente y comparar la presencia de distintos proveedores en áreas estratégicas. Valoran especialmente la capacidad de visualizar información geográfica de múltiples ISPs en un mismo entorno y de generar reportes que respalden sus decisiones de inversión y despliegue.

**Proveedores de Servicios de Internet (ISPs) externos:** Participan en la plataforma como aportantes de información geoespacial, cargando sus archivos KMZ a través de mecanismos seguros y controlados. Su principal interés es gestionar su información de infraestructura sin exponer datos sensibles ni acceder a información de terceros.

**Administradores del sistema:** Perfil estratégico que garantiza la operación segura y eficiente de la plataforma. Se encargan de la gestión de usuarios, la asignación de roles y permisos, el monitoreo de cargas de archivos y la supervisión general de la seguridad del sistema. Su comportamiento está orientado al control, la trazabilidad y la protección de la información.

En conjunto, estos perfiles reflejan la diversidad de necesidades que Consultorias_ISP busca atender, consolidando una propuesta de valor que responde tanto a requerimientos operativos del día a día como a objetivos estratégicos de mediano y largo plazo.

---

## 3. Producto o Servicio (Sección completa)

### 3.1 Descripción del Producto / Servicio

**Consultorias_ISP** es una plataforma web especializada en el análisis de cobertura de infraestructura de fibra óptica para empresas del sector de telecomunicaciones. Su propósito es transformar un proceso actualmente manual, lento y disperso en una solución centralizada, segura y trazable que permita consultar cobertura, visualizar infraestructura geográfica y generar reportes de factibilidad de manera ágil.

El producto está diseñado para organizaciones que trabajan con archivos geoespaciales en formato **KMZ**, los cuales contienen información sensible sobre redes de telecomunicaciones. En el proceso tradicional, estos archivos deben abrirse manualmente en herramientas externas y revisarse uno por uno para determinar si una dirección cuenta o no con cobertura. Esta dinámica consume tiempo, exige conocimiento técnico y aumenta el riesgo de errores en la interpretación de la información.

Frente a esta necesidad, la solución propuesta ofrece una experiencia digital integrada que permite:

* **Cargar y gestionar archivos KMZ** de diferentes proveedores ISP de forma segura.
* **Procesar información geoespacial** para convertirla en datos consultables dentro de la plataforma.
* **Consultar cobertura por dirección específica**, obteniendo resultados rápidos sobre disponibilidad de servicio, proximidad de infraestructura y proveedores cercanos.
* **Visualizar la infraestructura en un mapa interactivo**, facilitando el análisis territorial y comparativo entre distintos ISPs.
* **Subir archivos CSV con múltiples direcciones** para ejecutar consultas masivas en un solo proceso.
* **Generar y descargar reportes automáticos** con resultados estructurados y trazables.
* **Mantener historial de consultas y ejecuciones**, permitiendo control, seguimiento y auditoría operativa.
* **Administrar usuarios, roles y permisos**, garantizando seguridad y acceso según perfil.

Desde la perspectiva del servicio, **Consultorias_ISP** no solo funciona como una herramienta tecnológica, sino como un apoyo operativo para procesos de evaluación de cobertura, estudios de factibilidad y análisis de expansión de red. Su uso permite a los equipos de trabajo reducir tiempos de análisis, mejorar la consistencia de los resultados y tomar decisiones con base en información geográfica consolidada.

### 3.2 Funcionalidades principales del producto

#### 3.2.1 Gestión segura de información geoespacial
La plataforma permite recibir archivos KMZ provenientes de proveedores de internet o de administradores autorizados, validarlos y almacenarlos de forma segura. Esto garantiza que la información de infraestructura pueda ser utilizada en los análisis sin depender de herramientas externas ni de revisiones manuales repetitivas.

#### 3.2.2 Consulta individual de cobertura
El usuario puede ingresar una dirección específica en la plataforma y obtener una respuesta sobre la cobertura disponible en esa ubicación. El sistema procesa la dirección, la convierte en coordenadas y la contrasta con la información geoespacial registrada para determinar cercanía de red, posibles proveedores e información relevante para la factibilidad del servicio.

#### 3.2.3 Análisis masivo por CSV
La solución permite cargar archivos con múltiples direcciones para ejecutar consultas en lote. Esta funcionalidad es especialmente valiosa para proyectos corporativos, expansiones de red o estudios de mercado que requieren evaluar muchas ubicaciones al mismo tiempo.

#### 3.2.4 Visualización geográfica centralizada
Uno de los elementos más importantes del producto es el mapa interactivo, en el cual se puede visualizar la infraestructura disponible y superponer información de diferentes ISPs. Esto facilita el análisis comparativo y mejora la comprensión del contexto geográfico de cada consulta.

#### 3.2.5 Reportes automatizados
La plataforma genera reportes descargables con los resultados obtenidos en las consultas individuales o masivas. Estos reportes permiten estandarizar la información entregada a clientes, áreas internas o equipos de expansión, aportando orden, trazabilidad y soporte documental para la toma de decisiones.

### 3.3 ¿Cómo resuelve el producto el problema del cliente?
El producto responde directamente a una necesidad crítica del sector: **agilizar y mejorar el análisis de cobertura de fibra óptica**.

Actualmente, muchas organizaciones deben revisar manualmente archivos KMZ en herramientas de visualización geográfica para responder preguntas como:

* ¿Hay cobertura en esta dirección?
* ¿Qué proveedor tiene infraestructura más cercana?
* ¿Qué zonas son viables para expansión?
* ¿Cómo evaluar cientos de direcciones sin invertir días o semanas de trabajo?

La plataforma resuelve este problema al:

* **Automatizar tareas repetitivas** que hoy requieren revisión manual.
* **Centralizar la información** de múltiples proveedores en un solo entorno.
* **Reducir tiempos operativos**, pasando de análisis largos y manuales a consultas rápidas.
* **Disminuir errores humanos**, al aplicar una lógica uniforme en cada consulta.
* **Facilitar la toma de decisiones**, gracias a reportes claros y visualización geográfica.
* **Mejorar la trazabilidad**, permitiendo consultar historiales y resultados previos.

En otras palabras, el producto convierte un proceso artesanal y dependiente de herramientas externas en una capacidad digital propia de la organización, más eficiente, escalable y confiable.

### 3.4 Propuesta de Valor
La propuesta de valor de **Consultorias_ISP** consiste en ofrecer a empresas del sector telecomunicaciones una plataforma web especializada que **automatiza el análisis de cobertura de fibra óptica**, integrando procesamiento geoespacial, visualización en mapa, consultas individuales y masivas, y generación de reportes en un solo sistema.

El valor entregado al cliente se resume en los siguientes beneficios:

* **Ahorro significativo de tiempo:** reduce drásticamente el esfuerzo requerido para analizar cobertura en una o múltiples direcciones.
* **Mayor precisión en los resultados:** minimiza errores asociados al análisis manual de archivos geográficos.
* **Centralización de la información:** consolida en una sola plataforma datos provenientes de distintos ISPs.
* **Mejor soporte para decisiones estratégicas:** entrega resultados claros para evaluar factibilidad, cobertura y expansión.
* **Facilidad de uso:** permite que usuarios no especializados en herramientas GIS puedan realizar consultas útiles para el negocio.
* **Seguridad y control:** protege información sensible de infraestructura mediante gestión de usuarios, roles y accesos.
* **Escalabilidad operativa:** posibilita pasar de consultas puntuales a análisis masivos sin cambiar de herramienta ni proceso.
* **Trazabilidad y estandarización:** genera reportes uniformes y mantiene historial de consultas para respaldo operativo.

### 3.5 Diferenciadores del producto
La solución propuesta se diferencia de otras herramientas disponibles en el mercado porque no busca ser una plataforma geoespacial generalista, sino una solución **enfocada específicamente en el problema de negocio del análisis de cobertura para telecomunicaciones**.

Sus principales diferenciadores son:

* Está orientada a un **caso de uso concreto**, no a análisis geoespaciales genéricos.
* Permite integrar en un mismo flujo la **carga de KMZ, consulta de cobertura, visualización y reporte**.
* Reduce la dependencia de herramientas como Google Earth o software GIS de escritorio.
* Facilita el uso por parte de perfiles operativos y de negocio, no únicamente usuarios técnicos.
* Responde a necesidades reales del sector telecomunicaciones, especialmente en contextos de evaluación de factibilidad y expansión.

### 3.6 Valor para los clientes objetivo

#### Analistas de cobertura
Obtienen una herramienta que acelera sus consultas diarias, mejora la consistencia de los resultados y les permite responder solicitudes en menos tiempo.

#### Equipos de expansión
Pueden analizar nuevas zonas, comparar presencia de competidores y evaluar oportunidades de despliegue con información más clara y centralizada.

#### ISPs externos
Disponen de un mecanismo controlado para cargar su infraestructura al sistema sin exponer información innecesaria ni acceder a datos de terceros.

#### Administradores del sistema
Cuentan con funciones de control, gestión de usuarios y monitoreo operativo que garantizan orden y seguridad en la plataforma.

### 3.7 Síntesis de la propuesta de valor
En síntesis, **Consultorias_ISP** ofrece una solución especializada que transforma el análisis de cobertura de fibra óptica en un proceso **más rápido, centralizado, seguro y útil para la toma de decisiones**. Su valor principal no está únicamente en mostrar mapas, sino en convertir datos geoespaciales complejos en información práctica, accionable y comprensible para el negocio.