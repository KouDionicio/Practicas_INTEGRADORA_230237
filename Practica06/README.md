<a name="práctica-06--diagrama-de-secuencia-de-pantallas"></a>

# 📱 Práctica 06 · Diagrama de secuencia de pantallas

> 📱 **Lezhin Comics · Navegación móvil y sketches**
>
> **[Flujo de 23 pantallas](https://koudionicio.github.io/Practicas_INTEGRADORA_230237/flujo-lezhin.html)** · **[Inventario interactivo de bocetos](https://koudionicio.github.io/Practicas_INTEGRADORA_230237/practica06/)**

**En este README**

👥 [Roles y pantallas](#roles-y-pantallas) · 🖼️ [Vista previa](#diagrama-publicado) · ✏️ [Inventario](#inventario-de-bocetos)

---

<a name="enunciado"></a>

## 📋 Enunciado

A partir de la plataforma elegida para el modelo CANVAS, elaborar un diagrama de secuencia de pantallas orientado a una aplicación móvil. Debe considerar al menos dos roles y un mínimo de 15 pantallas compartidas y específicas, y servir como insumo para el agente Archify.

La plataforma elegida es **Lezhin Comics**, servicio de webcomics y manhwa con capítulos que pueden desbloquearse mediante monedas. El diagrama describe una propuesta académica de experiencia móvil; las conexiones expresan acciones del usuario y no afirman que exista una aplicación funcional con estos flujos exactos.

<a name="roles-y-pantallas"></a>

## 👥 Roles y pantallas

El recorrido incluye **23 pantallas**: 7 compartidas, 9 para el rol **Lector** y 7 para **Creador**. El registro permite elegir el rol.

- **Compartidas (1–7):** Splash, Onboarding, Iniciar sesión, Registro, Recuperar contraseña, Perfil y ajustes, Notificaciones.
- **Lector (8–16):** Home, Búsqueda y filtros, Detalle de serie, Lector de capítulos, Capítulo bloqueado, Tienda de monedas, Pago y confirmación, Biblioteca, Comentarios y valoración.
- **Creador (17–23):** Dashboard del creador, Mis series, Crear / editar serie, Subir capítulo, Estadísticas por serie, Ingresos y retiros, Comentarios de lectores.

El mapa diferencia el flujo principal de las acciones secundarias y de las ramificaciones de error o acceso. Se puede filtrar por rol, buscar pantallas, activar todas las conexiones, seleccionar nodos, recorrer los flujos, acercar el lienzo y cambiar el tema.

---

<a name="diagrama-publicado"></a>

## 🗺️ Diagrama publicado

[Abrir el flujo interactivo de 23 pantallas](https://koudionicio.github.io/Practicas_INTEGRADORA_230237/flujo-lezhin.html) · [Business Model Canvas de referencia](../Practica03/README.md)

<p align="center">
  <a href="../docs/assets/preview.png"><img src="../docs/assets/preview.png" width="640" alt="Vista previa del diagrama de navegación de Lezhin Comics"></a>
</p>

---

<a name="inventario-de-bocetos"></a>

## ✏️ Inventario de bocetos

La [vista de lector y administrador](https://koudionicio.github.io/Practicas_INTEGRADORA_230237/practica06/) documenta otro conjunto de bocetos. Incluye 14 pantallas únicas por rol y registra las transiciones inferidas y las pantallas ausentes.

- [Roles](documentacion/roles.md), [inventario](documentacion/inventario_pantallas.md) y [matriz de transiciones](documentacion/transiciones_navegacion.md).
- [Diagrama Mermaid](diagramas/diagrama_secuencia_pantallas.md) y [datos estructurados](diagramas/diagrama_secuencia_pantallas.json).
- [Sketches individuales](sketches/) y [láminas de lector y administrador](../docs/practica06/assets/).

<a name="consulta-local"></a>

## 🖥️ Consulta local

Sirve `docs/` con un servidor HTTP estático. Abre `flujo-lezhin.html` para la propuesta de 23 pantallas o `practica06/` para el inventario de bocetos, que carga su JSON mediante HTTP.

[Volver al portal](https://koudionicio.github.io/Practicas_INTEGRADORA_230237/#practica-06) · [Índice del repositorio](../README.md)
