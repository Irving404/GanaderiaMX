# GanaderíaMX · Demo UX/UI (v0.1)

Prototipo navegable de una plataforma web para comprar y vender ganado en México de forma segura, entre compradores y ganaderías verificadas.

> **Primera versión de diseño.** Son pantallas estáticas para validar la experiencia; no hay base de datos ni inicio de sesión real. Los datos entre corchetes (`[PRECIO]`, `[Nombre]`) son marcadores y "Rancho El Mezquite" es un perfil de ejemplo ficticio.

**Ver la demo:** `https://<tu-usuario>.github.io/<nombre-del-repo>/`

## Contenido

| Carpeta | Perfil | Pantallas |
|---|---|---|
| `index.html` | Mapa de la app (punto de entrada) | 1 |
| `00-estilos/` | Guía de estilos | 1 |
| `01-publico/` | Visitante: ve título, especie, precio y multimedia | 8 |
| `02-comprador/` | Comprador registrado | 6 |
| `03-ganaderia/` | Ganadería: vende y compra (una por persona) | 8 |
| `04-admin/` | Administrador | 8 |
| `05-movil/` | Versión para teléfono | 6 |
| `imagenes/` | Ilustraciones de prueba (SVG) | — |
| `docs/` | Reglas de negocio v0.2, mapa de pantallas y presentación PDF | — |

## Recorridos sugeridos

1. **Visitante → Ganadería:** Inicio → Crear cuenta → Verificación → Alta de ganadería
2. **Comprador:** Ingresar → Catálogo → Ficha → Enviar solicitud → Mis solicitudes
3. **Ganadería:** Resumen → Solicitudes recibidas → Registrar venta → Comisiones
4. **Administrador:** Resumen → Ganaderías (alerta de duplicados) → Reportes

En **Iniciar sesión** hay accesos directos para entrar como Comprador, Ganadería o Admin.

## Alcance

El alcance lo define [`docs/reglas-de-negocio.md`](docs/reglas-de-negocio.md). Nada se agrega al diseño ni al desarrollo sin una regla aprobada. Cada pantalla y las reglas que cubre están en [`docs/mapa-de-pantallas.md`](docs/mapa-de-pantallas.md).

## Versiones

| Versión | Fecha | Cambio |
|---|---|---|
| v0.1 | 2026-11-29 | Primera versión del prototipo UX/UI (38 pantallas, reglas de negocio v0.2) |
