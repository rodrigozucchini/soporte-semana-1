# Soporte IT: el rol, los tickets y el hardware

Guía de estudio paso a paso. Va de lo organizativo (quién hace qué, cómo se gestiona un problema) a lo técnico (qué hay dentro de una PC y cómo diagnosticarla).

## Índice

1. [El rol: N1, N2, N3 y NOC](#1-el-rol-n1-n2-n3-y-noc)
2. [Ciclo de vida de un ticket](#2-ciclo-de-vida-de-un-ticket)
3. [SLA y conceptos relacionados](#3-sla-y-conceptos-relacionados)
4. [Hardware de PC y notebooks: componentes](#4-hardware-de-pc-y-notebooks-componentes)
5. [BIOS/UEFI y POST](#5-biosuefi-y-post)
6. [RAM](#6-ram)
7. [Discos y almacenamiento](#7-discos-y-almacenamiento)
8. [Fuentes de alimentación](#8-fuentes-de-alimentación)
9. [Periféricos](#9-periféricos)
10. [Diagnóstico por descarte](#10-diagnóstico-por-descarte)
11. [Checklist: "no enciende"](#11-checklist-no-enciende)
12. [Checklist: "no da video"](#12-checklist-no-da-video)
13. [Inventario de hardware de tu PC](#13-inventario-de-hardware-de-tu-pc)
14. [Glosario rápido](#14-glosario-rápido)
15. [Preguntas típicas de entrevista](#15-preguntas-típicas-de-entrevista)
16. [Ejercicios de práctica](#16-ejercicios-de-práctica)

---

## 1. El rol: N1, N2, N3 y NOC

### 1.1 Por qué existen los niveles

Una mesa de ayuda recibe cientos de pedidos distintos. Si todos los resolviera la misma persona, los problemas simples harían esperar a los complejos y los especialistas perderían el tiempo en cosas triviales. Por eso el soporte se organiza en **niveles (tiers)**: cada nivel resuelve lo que puede y **escala** lo que excede su alcance.

La regla de oro: **un buen nivel resuelve rápido lo que le corresponde y escala bien lo que no**. Escalar no es un fracaso; escalar mal (sin datos, sin pasos probados) sí.

### 1.2 Los niveles

| Nivel | Nombre habitual | Qué resuelve | Ejemplos |
|---|---|---|---|
| **N0** | Autoservicio | El usuario se resuelve solo | Portal de contraseñas, base de conocimiento, chatbot |
| **N1** | Mesa de ayuda / Service Desk | Problemas comunes con procedimiento conocido | Reseteo de contraseña, alta de usuario, impresora sin conexión, configurar correo, "no tengo internet" |
| **N2** | Soporte técnico avanzado / en sitio | Problemas que requieren análisis o acceso técnico | Diagnóstico de hardware, reinstalación de SO, problemas de red local, software que falla, imágenes de equipos |
| **N3** | Especialistas / ingeniería | Problemas complejos, de causa raíz o de infraestructura | Servidores, Active Directory, bases de datos, redes complejas, bugs de aplicaciones, escalado con proveedores |
| **N4** | Proveedor / fabricante | Fallas que solo el fabricante puede resolver | Defectos de firmware, garantías, bugs del producto |

> No todas las empresas usan los mismos nombres. En una pyme puede haber una sola persona que hace N1+N2. Lo importante es entender la lógica de escalamiento.

### 1.3 N1 en detalle (el puesto más común para empezar)

**Tareas típicas**
- Atender llamadas, chats, mails y tickets.
- Identificar al usuario y verificar su identidad antes de tocar cuentas.
- Resolver con guiones/procedimientos (scripts, KB).
- Registrar todo en el ticket.
- Escalar a N2 con la información completa.
- Hacer seguimiento y cerrar.

**Qué debe saber**
- Windows a nivel usuario avanzado, Office/Microsoft 365, correo, VPN, impresoras.
- Conceptos básicos de red: IP, DHCP, DNS, Wi-Fi, ping.
- Hardware básico (esta guía).
- Comunicación clara, paciencia, hablar sin jerga con el usuario.

### 1.4 N2 en detalle

- Atiende lo que N1 escaló.
- Diagnóstico profundo: logs, visor de eventos, herramientas de disco, memoria, red.
- Soporte presencial o remoto con acceso administrativo.
- Reemplazo de piezas, instalación de equipos, imágenes y despliegues.
- Documenta soluciones nuevas para que N1 las use (alimenta la base de conocimiento).

### 1.5 N3 en detalle

- Analiza **causa raíz** (root cause analysis) de problemas recurrentes.
- Administra servidores, directorio, backups, virtualización, redes.
- Trabaja con proveedores y con desarrollo.
- Define procedimientos y automatiza.

### 1.6 NOC (Network Operations Center)

El **NOC** no es "otro nivel de soporte": es un equipo que **monitorea la infraestructura de forma proactiva**, 24/7 en muchas empresas.

| | Service Desk | NOC |
|---|---|---|
| Foco | Usuarios y sus problemas | Infraestructura y servicios |
| Cómo se entera | El usuario avisa | Una herramienta de monitoreo alerta |
| Enfoque | Reactivo | Proactivo (idealmente detecta antes que el usuario) |
| Ejemplos | "No me anda el mail" | "Se cayó el enlace de la sucursal", "disco al 95% en el servidor" |
| Herramientas | Ticketera, control remoto | Zabbix, Nagios, PRTG, Grafana, SolarWinds |

El NOC detecta, clasifica, resuelve lo que puede (reiniciar un servicio, abrir un caso con el ISP) y escala a N2/N3 cuando hace falta. Muchos perfiles de N1 en empresas grandes empiezan en un NOC.

### 1.7 Flujo de escalamiento

```
Usuario reporta  →  N1 (registra, diagnostica, intenta resolver)
                        │ no puede
                        ▼
                    N2 (análisis técnico, presencial/remoto)
                        │ no puede
                        ▼
                    N3 (especialista, causa raíz)
                        │ no puede
                        ▼
                    Proveedor / fabricante

NOC ──► alerta automática ──► abre ticket ──► N2/N3 según corresponda
```

**Tipos de escalamiento**
- **Funcional (horizontal):** se pasa a quien tiene el conocimiento (N1 → N2).
- **Jerárquico (vertical):** se avisa a un superior porque el caso es crítico o el SLA está en riesgo.

### 1.8 Cómo escalar bien

Antes de escalar, el ticket debe incluir:

1. **Quién** reporta (nombre, área, contacto).
2. **Qué** pasa exactamente (síntoma, mensaje de error textual).
3. **Desde cuándo** y si cambió algo antes.
4. **A quién afecta** (una persona, un área, todos).
5. **Qué ya se probó** y con qué resultado.
6. **Datos del equipo** (nombre, modelo, SO, IP, número de serie).
7. **Urgencia** y por qué.

> Escalar un ticket que dice "no anda la PC" obliga al siguiente nivel a empezar de cero. Es lo que más molesta entre niveles.

### 1.9 Habilidades blandas

- **Escucha activa:** dejar hablar, repetir con tus palabras lo que entendiste.
- **Empatía sin dramatismo:** "Entiendo que esto te frena el trabajo, lo vamos a revisar".
- **Lenguaje claro:** decir "reiniciá el equipo", no "hacé un power cycle".
- **Expectativas honestas:** no prometer tiempos que no controlás.
- **Gestión del estrés:** el usuario enojado casi nunca está enojado con vos.
- **Documentar siempre.**

---

## 2. Ciclo de vida de un ticket

Un **ticket** (o incidente) es el registro de un pedido o problema. Es la unidad básica de trabajo y la prueba de lo que pasó.

### 2.1 Incidente vs. solicitud vs. problema vs. cambio

Estos términos vienen de ITIL (el marco de buenas prácticas más usado en gestión de servicios de TI) y es común que los pregunten.

| Tipo | Definición | Ejemplo |
|---|---|---|
| **Incidente** | Interrupción o degradación de un servicio que ya funcionaba | "No puedo imprimir" |
| **Solicitud de servicio** | Pedido de algo estándar, no es una falla | Alta de usuario, instalar un programa, un mouse nuevo |
| **Problema** | Causa raíz de uno o más incidentes | Cada lunes se cae el VPN: ¿por qué? |
| **Cambio** | Modificación planificada de la infraestructura | Actualizar el firmware del switch |

El soporte N1 trabaja sobre todo con incidentes y solicitudes. Los problemas suelen investigarse en N2/N3.

### 2.2 Las etapas

```
1. Registro
2. Categorización
3. Priorización
4. Diagnóstico inicial
5. Resolución o escalamiento
6. Resolución (solución aplicada)
7. Verificación con el usuario
8. Cierre
9. Seguimiento / documentación
```

#### Etapa 1: Registro

Se crea el ticket con todos los datos. Los canales de entrada son teléfono, mail, portal web, chat, presencial o alerta automática.

Datos mínimos:
- Número de ticket (lo genera el sistema).
- Fecha y hora.
- Solicitante y datos de contacto.
- Descripción del problema **con las palabras del usuario** y mensajes de error textuales.
- Equipo afectado.

#### Etapa 2: Categorización

Se clasifica para poder medir y derivar. Ejemplo de árbol:

```
Hardware
 ├─ PC de escritorio
 │   ├─ No enciende
 │   └─ Sin video
 ├─ Notebook
 └─ Periféricos
Software
Red
Cuentas y accesos
```

Categorizar bien permite luego ver estadísticas ("este mes hubo 40 tickets de impresoras") y detectar problemas recurrentes.

#### Etapa 3: Priorización

La prioridad **no depende de quién grita más**. Se calcula con dos variables:

- **Impacto:** a cuántas personas o procesos afecta.
- **Urgencia:** qué tan rápido hay que resolverlo.

| Impacto \ Urgencia | Alta | Media | Baja |
|---|---|---|---|
| **Alto** (toda la empresa / servicio crítico) | P1 Crítica | P2 Alta | P3 Media |
| **Medio** (un área) | P2 Alta | P3 Media | P4 Baja |
| **Bajo** (una persona) | P3 Media | P4 Baja | P4 Baja |

Ejemplos:
- Se cayó el sistema de facturación para todos: **P1**.
- La notebook del gerente no enciende y tiene una reunión en una hora: **P2** (impacto bajo, urgencia alta, el negocio puede decidir subirla).
- Pedido de un segundo monitor: **P4**.

#### Etapa 4: Diagnóstico inicial

- Hacer **preguntas** para entender el problema.
- Reproducir el problema si es posible.
- Revisar la base de conocimiento: ¿ya se resolvió antes?
- Verificar si hay otros afectados (si hay muchos, puede ser un incidente mayor).

Preguntas útiles:
1. ¿Qué estabas haciendo cuando pasó?
2. ¿Qué mensaje aparece exactamente?
3. ¿Funcionaba antes? ¿Cuándo dejó de hacerlo?
4. ¿Cambió algo? (instalación, actualización, mudanza, corte de luz)
5. ¿Le pasa a otros?
6. ¿Pasa siempre o a veces?

#### Etapa 5: Resolución o escalamiento

- Si hay procedimiento conocido: aplicarlo.
- Si no: investigar un tiempo razonable y **escalar** con la información completa (ver 1.8).
- Cada acción se anota en el ticket.

#### Etapa 6: Resolución

Se aplica la solución y se anota **qué se hizo exactamente**. Es la parte que alimenta la base de conocimiento.

#### Etapa 7: Verificación

Pedir al usuario que **confirme** que funciona. Nunca cerrar sin confirmación. Ejemplo: "Probá imprimir de nuevo. ¿Salió bien?".

#### Etapa 8: Cierre

- Se asigna un **código de cierre** (resuelto, sin respuesta del usuario, duplicado, cancelado).
- Se informa al usuario.
- Muchos sistemas cierran automáticamente si el usuario no responde tras X días.

#### Etapa 9: Seguimiento

- Encuesta de satisfacción (CSAT).
- Si la solución fue nueva, crear o actualizar un artículo de conocimiento.
- Si el problema es recurrente, abrir un **registro de problema**.

### 2.3 Estados típicos de un ticket

| Estado | Significado |
|---|---|
| Nuevo | Recién creado, sin asignar |
| Asignado | Tiene responsable |
| En curso | Alguien está trabajando |
| Pendiente (espera al usuario) | Falta información o respuesta del usuario; **suele pausar el SLA** |
| Pendiente (espera a un tercero) | Se espera proveedor, repuesto, etc. |
| Escalado | Derivado a otro nivel |
| Resuelto | Solución aplicada, a la espera de confirmación |
| Cerrado | Finalizado |

### 2.4 Cómo escribir una buena nota de ticket

**Mala:**
> Pc no anda. Se reinició. Ok.

**Buena:**
> **Síntoma:** El equipo PC-CONT-04 no enciende. Al presionar el botón, el LED de la fuente no se prende.
> **Contexto:** Funcionaba ayer. Hubo un corte de luz a las 17:40.
> **Pruebas realizadas:** Se verificó el cable de alimentación (OK, probado en otro equipo), se probó otro tomacorriente, se verificó el interruptor trasero de la fuente (estaba en ON).
> **Resultado:** Sin cambios. Se sospecha fuente dañada.
> **Siguiente paso:** Escalar a N2 para prueba con fuente de reemplazo.

Reglas:
- Hechos, no suposiciones ("se sospecha" va marcado como tal).
- Pasos en orden cronológico.
- Que otra persona pueda continuar sin llamarte.
- Sin comentarios despectivos: el usuario puede leer el ticket.

### 2.5 Plantilla de ticket (copiar y usar)

```text
TICKET #: ________      Fecha/hora: ________
Solicitante: ________   Área: ________   Contacto: ________
Equipo (nombre / modelo / S/N): ________
Categoría: ________     Impacto: ___  Urgencia: ___  Prioridad: ___

DESCRIPCIÓN (palabras del usuario + mensaje de error exacto):
________________________________________________

DESDE CUÁNDO / QUÉ CAMBIÓ:
________________________________________________

AFECTA A: [ ] una persona  [ ] un área  [ ] toda la empresa

ACCIONES REALIZADAS (en orden):
1.
2.
3.

RESULTADO:
SOLUCIÓN / ESCALADO A:
CONFIRMACIÓN DEL USUARIO: [ ] Sí  [ ] No    Cierre: ________
```

### 2.6 Incidente mayor

Cuando un incidente afecta un servicio crítico o a muchas personas, se declara **incidente mayor**: se avisa a gerencia, se asigna un responsable de coordinación, se comunica el estado periódicamente y se hace un análisis posterior (post-mortem) para evitar que se repita.

---

## 3. SLA y conceptos relacionados

### 3.1 Qué es un SLA

**SLA (Service Level Agreement)**: acuerdo formal entre quien presta un servicio y quien lo recibe, que define **qué nivel de servicio** se garantiza y qué pasa si no se cumple. En soporte, fija tiempos máximos para responder y resolver.

### 3.2 Términos que se confunden

| Sigla | Significado | Entre quiénes | Ejemplo |
|---|---|---|---|
| **SLA** | Service Level Agreement | Proveedor ↔ cliente | "Responderemos P1 en 15 minutos" |
| **OLA** | Operational Level Agreement | Equipos internos | "N2 toma los tickets escalados en 30 min" |
| **UC** | Underpinning Contract | Empresa ↔ proveedor externo | "El fabricante entrega repuestos en 48 h" |
| **SLO** | Service Level Objective | Meta interna medible | "99,9% de disponibilidad" |
| **SLI** | Service Level Indicator | La métrica real | "Disponibilidad medida este mes: 99,95%" |

Relación: el **SLI** mide, el **SLO** es la meta, el **SLA** es el compromiso (con consecuencias).

### 3.3 Tiempo de respuesta vs. tiempo de resolución

- **Tiempo de respuesta:** desde que se crea el ticket hasta el **primer contacto útil** (no un mail automático).
- **Tiempo de resolución:** desde que se crea hasta que se **resuelve**.

Ejemplo de tabla SLA:

| Prioridad | Descripción | Respuesta | Resolución |
|---|---|---|---|
| P1 Crítica | Servicio caído para toda la empresa | 15 min | 4 h |
| P2 Alta | Afecta a un área o a un usuario clave | 30 min | 8 h |
| P3 Media | Un usuario, hay alternativa | 2 h | 2 días hábiles |
| P4 Baja | Consulta o mejora | 1 día hábil | 5 días hábiles |

(Los valores son ejemplos; cada empresa define los suyos.)

### 3.4 Horario de cobertura y relojes

- **Horario hábil (8x5):** de lunes a viernes, ej. 9 a 18. El reloj solo corre en ese horario.
- **24x7:** cobertura continua, típica de NOC y servicios críticos.
- **Pausa del reloj:** cuando el ticket queda esperando al usuario o a un tercero, el SLA suele **pausarse**. Por eso es importante usar bien los estados.

### 3.5 Incumplimiento (breach) y escalamiento por SLA

Los sistemas de tickets avisan cuando un ticket se acerca al vencimiento (por ejemplo al 75% del tiempo). Es una señal para:

- Priorizarlo.
- Avisar al supervisor (escalamiento jerárquico).
- Comunicar al usuario si va a haber demora.

Consecuencias de incumplir: penalidades contractuales, créditos al cliente, mala evaluación del equipo.

### 3.6 Métricas habituales de una mesa de ayuda

| Métrica | Qué mide |
|---|---|
| **FCR** (First Contact Resolution) | % resuelto en el primer contacto |
| **MTTR** (Mean Time To Repair/Resolve) | Tiempo promedio de resolución |
| **MTTA** | Tiempo promedio hasta que alguien toma el ticket |
| **CSAT** | Satisfacción del usuario |
| **Backlog** | Tickets abiertos sin resolver |
| **Tasa de reapertura** | % de tickets que se reabren (indica soluciones malas) |
| **Cumplimiento de SLA** | % de tickets dentro del plazo |

---

## 4. Hardware de PC y notebooks: componentes

### 4.1 Mapa general de una PC de escritorio

```
                 ┌───────────── Fuente (PSU) ─────────────┐
                 │ alimenta a todo                        │
                 ▼                                        ▼
   ┌──────────────────────────┐                  Discos / GPU / ventiladores
   │  Placa madre (motherboard)│
   │  ├─ Zócalo CPU ── CPU + cooler
   │  ├─ Slots DIMM ── RAM
   │  ├─ Slot PCIe x16 ── Placa de video (GPU)
   │  ├─ M.2 / SATA ── SSD / HDD
   │  ├─ Chip de BIOS/UEFI + pila CMOS
   │  └─ Conectores del gabinete (power, reset, USB, audio)
   └──────────────────────────┘
```

### 4.2 Componentes uno por uno

#### CPU (procesador)
- Ejecuta las instrucciones. Se mide en núcleos, hilos y frecuencia (GHz).
- Fabricantes: Intel (Core i3/i5/i7/i9) y AMD (Ryzen 3/5/7/9).
- Se instala en el **socket** de la placa; tiene que ser compatible (LGA 1700, AM4, AM5, etc.).
- Necesita **pasta térmica** y un **disipador/cooler**.
- Algunos tienen **gráficos integrados** (iGPU): Intel sin sufijo F, AMD con sufijo G o serie 7000 en adelante.

#### Placa madre (motherboard)
- Conecta todos los componentes. Define qué CPU, RAM y almacenamiento se pueden usar.
- **Factores de forma:** ATX (grande), micro-ATX, mini-ITX.
- Incluye **chipset**, conectores, el chip de BIOS/UEFI y una **pila CR2032** que mantiene la hora y la configuración.
- Muchas traen **LEDs de depuración** o display de códigos para diagnosticar (ver sección 5).

#### RAM
- Memoria de trabajo, volátil (se borra al apagar). Ver sección 6.

#### Almacenamiento
- HDD, SSD SATA, NVMe. Ver sección 7.

#### GPU (placa de video)
- Procesa gráficos. Puede ser **integrada** (dentro de la CPU) o **dedicada** (placa en slot PCIe).
- Las dedicadas necesitan a veces alimentación extra de la fuente (6/8 pines o 12VHPWR).
- Si hay placa dedicada, el monitor se conecta **a la placa de video**, no a la placa madre. Error muy común.

#### Fuente de alimentación (PSU)
- Convierte la corriente alterna (220 V) en continua (12 V, 5 V, 3,3 V). Ver sección 8.

#### Gabinete y refrigeración
- Gabinete: estructura, flujo de aire, botones frontales y puertos.
- Refrigeración: cooler de CPU, ventiladores del gabinete, refrigeración líquida (AIO).
- Una mala ventilación causa **thermal throttling** (el procesador baja velocidad) o apagados.

### 4.3 Notebooks: qué cambia

| Aspecto | PC de escritorio | Notebook |
|---|---|---|
| Fuente | Interna, reemplazable | Cargador externo + batería |
| RAM | DIMM | SO-DIMM (a veces soldada, no ampliable) |
| Discos | 3,5" / 2,5" / M.2 | 2,5" o M.2 (a veces soldado) |
| GPU | Reemplazable | Casi siempre integrada o soldada |
| Pantalla | Monitor externo | Panel + cable flex + bisagras |
| Teclado/mouse | Externos | Integrados (teclado flex, touchpad) |
| Refrigeración | Ventiladores grandes | Heatpipes + ventilador pequeño (se tapa de polvo) |
| Reparabilidad | Alta | Variable, a veces muy baja |

**Componentes propios de notebooks**
- **Batería:** de litio, se degrada. Puede hincharse (ver peligro abajo).
- **Cargador (adaptador):** tiene voltaje y amperaje específicos. Usar uno incorrecto puede dañar el equipo.
- **Conector de carga (DC jack):** se rompe seguido; síntoma típico: carga solo con cierto ángulo.
- **Cable flex de pantalla:** si se daña, imagen parpadea o falla al mover la tapa.
- **Batería CMOS** y **EC (controlador embebido)**.

> **Seguridad con baterías hinchadas:** si la batería está abultada, empuja el touchpad o la tapa, **no cargar ni usar el equipo**. Desconectar con cuidado, no perforar ni aplastar, y llevarla a un punto de reciclaje de baterías.

### 4.4 Seguridad y buenas prácticas al abrir equipos

1. **Apagar y desenchufar** (y sacar la batería en notebooks cuando se pueda).
2. **Descarga electrostática (ESD):** usar pulsera antiestática o tocar el chasis metálico antes de manipular. Sujetar las placas por los bordes.
3. **Mantener presionado el botón de encendido** unos 10 segundos con el equipo desenchufado para descargar la energía residual.
4. **Nunca abrir una fuente de alimentación**: tiene capacitores que retienen carga peligrosa incluso desconectada.
5. Fotografiar los cables antes de desconectarlos; ordenar los tornillos por zona.
6. No forzar conectores: casi todos tienen **posición única**.
7. Si es de la empresa, verificar que abrirlo no anule garantía.

### 4.5 Herramientas básicas

- Destornilladores Phillips (varios tamaños) y torx.
- Pulsera antiestática.
- Pinza y espátula plástica (spudger) para abrir notebooks.
- Pasta térmica y alcohol isopropílico.
- Aire comprimido o soplador (soplar ventiladores **sujetándolos** para que no giren de más).
- Multímetro.
- Probador de fuente (PSU tester).
- Pendrive booteable (diagnóstico, instalación).
- Linterna.
- Componentes de prueba: RAM, fuente y disco que se sepan funcionales.

---

## 5. BIOS/UEFI y POST

### 5.1 Qué son

- **BIOS** (Basic Input/Output System): firmware tradicional de la placa madre. Se inicia antes que el sistema operativo.
- **UEFI** (Unified Extensible Firmware Interface): reemplazo moderno de BIOS. Interfaz gráfica, soporte de discos grandes con **GPT**, arranque rápido, **Secure Boot**.
- Hoy casi todas las placas son UEFI, aunque la gente siga diciendo "BIOS".

| | BIOS (legacy) | UEFI |
|---|---|---|
| Tabla de particiones | MBR (hasta 2 TB) | GPT (más de 2 TB) |
| Interfaz | Texto | Gráfica, mouse |
| Arranque | Más lento | Más rápido |
| Seguridad | Limitada | Secure Boot, TPM |
| Modo de arranque | Legacy | UEFI (con CSM para compatibilidad) |

### 5.2 Cómo entrar

Presionar una tecla repetidamente apenas se enciende:

| Fabricante | Tecla habitual |
|---|---|
| Genérico / placas de escritorio | **Supr (Del)** o F2 |
| Dell | F2 (menú de arranque: F12) |
| HP | Esc → F10 (menú de arranque: F9) |
| Lenovo | F1 o F2 (menú: F12; algunos tienen botón Novo) |
| Asus | F2 o Supr (menú: F8/Esc) |
| Acer | F2 o Supr |
| MSI | Supr |
| Gigabyte | Supr |

En Windows 10/11 también: Configuración → Recuperación → Inicio avanzado → Solucionar problemas → Opciones avanzadas → Configuración de firmware UEFI.

### 5.3 Qué se configura

- Fecha y hora.
- **Orden de arranque (Boot order):** qué disco/USB inicia primero.
- **Secure Boot:** solo permite cargar sistemas operativos firmados. A veces hay que desactivarlo para instalar ciertas distribuciones.
- **TPM:** chip de seguridad (Windows 11 lo exige, versión 2.0).
- **Virtualización (Intel VT-x / AMD-V / SVM):** necesaria para máquinas virtuales.
- **Modo SATA (AHCI / RAID / IDE):** si se cambia con Windows instalado, puede dejar de arrancar. Cuidado.
- **XMP/EXPO/DOCP:** perfiles de memoria a la velocidad anunciada.
- **CSM (Compatibility Support Module):** permite arrancar en modo legacy.
- **Contraseñas** de BIOS y de arranque.
- **Wake on LAN**, ventiladores, etc.

### 5.4 Actualizar y resetear la BIOS

**Resetear a valores de fábrica**
1. Desde el menú: "Load Optimized Defaults" / "Restore defaults".
2. Si no se puede entrar: **sacar la pila CR2032** unos minutos con el equipo desenchufado, o usar el **jumper CLR_CMOS** de la placa.

**Actualizar (flashear)**
- Solo si hay una razón (compatibilidad de CPU, bug corregido).
- Usar el archivo oficial del fabricante, con la **alimentación estable** (en notebook, con cargador y batería).
- **No apagar durante el proceso**: puede dejar la placa inutilizable.

### 5.5 POST (Power-On Self-Test)

Al encender, antes de cargar el sistema operativo, el firmware hace una autoprueba de los componentes críticos: CPU, memoria, video, teclado, etc.

**Secuencia simplificada de arranque**

```
1. Botón de encendido
2. La fuente entrega energía (señal Power Good)
3. La CPU arranca y ejecuta el firmware (BIOS/UEFI)
4. POST: prueba CPU, RAM, video, periféricos básicos
5. Detecta dispositivos de arranque
6. Carga el gestor de arranque (bootloader) del disco
7. El bootloader carga el sistema operativo
```

**Si el POST pasa:** se ve el logo del fabricante o texto, y se sigue al arranque. Suele haber **un pitido corto** en equipos con speaker.

**Si el POST falla**, el equipo avisa de varias formas:

1. **Pitidos (beep codes):** cuántos y de qué duración indica el error.
2. **LEDs de depuración** en la placa (CPU, DRAM, VGA, BOOT).
3. **Display de códigos (Q-Code)** en placas de gama alta.
4. **Mensajes en pantalla** (si hay video).
5. **Luces del equipo** (en notebooks, el LED parpadea con patrones).

### 5.6 Códigos de pitidos (orientativos)

> Los códigos **varían según fabricante de BIOS** (AMI, Award, Phoenix) y modelo. **Siempre confirmar en el manual de la placa o del equipo.** Esta tabla es solo orientativa.

| Patrón | Significado habitual |
|---|---|
| 1 pitido corto | POST correcto (muchos equipos) |
| Pitidos continuos o repetidos largos | Problema de RAM o fuente |
| 1 largo + 2 cortos / 1 largo + 3 cortos | Problema de video (según BIOS) |
| Sin pitidos y sin imagen | Fuente, CPU, placa o no hay speaker |
| 3 cortos (AMI) | Falla de memoria base |
| Pitidos que se repiten en bucle | Casi siempre RAM mal asentada |

**Nota:** muchas placas modernas no traen speaker. Se puede comprar uno barato y conectarlo al header de la placa para diagnosticar.

### 5.7 LEDs de depuración típicos

| LED | Si queda encendido… |
|---|---|
| **CPU** | Problema de procesador o su alimentación (cable EPS de 4/8 pines) |
| **DRAM** | Problema de RAM |
| **VGA** | Problema de placa de video |
| **BOOT** | No encuentra dispositivo de arranque |

Es una de las ayudas más rápidas para diagnosticar y conviene mirarlo siempre.

### 5.8 Errores típicos tras el POST

| Mensaje | Causa probable | Qué hacer |
|---|---|---|
| "No bootable device" / "Operating system not found" | Disco desconectado, orden de arranque mal, sistema dañado | Revisar orden de arranque, cables, ver si el disco aparece en BIOS |
| "CMOS checksum error" / hora incorrecta | Pila CMOS agotada | Reemplazar CR2032 |
| "CPU fan error" | Ventilador desconectado o fallando | Revisar header CPU_FAN, limpiar o cambiar |
| "Keyboard error / press F1" | Teclado desconectado o falla | Conectar otro; o desactivar el aviso en BIOS |
| "Overclocking failed" | Configuración inestable | Cargar defaults |
| "Reboot and select proper boot device" | Sin disco de arranque válido | Revisar BIOS y disco |
| "SMART failure predicted" | El disco informa que va a fallar | **Respaldar de inmediato** y reemplazar |

---

## 6. RAM

### 6.1 Qué es y para qué sirve

Memoria **volátil** de acceso rápido donde se cargan los programas y datos en uso. Más RAM permite tener más cosas abiertas sin que el sistema use el disco como memoria (**swap / archivo de paginación**), que es mucho más lento.

### 6.2 Generaciones

| Tipo | Años | Notas |
|---|---|---|
| DDR3 | 2007 en adelante | Obsoleta, aún en equipos viejos |
| DDR4 | 2014 en adelante | Muy extendida |
| DDR5 | 2021 en adelante | Más rápida, ECC integrada a nivel de chip |

**No son intercambiables:** cada generación tiene la muesca (notch) en distinta posición y no entra en el slot de otra. No forzar.

### 6.3 Formatos

- **DIMM:** escritorio (288 pines en DDR4/DDR5).
- **SO-DIMM:** notebooks y mini PC (más corta).
- **ECC:** con corrección de errores, para servidores.
- **Registered/Buffered (RDIMM):** servidores.

### 6.4 Conceptos importantes

- **Capacidad:** GB totales (8, 16, 32…).
- **Velocidad:** MT/s o MHz (DDR4-3200, DDR5-5600).
- **Latencia (CL):** retardo en ciclos; menor es mejor.
- **Dual channel:** usar **2 módulos iguales** en los slots correctos duplica el ancho de banda. Verificar en el manual qué ranuras usar (normalmente la 2 y la 4).
- **XMP/EXPO:** perfil que activa la velocidad real anunciada; por defecto la RAM corre a la velocidad base.
- **Límite de 32 bits:** un Windows de 32 bits usa como máximo ~4 GB.
- **RAM compartida con video:** en PCs con gráficos integrados, parte de la RAM se reserva para video.

### 6.5 Instalación correcta

1. Apagar y desenchufar.
2. Abrir las trabas del slot.
3. Alinear la **muesca** con la del slot.
4. Presionar parejo en ambos extremos hasta oír el **clic** de las trabas.
5. Verificar que quedó **al ras y asentada**.

### 6.6 Síntomas de RAM defectuosa o mal asentada

- No enciende / no da video, con pitidos.
- Pantallazos azules (BSOD) con errores variados (`MEMORY_MANAGEMENT`, `PAGE_FAULT_IN_NONPAGED_AREA`).
- Reinicios aleatorios.
- Programas que se cierran solos o archivos corruptos.
- El sistema no ve toda la memoria instalada.

### 6.7 Diagnóstico de RAM

1. **Reasentar:** sacar y volver a poner los módulos.
2. **Limpiar contactos** con un borrador suave o alcohol isopropílico (sin dejar residuos).
3. **Probar un módulo a la vez** en un mismo slot.
4. **Probar el mismo módulo en otro slot** (distingue módulo defectuoso de slot defectuoso).
5. **Herramientas de prueba:**
   - **Windows Memory Diagnostic** (`mdsched.exe`): incluida en Windows.
   - **MemTest86 / MemTest86+**: se ejecuta desde pendrive, antes del sistema. Dejar al menos un pase completo, idealmente varios.
6. Cualquier error en MemTest = módulo a reemplazar.

### 6.8 Ver la RAM instalada

- **Windows:** Administrador de tareas → Rendimiento → Memoria (muestra tipo, velocidad, slots usados).
- **PowerShell:** `Get-CimInstance Win32_PhysicalMemory | Select Manufacturer, Capacity, Speed, PartNumber`
- **Linux:** `free -h` y `sudo dmidecode -t memory`

---

## 7. Discos y almacenamiento

### 7.1 Tipos

| Tipo | Cómo funciona | Velocidad aprox. | Características |
|---|---|---|---|
| **HDD** | Platos magnéticos giratorios y cabezal | 80-160 MB/s | Barato por GB, lento, sensible a golpes, hace ruido |
| **SSD SATA** | Memoria flash, interfaz SATA | ~500 MB/s | Rápido, sin partes móviles |
| **SSD NVMe (M.2)** | Memoria flash, interfaz PCIe | 1.500 a más de 7.000 MB/s | Muy rápido, pequeño |

### 7.2 Interfaces y conectores

- **SATA:** cable de datos (7 pines) + cable de alimentación aparte de la fuente. Usado por HDD y SSD de 2,5".
- **M.2:** ranura sobre la placa. Atención: **un M.2 puede ser SATA o NVMe**, tienen muescas distintas (B, M, B+M) y la placa puede no soportar ambos.
- **PCIe:** para NVMe en adaptador o placas de expansión.
- **USB:** discos externos (pueden ser HDD o SSD).
- **Factores de forma:** 3,5" (HDD de escritorio), 2,5" (notebooks, SSD), M.2 2280 (el más común).

### 7.3 Conceptos importantes

- **MBR vs GPT:** esquemas de particiones. MBR limita a 2 TB y 4 particiones primarias; GPT es lo moderno y necesario para UEFI.
- **Particionado y formato:** el sistema de archivos (NTFS, FAT32, exFAT, ext4).
- **Sectores defectuosos (bad sectors):** zonas que no se pueden leer/escribir.
- **S.M.A.R.T.:** sistema de autodiagnóstico del disco; informa temperatura, sectores reasignados, horas de uso, etc.
- **TBW:** terabytes que se pueden escribir en un SSD antes de agotarse.
- **TRIM:** optimización para SSD.
- **Desfragmentar:** útil en HDD, **no en SSD** (innecesario y gasta vida útil).
- **RAID:** combinar varios discos (ver 7.6).

### 7.4 Síntomas de falla

**En HDD**
- Ruidos (clics, golpeteos, chirridos): **apagar y respaldar ya**.
- Sistema muy lento, congelamientos.
- Archivos que no abren o desaparecen.
- Chequeo de disco al arrancar.
- No aparece en BIOS.

**En SSD**
- Falla súbita sin avisos previos (los SSD suelen morir de golpe).
- El sistema pasa a modo solo lectura.
- Desaparece de BIOS intermitentemente.

**En ambos**
- Errores de lectura, archivos corruptos, BSOD con `INACCESSIBLE_BOOT_DEVICE`, "No bootable device".

### 7.5 Diagnóstico

1. **Revisar si el disco aparece en BIOS/UEFI.** Si no aparece: revisar cables, conector, probar otro puerto o PC.
2. **Revisar el estado SMART:**
   - **CrystalDiskInfo** (Windows): muestra "Bueno", "Precaución" o "Malo".
   - Línea de comandos: `wmic diskdrive get status` (devuelve OK o Pred Fail) o en PowerShell `Get-PhysicalDisk | Select FriendlyName, HealthStatus`.
   - Linux: `sudo smartctl -a /dev/sda` (paquete `smartmontools`).
3. **Revisar errores del sistema de archivos:** `chkdsk C: /scan` (con `/f /r` más profundo, y lleva tiempo).
4. **Ver el Visor de eventos** por errores de disco (origen `disk` o `ntfs`).
5. **Probar el disco en otro equipo** o con otro cable.
6. **Fabricante:** herramientas de diagnóstico (SeaTools, WD Dashboard, Samsung Magician).

> **Regla de oro:** si un disco da señales de falla, **lo primero es respaldar los datos**, antes de seguir diagnosticando. Cada arranque y cada prueba puede empeorarlo.

### 7.6 RAID (nociones básicas)

| Nivel | Qué hace | Tolerancia a fallas | Uso típico |
|---|---|---|---|
| **RAID 0** | Reparte datos entre discos (rendimiento) | **Ninguna**; si falla uno, se pierde todo | Velocidad |
| **RAID 1** | Espejo (copia exacta) | Soporta falla de 1 disco | Protección simple |
| **RAID 5** | Reparte con paridad (mín. 3 discos) | Soporta falla de 1 disco | Servidores/NAS |
| **RAID 10** | Espejos + reparto (mín. 4 discos) | Soporta 1 falla por espejo | Rendimiento y protección |

**RAID no es backup.** Protege contra la falla de un disco, no contra borrados, virus o ransomware.

### 7.7 Backup: la regla 3-2-1

- **3** copias de los datos.
- **2** tipos de medios distintos.
- **1** copia fuera del sitio (nube, otro lugar).

---

## 8. Fuentes de alimentación

### 8.1 Qué hace y por qué importa

La **PSU** convierte 220 V de corriente alterna en tensiones continuas para los componentes. Una fuente defectuosa o de mala calidad es la causa más subestimada de fallas: puede producir desde reinicios hasta daño de otros componentes.

### 8.2 Tensiones y rieles

| Riel | Alimenta principalmente |
|---|---|
| **+12 V** | CPU, GPU, ventiladores, motores |
| **+5 V** | Discos SATA, USB, lógica |
| **+3,3 V** | RAM y circuitos de la placa |
| **+5 VSB (standby)** | Mantiene la placa alimentada cuando está apagada (permite encender con el botón) |

### 8.3 Conectores

| Conector | Destino |
|---|---|
| **24 pines (ATX)** | Placa madre (alimentación principal) |
| **EPS 4+4 pines (CPU)** | Procesador (cerca del socket). Olvidarlo = no enciende |
| **PCIe 6/8 pines (o 12VHPWR)** | Placas de video |
| **SATA** | Discos 2,5"/3,5", unidades ópticas |
| **Molex (4 pines)** | Dispositivos viejos, ventiladores |

### 8.4 Potencia y calidad

- **Potencia (W):** debe cubrir el consumo total con margen (aprox. 20-30%). Una PC de oficina puede andar con 400-500 W; una de gaming potente, 650 W o más.
- **Certificación 80 PLUS** (Bronze, Silver, Gold, Platinum, Titanium): indica **eficiencia**, no necesariamente calidad total.
- **Fuentes de baja calidad:** potencias "infladas", sin protecciones ni filtros, pueden dañar componentes.
- **Protecciones:** OVP, UVP, OCP, OPP, SCP (sobre y subtensión, sobrecorriente, sobrepotencia, cortocircuito).
- **Modular / semimodular / no modular:** si los cables se pueden desconectar.
- **Interruptor trasero (0/I):** verificar que esté en I. Parece obvio, y es una causa real de "no enciende".

### 8.5 Síntomas de fuente defectuosa

- No enciende, o no hay ninguna luz ni ventilador.
- Se enciende un instante y se apaga.
- Reinicios aleatorios, sobre todo con carga (juegos, renders).
- Apagados repentinos.
- Ruidos, olor a quemado, ventilador de la fuente parado.
- Pantallazos y errores variados e inexplicables.

### 8.6 Pruebas de fuente

**1. Prueba "paperclip" (clip) — solo para saber si arranca**
> Peligrosa si se hace mal. Hacerlo con la fuente **desconectada de la placa**, desenchufada mientras se prepara.

1. Desconectar la fuente de todos los componentes.
2. En el conector de 24 pines, unir el cable **verde (PS_ON)** con **cualquier negro (GND)** usando un clip o puente.
3. Enchufar la fuente y encenderla.
4. Si el ventilador gira, la fuente **arranca**. Eso **no** prueba que entregue tensiones correctas ni que aguante carga.

**2. Probador de fuentes (PSU tester)**
- Se enchufa al 24 pines y muestra tensiones y la señal Power Good. Rápido y seguro.

**3. Multímetro**
- Medir tensiones en los conectores con la fuente encendida; tolerancia habitual de ±5%.
  - 12 V: entre 11,4 y 12,6 V.
  - 5 V: entre 4,75 y 5,25 V.
  - 3,3 V: entre 3,14 y 3,46 V.

**4. Sustitución por una fuente conocida buena**
- Es la prueba **más confiable**: reemplazar temporalmente por otra que se sepa que funciona.

### 8.7 Notebooks: el cargador

- Verificar voltaje (V) y amperaje (A) del adaptador y que coincida con el original.
- Verificar el **LED del cargador** y del equipo.
- Probar con otro cargador compatible.
- Revisar el cable por cortes y el conector de carga por daños.
- En equipos con USB-C: el cargador debe soportar la potencia requerida (Power Delivery).

### 8.8 UPS y estabilizador

- **Estabilizador:** corrige variaciones de tensión.
- **UPS:** además tiene batería para sostener el equipo ante cortes, permitiendo apagarlo correctamente.
- Un corte de luz sin protección puede dañar fuente, disco y sistema de archivos.

---

## 9. Periféricos

### 9.1 Qué son

Dispositivos externos o auxiliares que se conectan al equipo: entrada (teclado, mouse, escáner), salida (monitor, impresora, parlantes) y almacenamiento externo.

### 9.2 Puertos y conectores

| Puerto | Uso | Notas |
|---|---|---|
| **USB-A** (2.0 / 3.x) | Teclado, mouse, pendrives | 2.0 suele ser negro, 3.x azul (no siempre) |
| **USB-C** | Datos, carga, video | Puede transportar DisplayPort/Thunderbolt según el equipo |
| **HDMI** | Video + audio | Común en monitores y TV |
| **DisplayPort** | Video + audio | Común en monitores de PC, altas frecuencias |
| **DVI** | Video digital (viejo) | Sin audio |
| **VGA (D-Sub)** | Video analógico (viejo) | Azul, 15 pines |
| **RJ-45** | Red cableada | |
| **Audio 3,5 mm** | Parlantes, auriculares, micrófono | Colores: verde (salida), rosa (micrófono), azul (entrada) |
| **PS/2** | Teclado/mouse viejos | Verde mouse, violeta teclado |

### 9.3 Diagnóstico por periférico

#### Teclado y mouse
- Probar en **otro puerto USB** y en **otro equipo**.
- Revisar pilas o carga y el receptor/Bluetooth si es inalámbrico.
- Si tecla/mouse no responde en BIOS pero sí en Windows (o al revés), pensar en **drivers** o **USB legacy** desactivado en BIOS.
- Líquido derramado: apagar, secar, limpiar con alcohol isopropílico.

#### Monitor
- Verificar que esté **encendido** y en la **entrada correcta** (HDMI 1, DP, VGA…).
- Cable de **alimentación y de video** bien conectados; probar otro cable.
- Probar otro monitor, o este monitor en otro equipo.
- Sin imagen pero con luz de standby: puede ser que no reciba señal.
- Imagen parpadeante o líneas: cable, resolución/frecuencia no soportada o panel dañado.
- **Resolución y frecuencia:** si se configuró una no soportada, queda "fuera de rango"; entrar a modo seguro o con otro monitor.

#### Impresoras
- Estado: encendida, sin errores, con papel y tinta/tóner.
- Cola de impresión trabada: reiniciar el servicio **Cola de impresión (Spooler)** y vaciar la cola.
- Verificar el **puerto/IP** configurado y que haya conexión de red/USB.
- Driver correcto.
- Imprimir una **página de prueba** desde la propia impresora para separar fallas de equipo vs. de PC.

#### Dispositivos USB (pendrive, discos externos, webcams)
- Probar otro puerto (trasero directo a la placa en escritorio, mejor que frontal o hub).
- Administrador de dispositivos: ver si aparece con error (triángulo amarillo).
- Discos externos de alto consumo: pueden requerir alimentación externa.
- Configuración de **suspensión selectiva USB** (ahorro de energía) que apaga puertos.

#### Audio
- Verificar dispositivo de salida seleccionado, volumen, mute.
- Conectar en el jack correcto (verde para parlantes).
- Drivers de audio.

### 9.4 Administrador de dispositivos

Herramienta clave en Windows (`devmgmt.msc`):
- **Triángulo amarillo:** problema de driver o dispositivo.
- **Flecha hacia abajo:** deshabilitado.
- Opciones: actualizar controlador, revertir, deshabilitar, desinstalar y reiniciar para que se redetecte.

---

## 10. Diagnóstico por descarte

### 10.1 La idea

**Diagnóstico por descarte** (o aislamiento de fallas) consiste en **reducir el sistema a lo mínimo** e ir agregando o intercambiando componentes **de a uno**, para identificar cuál causa la falla. Funciona porque convierte un problema difuso ("no anda") en una pregunta concreta ("¿es la RAM o la placa?").

### 10.2 Principios

1. **Un solo cambio por vez.** Si cambiás dos cosas y se arregla, no sabés cuál era.
2. **Ir de lo simple y barato a lo complejo y caro** (cables y conexiones antes que placas).
3. **Usar componentes conocidos buenos** (known-good) como referencia.
4. **Observar y anotar** cada resultado.
5. **Empezar por lo que cambió** recientemente (corte de luz, golpe, instalación de algo).
6. **No asumir**: verificar. "Seguro es la fuente" sin probar lleva a gastar de más.
7. **Dividir y conquistar**: partir el sistema en mitades (¿llega energía? ¿llega al POST? ¿llega al sistema?).

### 10.3 Método paso a paso

```
1. Definir el síntoma con precisión
2. Recolectar información (qué pasó, qué cambió)
3. Revisar lo obvio (cables, tomacorriente, interruptores, luces)
4. Formular una hipótesis (la causa más probable)
5. Probar la hipótesis con UN cambio
6. Evaluar el resultado
   ├─ Se resolvió → verificar y documentar
   └─ No se resolvió → deshacer el cambio, nueva hipótesis, volver al paso 5
7. Documentar solución y confirmar con el usuario
```

### 10.4 Configuración mínima de arranque (barebone / bench test)

Para llevar la PC a su mínima expresión y probar:

**Conectado:**
- Placa madre (preferentemente fuera del gabinete, sobre su caja de cartón, para descartar cortocircuito con el chasis).
- Fuente (24 pines + EPS CPU).
- CPU con cooler.
- **1 módulo de RAM** en el slot recomendado.
- Monitor (a la placa de video si hay dedicada; a la placa madre si se usa iGPU).
- Teclado.

**Desconectado:**
- Discos, placas de expansión (salvo la de video si no hay iGPU), unidad óptica, lectores de tarjeta, USB frontales, ventiladores extra, cables del frente del gabinete.

A partir de ahí, **agregar de a un componente** hasta que reaparezca la falla.

Para encender fuera del gabinete: tocar con un destornillador (con cuidado) los dos pines **PWR_SW** de la placa, o usar el botón del gabinete conectado.

### 10.5 Qué tipo de falla tengo (clasificación rápida)

| Pregunta | Si la respuesta es sí… |
|---|---|
| ¿Falla siempre, con cualquier uso? | Probablemente **hardware** defectuoso o mal conectado |
| ¿Falla solo bajo carga o con el tiempo? | Térmica, fuente o RAM |
| ¿Falla de manera aleatoria? | RAM, fuente, disco, sobrecalentamiento |
| ¿Falla solo con cierto programa? | **Software / driver** |
| ¿Empezó tras una actualización o instalación? | **Software**: revertir |
| ¿Empezó tras un golpe, líquido o corte de luz? | **Hardware**: revisar daño físico, fuente |

### 10.6 Sobrecalentamiento

- **Síntomas:** ventilador muy ruidoso, equipo caliente, lentitud, apagados súbitos, pantallazos.
- **Causas:** polvo acumulado, pasta térmica seca, ventilador trabado, mala ventilación, cooler mal montado.
- **Qué hacer:** limpiar con aire comprimido, cambiar pasta térmica, verificar ventiladores, mejorar el flujo de aire, **monitorear temperaturas** (HWMonitor, HWiNFO, Core Temp). Referencia general: una CPU en reposo ronda 30-50 °C y bajo carga debería quedar por debajo de ~85 °C.

### 10.6.1 Herramientas de monitoreo y prueba de estrés

- **HWiNFO / HWMonitor / Core Temp:** temperaturas, voltajes, frecuencias.
- **Prime95, OCCT, Cinebench:** estrés de CPU/fuente.
- **FurMark:** estrés de GPU.
- **MemTest86:** RAM.
- **CrystalDiskInfo / CrystalDiskMark:** estado y velocidad de discos.

> Probar estrés en equipos con refrigeración dudosa puede apagarlos o dañarlos. Monitorear siempre.

### 10.7 Errores comunes al diagnosticar

- Cambiar varias piezas a la vez.
- Dar por hecho que la causa es la pieza más cara.
- No probar el cable o el tomacorriente.
- No anotar lo hecho y repetir pruebas.
- Olvidar conectar el **EPS de CPU** o el cable del monitor a la placa de video.
- Usar la salida de video de la placa madre teniendo una placa de video dedicada.
- Diagnosticar con el equipo ya "intervenido" por otra persona sin saberlo.
- Tocar la BIOS sin guardar el estado original.

---

## 11. Checklist: "no enciende"

**Síntoma:** al presionar el botón de encendido no pasa nada (sin luces, sin ventiladores, sin pitidos).

> Esto **no** incluye el caso en que enciende y no da imagen (eso va en la sección 12).

### 11.1 PC de escritorio

**Nivel 0: Preguntas al usuario**
- [ ] ¿Funcionaba antes? ¿Cuándo dejó de hacerlo?
- [ ] ¿Hubo corte de luz, tormenta, golpe, mudanza, derrame, limpieza o cambio de piezas?
- [ ] ¿Se ve alguna luz o se escucha algo al presionar el botón?
- [ ] ¿Hay olor a quemado?

> **Si hay olor a quemado, humo o chispas: desenchufar y no volver a encender hasta revisar.**

**Nivel 1: Energía externa**
- [ ] El cable de alimentación está bien conectado en ambos extremos.
- [ ] Probar otro **tomacorriente** (con otro aparato que se sepa que anda).
- [ ] Si hay **estabilizador, zapatilla o UPS**: está encendido y funcionando; probar conectando directo a la pared.
- [ ] Probar otro **cable de alimentación** (tipo "tetera").
- [ ] **Interruptor trasero de la fuente** en posición **I** (encendido).
- [ ] Selector de voltaje (115/230 V) en posición correcta, si lo tiene.

**Nivel 2: Gabinete y botón**
- [ ] El cable del botón **Power** está en el header correcto (PWR_SW) de la placa.
- [ ] Probar encender **cortocircuitando los pines PWR_SW** de la placa con un destornillador (descarta botón o cable del gabinete).
- [ ] Revisar que ningún cable del frente del gabinete esté mal puesto.

**Nivel 3: Fuente de alimentación**
- [ ] ¿Hay LED en la placa madre? (indica que recibe +5VSB). Si **no hay LED**, sospechar de fuente o energía.
- [ ] Revisar que el **24 pines** y el **EPS (CPU)** estén firmemente conectados.
- [ ] Probar la fuente con **probador** o **multímetro**.
- [ ] Prueba del clip (solo para ver si arranca; ver 8.6).
- [ ] **Sustituir por una fuente conocida buena** (la prueba definitiva).

**Nivel 4: Descarga y reinicio de configuración**
- [ ] Desenchufar, mantener el botón de encendido 10-15 s para descargar energía residual.
- [ ] Sacar la **pila CMOS** unos minutos (o usar el jumper CLR_CMOS) para resetear la BIOS; colocarla de nuevo.

**Nivel 5: Configuración mínima**
- [ ] Armar la **configuración mínima** (sección 10.4): placa, fuente, CPU, 1 RAM.
- [ ] Desconectar discos, tarjetas, USB frontales, etc.
- [ ] Probar la placa **fuera del gabinete**, sobre cartón, por si hay cortocircuito con el chasis (separadores/tornillos de más).
- [ ] Agregar componentes de a uno.

**Nivel 6: Componentes principales**
- [ ] Revisar visualmente la placa: **capacitores hinchados**, marcas de quemado, piezas flojas.
- [ ] Reasentar la RAM; probar un módulo por vez.
- [ ] Revisar el CPU (patas dobladas en AMD antiguos/LGA) y el cooler.
- [ ] Probar con otra RAM, otra fuente.
- [ ] Si todo lo demás fue descartado: **placa madre** o **CPU**.

**Resultado:** anotar qué componente era y escalar/reemplazar.

### 11.2 Árbol de decisión (PC de escritorio)

```
¿Hay alguna luz/LED o ventilador al presionar el botón?
│
├─ NO, nada de nada
│    ├─ ¿Llega corriente? (otro tomacorriente, otro cable, interruptor de la fuente)
│    │     └─ Si no mejora → ¿LED standby en la placa?
│    │           ├─ NO → Fuente defectuosa (probar otra)
│    │           └─ SÍ → Botón/cable de power o placa madre
│    └─ Probar pines PWR_SW con destornillador
│          ├─ Enciende → botón o cable del gabinete
│          └─ No enciende → fuente o placa madre
│
└─ SÍ, enciende un instante y se apaga / reinicia en bucle
     ├─ ¿EPS de CPU conectado?
     ├─ Configuración mínima (1 RAM, sin discos, sin tarjetas)
     ├─ Cortocircuito con el gabinete (probar fuera)
     ├─ Probar otra fuente
     └─ RAM, CPU, placa
```

### 11.3 Notebook

**Nivel 0: Preguntas**
- [ ] ¿Funcionaba antes? ¿Cuándo dejó de hacerlo?
- [ ] ¿Se cayó, se mojó, se actualizó, se quedó sin batería?
- [ ] ¿Se enciende alguna luz?

**Nivel 1: Energía**
- [ ] Conectar el **cargador** y verificar que su **LED** esté encendido (si tiene).
- [ ] Verificar que el cargador sea el **correcto** (V y A) y esté bien enchufado en el equipo y en la pared.
- [ ] Probar otro tomacorriente y, si es posible, **otro cargador compatible**.
- [ ] Revisar el cable (cortes, dobleces) y el **conector de carga** (flojo, sucio, doblado).
- [ ] ¿Se enciende el LED de carga del equipo?

**Nivel 2: Reset de energía (descarga)**
- [ ] Desconectar el cargador.
- [ ] **Quitar la batería** si es extraíble.
- [ ] **Mantener el botón de encendido presionado 30 segundos**.
- [ ] Conectar solo el cargador (sin batería) e intentar encender.
- [ ] Si arranca sin batería: **batería defectuosa**.

**Nivel 3: Periféricos y accesorios**
- [ ] Desconectar USB, docks, pendrives, tarjetas SD, cables externos.
- [ ] Probar encender sin nada conectado.

**Nivel 4: Señales de vida**
- [ ] ¿Hay ventiladores, LEDs, sonidos de disco o pitidos?
- [ ] ¿Se ve algo **tenue** en pantalla con linterna (retroiluminación caída)?
- [ ] Conectar un **monitor externo** para descartar pantalla.

**Nivel 5: Interno (si corresponde y está autorizado)**
- [ ] Reasentar RAM y disco.
- [ ] Verificar conector de batería interna.
- [ ] Resetear la BIOS (pila CMOS).
- [ ] Revisar signos de líquido o corrosión.
- [ ] Si nada funciona: placa madre o circuito de carga. Escalar a servicio técnico.

### 11.4 Qué documentar

```text
Equipo: ______   Síntoma: No enciende
LED fuente/placa: [ ] Sí [ ] No      Ventiladores: [ ] Giran [ ] No
Tomacorriente/cable probados: ______
Fuente probada con: [ ] Tester [ ] Multímetro [ ] Sustitución
Config. mínima probada: [ ] Sí [ ] No      Resultado: ______
Componente defectuoso (si se identificó): ______
```

---

## 12. Checklist: "no da video"

**Síntoma:** el equipo **enciende** (luces, ventiladores, a veces pitidos) pero **la pantalla queda negra** o dice "sin señal".

### 12.1 Primero: ¿es el equipo o es la pantalla?

- [ ] ¿El equipo realmente arrancó? (ventiladores, LEDs, sonido de arranque, actividad del disco).
- [ ] ¿La pantalla está **encendida** (LED del monitor)?
- [ ] ¿El monitor está en la **entrada correcta** (HDMI 1/2, DP, VGA)? Probar con el menú del monitor.
- [ ] ¿Cambia el LED del monitor entre ámbar (sin señal) y blanco/verde (con señal)?

### 12.2 PC de escritorio

**Nivel 1: Cables y monitor**
- [ ] Cable de video bien conectado **en ambos extremos**.
- [ ] Monitor encendido y con alimentación.
- [ ] Probar **otro cable** de video.
- [ ] Probar **otro monitor** (o el mismo en otra PC).
- [ ] Probar **otra salida de video** (HDMI en vez de DisplayPort, etc.).
- [ ] Si se usa adaptador (HDMI-VGA, DP-HDMI), probar sin él.

**Nivel 2: ¿Conectado al lugar correcto?**
- [ ] Si la PC tiene **placa de video dedicada**: el monitor va **en la placa de video**, no en los puertos de la placa madre.
- [ ] Si **no hay** placa dedicada: va en la placa madre (y el CPU debe tener iGPU).
- [ ] Si hay placa dedicada y no da imagen, probar **temporalmente** la salida de la placa madre (si el CPU lo soporta) para ver si es la GPU.

**Nivel 3: Diagnóstico por pitidos y LEDs**
- [ ] Escuchar **pitidos** (speaker): contar y consultar el manual.
- [ ] Ver **LEDs de depuración** de la placa: **CPU / DRAM / VGA / BOOT**.
- [ ] Si hay display de códigos, anotar el código.

**Nivel 4: RAM (primera sospechosa)**
- [ ] Apagar, desenchufar y **reasentar la RAM** (clic en ambas trabas).
- [ ] Probar **un solo módulo** en el slot indicado por el manual.
- [ ] Probar cada módulo **por separado** y en distintos slots.
- [ ] Limpiar contactos.

**Nivel 5: Placa de video**
- [ ] Reasentar la GPU en el slot PCIe (y asegurar que la traba quedó cerrada).
- [ ] Verificar la **alimentación auxiliar** (6/8 pines / 12VHPWR) bien conectada.
- [ ] Verificar que el soporte/bracket no esté forzando.
- [ ] Probar con **otra placa de video** o con la iGPU.
- [ ] Revisar que el ventilador de la GPU gire y no haya olor/marcas de quemado.

**Nivel 6: Reset y BIOS**
- [ ] **Resetear la BIOS** (pila CMOS / jumper CLR_CMOS). Una configuración rara (overclock, XMP inestable, iGPU deshabilitada, "primary display" mal elegido) puede dejar sin imagen.
- [ ] Si se hizo un **overclock** o se activó XMP/EXPO: volver a valores por defecto.
- [ ] Si se actualizó la BIOS recientemente y falló: puede requerir recuperación (BIOS Flashback).

**Nivel 7: Configuración mínima**
- [ ] Armar la **configuración mínima** (10.4): CPU, 1 RAM, monitor (en la salida correcta), teclado.
- [ ] Desconectar discos, tarjetas de expansión y periféricos.

**Nivel 8: CPU y placa**
- [ ] Revisar socket y CPU (patas torcidas, pasta térmica derramada en el socket).
- [ ] Verificar el **EPS de CPU**.
- [ ] Verificar la compatibilidad **CPU-placa**: algunas placas requieren **actualizar la BIOS** para soportar CPU nuevos.
- [ ] Probar con otra placa/CPU si es posible.

### 12.3 Árbol de decisión (PC de escritorio)

```
Enciende pero la pantalla está negra / "sin señal"
│
├─ ¿El monitor funciona con otro equipo / otro cable?
│     ├─ NO → Monitor o cable defectuoso
│     └─ SÍ → Seguir
│
├─ ¿El cable está en la salida correcta (GPU dedicada vs placa madre)?
│     └─ NO → Pasarlo y probar
│
├─ ¿LEDs de depuración / pitidos?
│     ├─ DRAM / pitidos de memoria → reasentar y probar RAM de a una
│     ├─ VGA → reasentar GPU, alimentación auxiliar; probar otra GPU o iGPU
│     ├─ CPU → EPS, CPU, compatibilidad/BIOS
│     └─ Sin pistas → Reset CMOS + configuración mínima
│
└─ Con configuración mínima funciona?
      ├─ SÍ → agregar componentes de a uno hasta encontrar el culpable
      └─ NO → RAM → GPU → CPU → placa madre
```

### 12.4 Notebook

**Nivel 1: Distinguir pantalla de equipo**
- [ ] ¿El equipo enciende (LEDs, ventiladores, sonido de arranque, luz del disco)?
- [ ] Mirar la pantalla con una **linterna** en ángulo: si se ve la imagen muy tenue, falla la **retroiluminación**.
- [ ] Conectar un **monitor externo** (HDMI/USB-C). Probar las teclas de cambio de pantalla (Fn + tecla de monitor, o Win + P).
  - **Se ve en el externo:** falla el panel, el cable flex o la retroiluminación del notebook.
  - **No se ve en ninguno:** falla de equipo (RAM, placa, GPU).

**Nivel 2: Reset de energía**
- [ ] Desconectar cargador, quitar batería (si se puede) y mantener presionado el botón de encendido 30 s.
- [ ] Conectar solo el cargador y encender.

**Nivel 3: RAM**
- [ ] Reasentar la RAM (apagado, desenchufado, sin batería).
- [ ] Probar un solo módulo, y luego el otro, en cada slot.
- [ ] Limpiar contactos.
- [ ] En equipos con RAM soldada, no hay acceso (escalar).

**Nivel 4: Periféricos**
- [ ] Desconectar todo: USB, dock, tarjetas SD.

**Nivel 5: Reset de BIOS**
- [ ] Sacar la pila CMOS, o usar el procedimiento de reset del fabricante (algunos modelos: combinación de teclas).

**Nivel 6: Pantalla/cable flex**
- [ ] Mover la tapa: si la imagen aparece y desaparece, es el **cable flex** o las bisagras.
- [ ] Presionar suavemente zonas cercanas a las bisagras.
- [ ] Si el monitor externo anda y el panel no: reemplazo de pantalla o cable.

**Nivel 7: Escalar**
- [ ] Placa madre, GPU (en modelos con GPU dedicada soldada), BIOS corrupta: servicio técnico.

### 12.5 Qué documentar

```text
Equipo: ______   Síntoma: Sin video
Enciende (ventiladores/LED): [ ] Sí  [ ] No
Pitidos: ______   LEDs de depuración (CPU/DRAM/VGA/BOOT): ______
Monitor probado en otro equipo: [ ] Sí [ ] No   Cable cambiado: [ ] Sí [ ] No
Salida de video usada: [ ] Placa madre [ ] GPU dedicada
Pruebas de RAM: ______   Reset CMOS: [ ] Sí [ ] No
Config. mínima: [ ] Sí [ ] No   Resultado: ______
Causa identificada: ______
```

---

## 13. Inventario de hardware de tu PC

### 13.1 Para qué sirve el inventario

Un **inventario de hardware** es un registro de qué componentes tiene un equipo. Sirve para:

- Diagnosticar y pedir repuestos compatibles.
- Planificar actualizaciones (¿cuánta RAM máxima admite?).
- Controlar garantías y vida útil.
- Gestión de activos en una empresa (quién tiene qué equipo).
- Saber qué tenías antes de que fallara algo.

### 13.2 Qué datos reunir

| Categoría | Datos |
|---|---|
| **Equipo** | Fabricante, modelo, número de serie, nombre del equipo, fecha de compra, garantía |
| **Placa madre** | Fabricante, modelo, versión, chipset |
| **BIOS/UEFI** | Fabricante, versión, fecha, modo (UEFI/Legacy), Secure Boot, TPM |
| **CPU** | Modelo, núcleos, hilos, frecuencia, socket, iGPU |
| **RAM** | Capacidad total, cantidad de módulos, tipo (DDR4/5), velocidad, slots usados/libres, máximo soportado |
| **Almacenamiento** | Modelo, tipo (HDD/SSD/NVMe), capacidad, interfaz, estado SMART, esquema (GPT/MBR) |
| **GPU** | Modelo, VRAM, driver, si es integrada o dedicada |
| **Fuente** | Marca, modelo, potencia, certificación |
| **Red** | Placa Ethernet, Wi-Fi, direcciones MAC, IP |
| **Pantalla / periféricos** | Monitor (modelo, resolución, conexión), teclado, mouse, impresora |
| **Software base** | Sistema operativo, versión/compilación |

### 13.3 Cómo obtenerlo en Windows

**Herramientas gráficas**
- **Información del sistema:** `Win + R` → `msinfo32`. Muestra casi todo (placa, BIOS, CPU, RAM, modo de BIOS, Secure Boot).
- **Administrador de tareas** (`Ctrl + Shift + Esc`) → **Rendimiento:** CPU, memoria (tipo, velocidad, slots), discos, GPU, red.
- **Administrador de dispositivos:** `devmgmt.msc`.
- **Administración de discos:** `diskmgmt.msc` (particiones, GPT/MBR).
- **DxDiag:** `dxdiag` (video, DirectX).
- **Configuración → Sistema → Acerca de.**

**Herramientas de terceros (más detalle)**
- **CPU-Z:** CPU, placa, RAM (módulos, timings).
- **GPU-Z:** placa de video.
- **HWiNFO:** inventario y sensores completos.
- **CrystalDiskInfo:** discos y SMART.
- **Speccy** (descontinuado, aún usable) o **HWiNFO**.

**PowerShell**

```powershell
# Equipo y sistema
Get-CimInstance Win32_ComputerSystem | Select Manufacturer, Model, TotalPhysicalMemory
Get-CimInstance Win32_OperatingSystem | Select Caption, Version, BuildNumber, OSArchitecture

# Placa madre y BIOS
Get-CimInstance Win32_BaseBoard | Select Manufacturer, Product, SerialNumber
Get-CimInstance Win32_BIOS | Select Manufacturer, SMBIOSBIOSVersion, ReleaseDate, SerialNumber

# CPU
Get-CimInstance Win32_Processor | Select Name, NumberOfCores, NumberOfLogicalProcessors, MaxClockSpeed

# RAM (módulo por módulo)
Get-CimInstance Win32_PhysicalMemory | Select BankLabel, Manufacturer, PartNumber, @{n='GB';e={$_.Capacity/1GB}}, Speed

# Discos
Get-PhysicalDisk | Select FriendlyName, MediaType, @{n='GB';e={[math]::Round($_.Size/1GB)}}, HealthStatus
Get-Disk | Select Number, FriendlyName, PartitionStyle

# GPU
Get-CimInstance Win32_VideoController | Select Name, DriverVersion, AdapterRAM

# Red
Get-NetAdapter | Select Name, InterfaceDescription, MacAddress, LinkSpeed, Status

# Estado de Secure Boot y TPM
Confirm-SecureBootUEFI
Get-Tpm
```

> Nota: `AdapterRAM` puede mostrar un valor erróneo en GPUs con más de 4 GB; confirmar con Administrador de tareas o GPU-Z.

**Línea de comandos clásica**
```cmd
systeminfo
wmic cpu get name
wmic memorychip get capacity,speed,manufacturer
wmic diskdrive get model,size,status
```
(`wmic` está en desuso en versiones recientes de Windows; preferir PowerShell.)

### 13.4 Script: inventario automático a archivo

Guardar como `inventario.ps1` y ejecutar en PowerShell (idealmente como administrador):

```powershell
$salida = "$env:USERPROFILE\Desktop\inventario_$($env:COMPUTERNAME).txt"

function Seccion($titulo) { "`n===== $titulo =====" }

& {
    Seccion "FECHA"
    Get-Date

    Seccion "EQUIPO"
    Get-CimInstance Win32_ComputerSystem | Format-List Manufacturer, Model, Name, TotalPhysicalMemory

    Seccion "SISTEMA OPERATIVO"
    Get-CimInstance Win32_OperatingSystem | Format-List Caption, Version, BuildNumber, OSArchitecture

    Seccion "PLACA MADRE"
    Get-CimInstance Win32_BaseBoard | Format-List Manufacturer, Product, SerialNumber

    Seccion "BIOS"
    Get-CimInstance Win32_BIOS | Format-List Manufacturer, SMBIOSBIOSVersion, ReleaseDate, SerialNumber

    Seccion "CPU"
    Get-CimInstance Win32_Processor | Format-List Name, NumberOfCores, NumberOfLogicalProcessors, MaxClockSpeed, SocketDesignation

    Seccion "RAM"
    Get-CimInstance Win32_PhysicalMemory |
        Format-Table BankLabel, Manufacturer, PartNumber, @{n='GB';e={$_.Capacity/1GB}}, Speed -AutoSize

    Seccion "DISCOS"
    Get-PhysicalDisk | Format-Table FriendlyName, MediaType, @{n='GB';e={[math]::Round($_.Size/1GB)}}, HealthStatus -AutoSize

    Seccion "PARTICIONES"
    Get-Disk | Format-Table Number, FriendlyName, PartitionStyle, @{n='GB';e={[math]::Round($_.Size/1GB)}} -AutoSize

    Seccion "GPU"
    Get-CimInstance Win32_VideoController | Format-List Name, DriverVersion

    Seccion "RED"
    Get-NetAdapter | Format-Table Name, InterfaceDescription, MacAddress, LinkSpeed, Status -AutoSize
} | Out-File -FilePath $salida -Encoding UTF8

Write-Host "Inventario guardado en: $salida"
```

Si PowerShell bloquea la ejecución de scripts: `Set-ExecutionPolicy -Scope Process -ExecutionPolicy Bypass` (solo vale para esa ventana).

### 13.5 Cómo obtenerlo en Linux

```bash
# Resumen general
hostnamectl
sudo dmidecode -t system        # fabricante, modelo, serie
sudo dmidecode -t baseboard     # placa madre
sudo dmidecode -t bios          # BIOS

# CPU
lscpu

# RAM
free -h
sudo dmidecode -t memory        # módulos, velocidad, slots

# Discos
lsblk -o NAME,SIZE,TYPE,MODEL,ROTA,MOUNTPOINT
sudo smartctl -a /dev/sda       # SMART (paquete smartmontools)

# GPU y PCI
lspci | grep -iE "vga|3d"
lspci -k                        # con drivers en uso

# USB
lsusb

# Red
ip -br a
ip link

# Todo junto, formato legible
sudo lshw -short
```

### 13.6 Plantilla de inventario (completar con tus datos)

**Datos del equipo**

| Campo | Valor |
|---|---|
| Nombre del equipo | |
| Fabricante / Modelo | |
| N.º de serie | |
| Tipo | [ ] Escritorio  [ ] Notebook |
| Fecha de compra / garantía | |
| Sistema operativo y versión | |
| Usuario principal | |

**Componentes**

| Componente | Modelo / detalle | Capacidad / velocidad | Observaciones |
|---|---|---|---|
| Placa madre | | | |
| BIOS/UEFI (versión y fecha) | | | Modo UEFI/Legacy: |
| CPU | | _ núcleos / _ hilos / _ GHz | Socket: |
| RAM módulo 1 | | _ GB, DDR_, _ MT/s | Slot: |
| RAM módulo 2 | | | Slot: |
| RAM: slots totales / libres / máximo | | | |
| Disco 1 | | _ GB, tipo: | SMART: |
| Disco 2 | | | |
| GPU | | VRAM: | Integrada / Dedicada |
| Fuente | | _ W, 80 PLUS: | (solo escritorio) |
| Gabinete / refrigeración | | | |
| Red (Ethernet / Wi-Fi) | | MAC: | |
| Monitor | | Resolución: | Conexión: |
| Periféricos | | | |

**Estado y notas**

| Ítem | Estado |
|---|---|
| Temperaturas en reposo / carga | |
| Estado SMART de discos | |
| Último backup | |
| Posibles mejoras (RAM, SSD, etc.) | |
| Fallas conocidas | |

### 13.7 Consejos para el inventario

1. **Hacelo con el equipo andando**, no cuando ya falló: es cuando más sirve tenerlo.
2. **Sacá fotos** de las etiquetas (placa, fuente, número de serie) y del interior.
3. **Guardalo fuera del equipo** (nube, otro dispositivo): de nada sirve si está en el disco que falló.
4. **Actualizalo** cuando cambies o agregues piezas.
5. En una empresa, se gestiona con herramientas de inventario (GLPI, Snipe-IT, Lansweeper, Microsoft Intune) para no hacerlo a mano.
6. **No incluyas contraseñas ni claves** en el inventario.

---

## 14. Glosario rápido

| Término | Significado |
|---|---|
| **N1/N2/N3** | Niveles de soporte técnico |
| **NOC** | Centro de operaciones de red (monitoreo proactivo) |
| **Ticket** | Registro de un incidente o solicitud |
| **SLA** | Acuerdo de nivel de servicio |
| **OLA** | Acuerdo de nivel operativo (entre equipos internos) |
| **KB** | Knowledge Base, base de conocimiento |
| **FCR** | Resolución en el primer contacto |
| **MTTR** | Tiempo medio de reparación/resolución |
| **ITIL** | Marco de buenas prácticas de gestión de servicios TI |
| **BIOS / UEFI** | Firmware de arranque de la placa |
| **POST** | Autoprueba al encender |
| **CMOS** | Memoria de configuración de la BIOS, mantenida por pila |
| **CR2032** | Pila de botón de la placa madre |
| **PSU** | Fuente de alimentación |
| **ESD** | Descarga electrostática |
| **DIMM / SO-DIMM** | Formatos de RAM (escritorio / notebook) |
| **XMP / EXPO** | Perfiles de overclock automático de RAM (Intel / AMD) |
| **HDD / SSD / NVMe** | Tipos de almacenamiento |
| **SMART** | Autodiagnóstico de discos |
| **MBR / GPT** | Esquemas de particiones |
| **RAID** | Agrupamiento de discos |
| **iGPU** | Gráficos integrados en la CPU |
| **PCIe** | Bus de expansión (GPU, NVMe, etc.) |
| **EPS** | Conector de alimentación de CPU |
| **Thermal throttling** | La CPU baja velocidad por calor |
| **BSOD** | Pantalla azul de Windows |
| **Known-good** | Componente que se sabe que funciona, usado para probar |
| **Barebone / bench test** | Armado mínimo para pruebas |

---

## 15. Preguntas típicas de entrevista

1. **¿Qué diferencia hay entre N1, N2 y N3?** Alcance y complejidad: N1 resuelve lo conocido con procedimientos; N2 diagnostica en profundidad; N3 resuelve causa raíz e infraestructura.
2. **¿Qué datos pedirías antes de escalar un ticket?** Quién, qué, desde cuándo, a cuántos afecta, qué se probó y con qué resultado, datos del equipo.
3. **¿Cómo priorizás?** Por impacto y urgencia, no por quién insiste más.
4. **¿Qué es un SLA y qué pasa si está por vencerse?** Compromiso de tiempos; se prioriza, se avisa al supervisor y se comunica al usuario.
5. **¿Diferencia entre incidente y problema?** Incidente es la interrupción; problema es la causa raíz de uno o varios incidentes.
6. **Un usuario dice que su PC no enciende. ¿Qué hacés?** Preguntar qué pasó, revisar energía (tomacorriente, cable, interruptor de la fuente), probar el botón, descartar fuente con tester/sustitución, configuración mínima, reasentar RAM.
7. **Enciende pero no hay imagen. ¿Qué revisás?** Monitor y cable en otro equipo, salida de video correcta (GPU vs placa), LEDs/pitidos, reasentar RAM, reasentar GPU, reset CMOS.
8. **¿Cómo sabés si un disco está fallando?** Síntomas, SMART, errores del visor de eventos, chkdsk; y respaldar antes de seguir.
9. **¿Qué es el POST?** Autoprueba del hardware al encender; los fallos se informan con pitidos, LEDs o mensajes.
10. **¿Cómo probarías una fuente?** Probador, multímetro, sustitución por una buena (la más confiable). El clip solo dice si arranca.
11. **¿Qué es diagnóstico por descarte?** Reducir a lo mínimo y agregar/cambiar de a un componente.
12. **¿Qué harías con un usuario enojado?** Escuchar, empatizar, no tomarlo personal, explicar el siguiente paso con tiempos realistas.
13. **¿Qué hacés si un caso te supera?** Documentar lo hecho y escalar con información completa, sin dejar al usuario sin respuesta.

---

## 16. Ejercicios de práctica

### Ejercicio 1: Escribir un ticket
Una usuaria de Contabilidad llama: "No puedo imprimir desde hace una hora". Redactá el ticket completo con la plantilla de la sección 2.5 (categoría, impacto, urgencia, prioridad, preguntas hechas y primeros pasos).

### Ejercicio 2: Priorizar
Ordená estos casos por prioridad y justificá con impacto y urgencia:
- A. Se cayó el servidor de archivos para toda la empresa.
- B. Un empleado pide instalar un programa de diseño.
- C. La notebook de una gerente no enciende y presenta en 1 hora.
- D. Falla el Wi-Fi en una sala de reuniones vacía.

### Ejercicio 3: Calcular el SLA
Un ticket P2 (respuesta 30 min, resolución 8 h hábiles) se abre a las 16:00 un viernes. El horario hábil es de 9 a 18. ¿Cuándo vence la resolución? ¿Qué pasa si el ticket pasa 2 h en estado "Pendiente de usuario"?

### Ejercicio 4: Armar el inventario
Ejecutá el script de la sección 13.4 en tu PC, completá la plantilla de 13.6 y respondé: ¿cuántos slots de RAM tenés libres?, ¿qué estado SMART tienen tus discos?, ¿tu PC cumple los requisitos de Windows 11 (UEFI, Secure Boot, TPM 2.0)?

### Ejercicio 5: Entrar a la BIOS/UEFI
Entrá a la BIOS/UEFI de tu equipo (sin cambiar nada) y anotá: versión y fecha, orden de arranque, estado de Secure Boot, virtualización, y si hay un perfil XMP/EXPO disponible.

### Ejercicio 6: Árbol de diagnóstico
Dibujá (a mano o en un diagrama) tu propio árbol de decisión para "no da video" en una notebook.

### Ejercicio 7: Simulación (si tenés equipo viejo para practicar)
Abrí un equipo viejo, identificá cada componente de la sección 4, sacá y reasentá la RAM, desconectá y reconectá un disco, y armá la configuración mínima. Documentá cada paso como si fuera un ticket.

### Ejercicio 8: Caso integrador
> "La PC de recepción enciende, los ventiladores giran, pero el monitor dice 'Sin señal'. Ayer hubo una tormenta y cortaron la luz."

Escribí: qué preguntas hacés, qué hipótesis formulás (ordenadas por probabilidad), qué pruebas hacés y en qué orden, qué documentás en el ticket y cuándo escalarías.

---

## Resumen final

- **Roles:** N1 resuelve lo conocido, N2 diagnostica, N3 va a la causa raíz; el NOC vigila la infraestructura de forma proactiva.
- **Tickets:** registrar → categorizar → priorizar (impacto × urgencia) → diagnosticar → resolver o escalar → verificar con el usuario → cerrar → documentar.
- **SLA:** compromiso de tiempos de respuesta y resolución; el reloj se puede pausar según el estado.
- **Hardware:** cada componente tiene síntomas típicos; conocer el mapa completo permite sospechar bien.
- **POST y BIOS/UEFI:** las primeras pistas están en pitidos, LEDs y mensajes antes de que cargue el sistema.
- **Método:** un cambio por vez, de lo simple a lo complejo, con configuración mínima y piezas conocidas buenas.
- **Siempre:** respaldar antes de tocar discos fallando, protegerse de la electricidad estática y documentar todo.
