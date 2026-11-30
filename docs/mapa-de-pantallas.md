# Mapa de pantallas UX/UI — Fase 1

> Prototipo de diseño (sin código). Lienzo: [Ganadería MX — Prototipo UX/UI Fase 1](https://claude.ai/artifact/DtPBnM7w3AAFnixmJJZszm). Basado en **Reglas de negocio v0.2**.

| Campo | Valor |
|---|---|
| Versión | 0.2 |
| Fecha | 2026-11-29 |
| Pantallas | 38 |

Cada pantalla indica las reglas que cubre. Una pantalla o elemento sin regla que lo respalde no debe pasar a desarrollo.

## Raíz

| Archivo | Pantalla | Reglas |
|---|---|---|
| `Main.dc.html` | Mapa de la app (inicio) | — |

## 00-estilos

| Archivo | Pantalla | Reglas |
|---|---|---|
| `00-estilos/GuiaEstilos.dc.html` | Guía de estilos v0.2 | RN-05.7, RN-08.6 |

## 01-publico · Visitante

| Archivo | Pantalla | Reglas |
|---|---|---|
| `01-publico/Inicio.dc.html` | Inicio | RN-01, RN-05.2 |
| `01-publico/Catalogo.dc.html` | Catálogo (visitante) | RN-01.2, RN-01.3, RN-07.2, RN-07.4 |
| `01-publico/FichaVisitante.dc.html` | Ficha (visitante, datos bloqueados) | RN-01.2, RN-01.4, RN-06.5, RN-08.6 |
| `01-publico/PerfilGanaderia.dc.html` | Perfil de ganadería (visitante) | RN-01, §4 permisos |
| `01-publico/Registro.dc.html` | Registro (elige Comprador o Ganadería) | RN-02.1, RN-02.2, RN-03.1, RN-03.6, RN-08.7, D-01 |
| `01-publico/IniciarSesion.dc.html` | Iniciar sesión | §2.1 |
| `01-publico/Verificacion.dc.html` | Verificación (correo y celular) | RN-02.3 |
| `01-publico/RecuperarContrasena.dc.html` | Recuperar contraseña | §2.1 |

## 02-comprador · Comprador

| Archivo | Pantalla | Reglas |
|---|---|---|
| `02-comprador/Catalogo.dc.html` | Catálogo (filtros completos) | RN-07.1, RN-07.3 |
| `02-comprador/Ficha.dc.html` | Ficha completa + solicitud de interés | RN-05.3, RN-05.5, RN-08.1–08.4, RN-08.6 |
| `02-comprador/PerfilGanaderia.dc.html` | Perfil de ganadería (completo) | RN-03.3, RN-03.7, RN-06.6 |
| `02-comprador/MisSolicitudes.dc.html` | Mis solicitudes enviadas | RN-08.2, RN-08.3 |
| `02-comprador/Favoritos.dc.html` | Favoritos | §4 permisos |
| `02-comprador/MiCuenta.dc.html` | Mi cuenta (perfil y convertir a Ganadería) | RN-02.2, RN-02.5, RN-03.6 |

## 03-ganaderia · Ganadería (vende y compra)

| Archivo | Pantalla | Reglas |
|---|---|---|
| `03-ganaderia/Resumen.dc.html` | Resumen (panel de la ganadería) | RN-03.8, RN-05.9, RN-09.6 |
| `03-ganaderia/MisPublicaciones.dc.html` | Mis publicaciones (todas las especies) | RN-05.7, RN-05.9 |
| `03-ganaderia/NuevaPublicacion.dc.html` | Nueva publicación (especie dinámica + comisión) | RN-05.1–05.6, RN-05.10, RN-05.11, RN-06.1–06.4 |
| `03-ganaderia/SolicitudesRecibidas.dc.html` | Solicitudes recibidas (aceptar / rechazar) | RN-08.2, RN-08.3 |
| `03-ganaderia/ConfirmarVenta.dc.html` | Registrar venta → genera comisión | RN-09.3, RN-09.4, RN-09.5 |
| `03-ganaderia/Comisiones.dc.html` | Comisiones a mi cargo | RN-09.5, RN-09.6 |
| `03-ganaderia/MiGanaderia.dc.html` | Mi ganadería (perfil + multimedia) | RN-03.3, RN-06.6 |
| `03-ganaderia/AltaGanaderia.dc.html` | Alta de ganadería (verificación + antilavado) | RN-03.2, RN-03.4, RN-03.5, RN-03.6, RN-08.7 |

## 04-admin · Administrador

| Archivo | Pantalla | Reglas |
|---|---|---|
| `04-admin/Resumen.dc.html` | Resumen | RN-04 |
| `04-admin/Ganaderias.dc.html` | Ganaderías (verificación + alerta antilavado) | RN-03.6, RN-04.2, RN-04.3, RN-04.4 |
| `04-admin/Usuarios.dc.html` | Usuarios | RN-04.3 |
| `04-admin/Publicaciones.dc.html` | Publicaciones (moderación) | RN-04.3, RN-05.10, RN-06.7 |
| `04-admin/Reportes.dc.html` | Reportes de fraude | RN-08.4, RN-08.5 |
| `04-admin/Comisiones.dc.html` | Comisiones | RN-09 |
| `04-admin/Catalogos.dc.html` | Catálogos (especies, razas, comisión) | RN-04.5, RN-05.2, RN-05.4, RN-05.5, RN-09.2, RN-09.7 |
| `04-admin/Bitacora.dc.html` | Bitácora | RN-04.4 |

## 05-movil · Responsivo

| Archivo | Pantalla | Reglas |
|---|---|---|
| `05-movil/Inicio.dc.html` | Móvil · Inicio | Responsivo |
| `05-movil/Catalogo.dc.html` | Móvil · Catálogo (visitante) | RN-07.2 |
| `05-movil/FichaVisitante.dc.html` | Móvil · Ficha (visitante) | RN-01.2 |
| `05-movil/Registro.dc.html` | Móvil · Registro (tipo de cuenta) | D-01 |
| `05-movil/PanelGanaderia.dc.html` | Móvil · Panel de la ganadería | RN-03.8 |
| `05-movil/NuevaPublicacion.dc.html` | Móvil · Nueva publicación (fotos) | RN-06.1, RN-09 |

## Convenciones

- Un archivo `.dc.html` por pantalla; la carpeta indica el perfil.
- Ancho de diseño escritorio 1440 px (contenido máx. 1280 px); móvil 390 × 844 px.
- Datos de ejemplo entre corchetes (`[PRECIO]`, `[Nombre]`, `[X]%`) no son datos reales.
- Las funciones de Fase 2 solo aparecen como recuadros "Próximamente".
- Cambios de alcance: primero se modifica `docs/negocio/reglas-de-negocio.md`, luego el diseño.
