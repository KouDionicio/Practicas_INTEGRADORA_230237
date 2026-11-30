<a name="práctica-02-boceto-de-arquitectura-de-proyecto-integrador-con-achify"></a>

# 🏗️ Práctica 02: Boceto de Arquitectura de Proyecto Integrador con Achify

> 🏗️ **Arquitectura móvil · Flutter, Achify y Codex**
>
> **[Abrir el diagrama interactivo](https://koudionicio.github.io/Practicas_INTEGRADORA_230237/practica02/)** · [Consultar evidencias](#entregables)

---

<a name="descripción"></a>

## 📘 Descripción

En esta práctica se diseñó y documentó la arquitectura de una aplicación móvil desarrollada con Flutter. El diagrama representa el flujo de solicitudes autenticadas desde el cliente móvil hasta la API y las capas de persistencia.

<a name="objetivo"></a>

## 🎯 Objetivo

Documentar con Achify y Codex las capas, integraciones y flujos de una arquitectura móvil. El entregable es un boceto interactivo que se consulta desde el navegador.

---

<a name="trabajo-realizado"></a>

## 🧠 Trabajo realizado

- Se definió un cliente móvil multiplataforma para iOS y Android con Flutter.
- Se incorporó Keycloak como capa de autenticación y control de acceso mediante OAuth 2.0, OpenID Connect y tokens JWT.
- Se representó una API REST desarrollada con FastAPI para manejar la lógica de negocio y los endpoints.
- Se documentó la comunicación de la API con PostgreSQL para datos relacionales y MongoDB para datos orientados a documentos.
- Se agregó la integración con Leaflet o un servicio de mapas para mostrar información geoespacial.
- Se incluyó la infraestructura local de desarrollo con Docker y Docker Compose.
- Se representó el flujo de control de versiones entre Git y GitHub.
- Se generaron vistas del diagrama en temas claro y oscuro y se realizaron verificaciones visuales en diferentes resoluciones.

---

<a name="entregables"></a>

## 📎 Entregables

<p align="center">
  <a href="flutter-mobile-architecture.visual-check.1440x900.light.png"><img src="flutter-mobile-architecture.visual-check.1440x900.light.png" width="640" alt="Diagrama de arquitectura Flutter en tema claro"></a>
</p>

*Selecciona la captura para verla a tamaño completo.*

- [flutter-mobile-architecture.architecture.json](flutter-mobile-architecture.architecture.json). Definición estructurada de componentes, límites y conexiones.
- [flutter-mobile-architecture.html](flutter-mobile-architecture.html). Visualización interactiva completa de la arquitectura.
- [flutter-mobile-architecture.visual-check.html](flutter-mobile-architecture.visual-check.html). Revisión visual del diagrama.
- [flutter-mobile-architecture.visual-check.json](flutter-mobile-architecture.visual-check.json). Configuración de la verificación visual.
- Archivos PNG: capturas del diagrama en temas claro y oscuro y en distintas resoluciones.
- [Evidencias - 230237.pdf](Evidencias%20-%20230237.pdf). Evidencia de la práctica.

<a name="consulta-y-validación"></a>

## ✅ Consulta y validación

- [Abrir el diagrama en GitHub Pages](https://koudionicio.github.io/Practicas_INTEGRADORA_230237/practica02/).
- Para consultarlo en local, abre `flutter-mobile-architecture.html` en el navegador.
- [Captura en tema claro](flutter-mobile-architecture.visual-check.1440x900.light.png) y [captura en tema oscuro](flutter-mobile-architecture.visual-check.1440x900.dark.png).
- El informe de Archify registra una comprobación automatizada de contención aprobada. La revisión visual perceptual figura como pendiente.

[Volver al portal](https://koudionicio.github.io/Practicas_INTEGRADORA_230237/#practica-02) · [Índice del repositorio](../README.md)
