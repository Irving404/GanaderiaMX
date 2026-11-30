# Reglas de Negocio — Ecommerce Ganadería (MX)

> **Documento rector del alcance.** Nada se diseña ni se desarrolla si no está respaldado por una regla de este documento. Para agregar funcionalidad, primero se agrega o modifica una regla (ver §10 Control de cambios).

| Campo | Valor |
|---|---|
| Versión | 0.2 |
| Fecha | 2026-11-29 |
| Fase vigente | **Fase 1 — Perfiles, publicación y catálogo** |
| Dueño del documento | Administrador de la plataforma |
| Estado | En revisión |

---

## 1. Propósito

Ofrecer a ganaderos de México un canal **seguro y verificable** para comprar y vender ganado, reduciendo fraudes de publicaciones en redes sociales. La seguridad se basa en: identidad verificada del vendedor, datos oficiales del ejemplar y trazabilidad de cada operación.

## 2. Límites de la Fase 1 (lo que SÍ incluye)

1. Registro, inicio de sesión, recuperación de cuenta y verificación de correo y celular.
2. Perfiles distintos: Visitante, Comprador, Ganadería (vende y compra) y Administrador.
3. Alta y verificación de Ganaderías por el Administrador (una por usuario).
4. Publicación de ejemplares de varias especies (individual o lote) con multimedia.
5. Catálogo con búsqueda y filtros; perfil público de cada Ganadería.
6. Solicitud de interés del Comprador/Ganadería al vendedor dentro de la plataforma.
7. Comisión por venta: configuración por el Admin, visible al vendedor y registro del cargo al cerrar una venta.
8. Panel de Administración: usuarios, ganaderías, publicaciones, reportes, comisiones, catálogos y bitácora.
9. Diseño responsivo (móvil, tablet, escritorio).

## 3. Fuera de alcance en Fase 1 (lo que NO incluye)

| Funcionalidad | Fase prevista |
|---|---|
| Pagos en línea (pasarela) | Fase 2 |
| Registro de datos de depósito/transferencia del vendedor | Fase 2 |
| Generación de recibo / comprobante de compra | Fase 2 |
| Cobro automático de la comisión | Fase 2 |
| Facturación CFDI | Fase 3 |
| Logística / transporte del ganado | Sin definir |
| Subastas, ofertas o contraofertas | Sin definir |
| Chat en tiempo real | Sin definir |
| Calificaciones y reseñas | Fase 2 |
| App móvil nativa | Sin definir (la web es responsiva) |

> En los prototipos estas funciones **no aparecen**, salvo como espacio reservado marcado "Próximamente" cuando ayude a validar la navegación.

---

## 4. Perfiles y permisos

Hay **dos tipos de cuenta** que el usuario elige al registrarse (D-01):

- **Comprador**: solo compra. Puede solicitar después convertirse en Ganadería.
- **Ganadería**: vende **y** compra a otras ganaderías. Tiene su propio panel con opciones de venta además de las de compra.

| Acción | Visitante | Comprador | Ganadería | Admin |
|---|:-:|:-:|:-:|:-:|
| Ver título, especie, precio y multimedia | ✓ | ✓ | ✓ | ✓ |
| Ver ficha completa (raza, edad, peso, ubicación, documentos, ganadería) | ✗ | ✓ | ✓ | ✓ |
| Ver perfil público de ganaderías | Solo nombre, logo y portada | ✓ | ✓ | ✓ |
| Ver datos de contacto del vendedor | ✗ | Tras solicitud aceptada | Tras solicitud aceptada | ✓ |
| Enviar solicitud de interés | ✗ | ✓ | ✓ (no a sí misma) | ✗ |
| Guardar favoritos | ✗ | ✓ | ✓ | ✗ |
| Publicar / editar / pausar ejemplares | ✗ | ✗ | ✓ (solo propios) | ✓ (moderación) |
| Ver y aceptar solicitudes recibidas | ✗ | ✗ | ✓ | ✗ |
| Ver comisiones a su cargo | ✗ | ✗ | ✓ | ✓ |
| Reportar publicación o usuario | ✗ | ✓ | ✓ | — |
| Verificar ganaderías, moderar, configurar | ✗ | ✗ | ✗ | ✓ |

### RN-01 Visitante
- RN-01.1 Puede navegar el catálogo sin registrarse.
- RN-01.2 Solo ve **título, especie, precio y multimedia** (fotos y video). El resto de la ficha aparece bloqueado con invitación a registrarse (D-04).
- RN-01.3 Solo puede filtrar por especie y rango de precio.
- RN-01.4 Al intentar ver más información, contactar o guardar, se le invita a registrarse.

### RN-02 Comprador
- RN-02.1 Requiere ser mayor de 18 años.
- RN-02.2 Datos obligatorios: nombre completo, correo, teléfono celular, estado y municipio.
- RN-02.3 Debe verificar correo **y** celular antes de ver fichas completas y contactar.
- RN-02.4 Puede comprar a cualquier número de ganaderías.
- RN-02.5 Puede solicitar convertirse en Ganadería; su cuenta pasa a tipo Ganadería cuando el Admin verifica la solicitud.

### RN-03 Ganadería
- RN-03.1 Se registra eligiendo tipo de cuenta "Ganadería" o desde una cuenta Comprador verificada.
- RN-03.2 Datos obligatorios: nombre comercial, responsable, estado, municipio, clave de **UPP/PSG**, identificación oficial del responsable y comprobante de UPP/PSG.
- RN-03.3 Opcionales: RFC, logotipo, portada, galería, descripción, especies y razas que maneja.
- RN-03.4 Estados: `Pendiente` → `Verificada` | `Rechazada` → (`Suspendida`).
- RN-03.5 Solo una Ganadería **Verificada** puede publicar ejemplares visibles; mientras esté `Pendiente` puede crear borradores.
- RN-03.6 **Una sola Ganadería por usuario** (D-05). Para prevenir monopolio y lavado de dinero:
  - una misma identificación oficial (responsable) no puede estar ligada a más de una Ganadería;
  - una misma clave UPP/PSG no puede registrarse en más de una Ganadería;
  - un mismo RFC, si se captura, no puede repetirse entre Ganaderías;
  - las coincidencias detectadas se envían al Admin como alerta.
- RN-03.7 La Ganadería verificada muestra la insignia "Ganadería verificada".
- RN-03.8 Una Ganadería conserva todas las funciones de compra del Comprador.

### RN-04 Administrador
- RN-04.1 Rol interno; no hay registro público de administradores.
- RN-04.2 Resuelve solicitudes de Ganadería en un plazo objetivo de 48 h hábiles.
- RN-04.3 Todo rechazo, suspensión o retiro de publicación requiere un motivo que se notifica al usuario.
- RN-04.4 Cada acción administrativa queda registrada en bitácora (quién, qué, cuándo).
- RN-04.5 Administra los catálogos: especies, razas por especie, propósitos y porcentaje de comisión.

---

## 5. Publicación de ejemplares

- RN-05.1 Tipo: **Individual** (1 animal) o **Lote** (2 o más de la misma especie y raza).
- RN-05.2 Especies permitidas (D-03): **bovino, equino, ovino, caprino y porcino**. El catálogo de especies lo administra el Admin.
- RN-05.3 Campos obligatorios: título, especie, raza, sexo, edad aproximada (meses), peso aproximado (kg), propósito, precio en MXN (por animal o por lote), ubicación (estado/municipio de la UPP), cantidad (en lotes).
- RN-05.4 El propósito depende de la especie (ejemplos: bovino → carne, leche, doble propósito, pie de cría, engorda; equino → trabajo, deporte, reproducción; ovino/caprino → carne, leche, lana, pie de cría; porcino → engorda, pie de cría).
- RN-05.5 Identificación oficial según especie:
  - bovino, ovino y caprino: **arete SINIIGA** obligatorio por animal (Individual) o declaración de que todos lo tienen (Lote);
  - equino y porcino: identificador opcional (microchip, tatuaje o fierro).
- RN-05.6 Opcionales: registro genealógico, certificado de vacunación / pruebas sanitarias, descripción libre.
- RN-05.7 Estados: `Borrador` → `Publicada` ⇄ `Pausada` → `Vendida` | `Retirada por moderación`.
- RN-05.8 Una publicación `Vendida` permanece visible 7 días con la etiqueta "Vendido" y luego se oculta del catálogo.
- RN-05.9 Vigencia de 60 días; después pasa a `Pausada` y el vendedor puede renovarla.
- RN-05.10 Prohibido incluir teléfonos, correos o enlaces externos en título, descripción o imágenes.
- RN-05.11 Antes de publicar, el vendedor ve la comisión estimada de la venta (RN-09).

## 6. Multimedia

- RN-06.1 Mínimo **3 fotos** y máximo 12 por publicación; en especies con arete obligatorio, al menos 1 foto con el arete visible (Individual).
- RN-06.2 Formatos de imagen: JPG, PNG, WEBP; máximo 10 MB por archivo.
- RN-06.3 Video opcional: 1 por publicación, MP4, máximo 60 s y 100 MB.
- RN-06.4 El vendedor define la foto de portada y el orden de las imágenes.
- RN-06.5 Las imágenes llevan marca de agua de la plataforma.
- RN-06.6 Perfil de Ganadería: 1 logotipo, 1 portada y galería de hasta 20 fotos.
- RN-06.7 El Admin puede retirar cualquier archivo que incumpla las reglas, con motivo.

## 7. Búsqueda y catálogo

- RN-07.1 Filtros para usuarios registrados: especie, estado, municipio, raza, sexo, propósito, rango de precio, peso y edad, tipo (individual/lote).
- RN-07.2 Filtros para visitantes: especie y rango de precio (RN-01.3).
- RN-07.3 Orden: más recientes (predeterminado), precio ↑/↓, cercanía (registrados).
- RN-07.4 Solo aparecen publicaciones `Publicada` de ganaderías `Verificada`.

## 8. Seguridad y confianza

- RN-08.1 El contacto se inicia **siempre** desde la plataforma (solicitud de interés).
- RN-08.2 La solicitud incluye: ejemplar, cantidad, mensaje y datos del solicitante; el vendedor la acepta o rechaza.
- RN-08.3 Al aceptar, ambas partes ven los datos de contacto de la otra.
- RN-08.4 Cualquier usuario registrado puede reportar una publicación o cuenta; el reporte llega al Admin.
- RN-08.5 Con 3 reportes distintos sin resolver, la publicación se pausa automáticamente hasta revisión.
- RN-08.6 Aviso fijo: "Nunca pagues fuera de la plataforma sin verificar a la ganadería".
- RN-08.7 Datos personales conforme a la LFPDPPP; se requiere aceptar Aviso de Privacidad y Términos. Los documentos de verificación solo los ve el Admin.

## 9. Comisiones (D-02)

- RN-09.1 La plataforma cobra una **comisión al vendedor** por cada venta concretada.
- RN-09.2 El porcentaje lo define el Admin y es único para todas las especies en Fase 1 *(valor por definir, D-06)*.
- RN-09.3 La comisión se calcula sobre el precio final de la operación registrado por el vendedor.
- RN-09.4 Una venta se concreta cuando el vendedor marca como `Vendida` una publicación con una solicitud aceptada y confirma comprador, cantidad y precio final.
- RN-09.5 Al concretarse, se genera un **cargo de comisión** con estado `Pendiente de cobro`; el cobro se realiza en Fase 2 *(mecanismo en Fase 1 por definir, D-07)*.
- RN-09.6 El vendedor ve en su panel el historial de cargos y su estado.
- RN-09.7 Un cambio de porcentaje aplica solo a ventas concretadas después del cambio y queda en bitácora.

---

## 10. Control de cambios del alcance

1. Toda nueva funcionalidad se propone como regla (RN-XX) con: descripción, perfil afectado, justificación y fase.
2. El Administrador del proyecto aprueba o rechaza.
3. Al aprobarse, se actualiza la versión de este documento y se registra abajo.
4. Diseño, desarrollo y auditoría (QA) **solo** trabajan sobre reglas aprobadas.

| Versión | Fecha | Cambio | Aprobó |
|---|---|---|---|
| 0.1 | 2026-11-29 | Creación del documento, alcance Fase 1 | — |
| 0.2 | 2026-11-29 | D-01 perfiles Comprador y Ganadería separados; D-02 comisión al vendedor (RN-09); D-03 multiespecie; D-04 visitante ve solo título, especie, precio y multimedia; D-05 una ganadería por usuario con controles antilavado | Dueño del proyecto |

## 11. Decisiones

### Resueltas
- D-01 Comprador y Ganadería son perfiles distintos; la Ganadería vende y compra. → RN-03, §4
- D-02 Se cobra comisión. → RN-09
- D-03 Se permiten bovinos, equinos, ovinos, caprinos y porcinos. → RN-05.2
- D-04 El visitante ve solo precio y multimedia (y título/especie para identificar la publicación). → RN-01.2
- D-05 Una ganadería por usuario. → RN-03.6

### Abiertas
- D-06 Porcentaje de comisión y si habrá mínimo por operación.
- D-07 Cómo se cobra la comisión mientras no existan pagos en línea (¿estado de cuenta mensual con depósito?).
- D-08 Validar con la normativa vigente la identificación obligatoria para equinos y porcinos.
- D-09 ¿El Comprador que se convierte en Ganadería conserva su historial de solicitudes? *Supuesto: sí.*

## 12. Glosario

- **UPP / PSG**: Unidad de Producción Pecuaria / Prestador de Servicios Ganaderos; clave de registro del predio ganadero.
- **SINIIGA**: Sistema Nacional de Identificación Individual de Ganado; arete oficial.
- **Lote**: conjunto de animales vendidos en una sola publicación.
- **Solicitud de interés**: mensaje formal del solicitante al vendedor dentro de la plataforma.
- **Cargo de comisión**: importe que la plataforma cobra al vendedor por una venta concretada.
