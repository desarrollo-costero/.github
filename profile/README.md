# Desarrollo Costero

Construimos productos digitales para negocios que necesitan operar mejor: notificaciones, soporte, servicios en campo y aplicaciones para clientes.

Nuestro enfoque es práctico: sistemas reutilizables, despliegues por proyecto y herramientas que resuelven procesos reales sin agregar complejidad innecesaria.

## Productos y proyectos

### App Notificator Hub

Plataforma reutilizable de notificaciones push para empresas. Permite segmentar avisos por empresa, municipio o código postal y enviarlos a los clientes suscritos desde una PWA o un sistema existente.

| Repositorio | Descripción | Estado |
| --- | --- | --- |
| [app-notificator-hub-core](https://github.com/desarrollo-costero/app-notificator-hub-core) | Backend NestJS + PostgreSQL + Prisma con Web Push/VAPID, autenticación JWT, roles, segmentación geográfica, registro de entregas y cliente web reutilizable. | Privado · En desarrollo |
| [app-notificator-hub-admin](https://github.com/desarrollo-costero/app-notificator-hub-admin) | Panel administrativo Next.js para gestionar empresas, ubicaciones, códigos postales, avisos, publicaciones, entregas, usuarios del equipo e integración del cliente web. | Privado · En desarrollo |
| [app-notificator-hub-pwa-example](https://github.com/desarrollo-costero/app-notificator-hub-pwa-example) | PWA de ejemplo para clientes finales, configurable en modo compartido o de una sola empresa, con feed de avisos y suscripción a notificaciones. | Privado · En desarrollo |
| [app-notificator-hub-infra](https://github.com/desarrollo-costero/app-notificator-hub-infra) | Infraestructura como código para desplegar instancias del producto en Render, separada de los repositorios de aplicación. | Privado · En desarrollo |

### Soporte y tickets

Sistema de soporte para empresas de servicios e internet, con portal para clientes, administración interna e integración con Telegram para asignación y seguimiento de tickets.

| Repositorio | Descripción | Estado |
| --- | --- | --- |
| [ticketAdmin](https://github.com/desarrollo-costero/ticketAdmin) | Backend y panel administrativo con Strapi, PostgreSQL, roles de técnico, gestión de clientes/contratos y asignación de tickets desde Telegram. | Privado |
| [ticketPortal](https://github.com/desarrollo-costero/ticketPortal) | Portal web/PWA en React + Vite para que los clientes consulten sus servicios y creen o sigan tickets de soporte. | Privado |

### miAire

Aplicación para solicitar servicios de aire acondicionado: mantenimiento, reparación e instalación.

| Repositorio | Descripción | Estado |
| --- | --- | --- |
| [miAireMobile](https://github.com/desarrollo-costero/miAireMobile) | Aplicación móvil para clientes, construida con Expo, React Native y TypeScript. | Privado |
| [miAireAdmin](https://github.com/desarrollo-costero/miAireAdmin) | Backend y administración con Strapi y PostgreSQL para servicios, precios, solicitudes y notificaciones. | Privado |

## Tecnologías

- **Backend:** NestJS, Node.js, Strapi, Express y Laravel
- **Frontend:** React, Next.js, Vite y PWAs
- **Móvil:** React Native y Expo
- **Datos:** PostgreSQL, MySQL y Prisma
- **Integraciones:** Web Push/VAPID, Telegram y APIs REST
- **Automatización:** Python y Playwright
- **Infraestructura:** Render Blueprints e infraestructura como código

## Forma de trabajo

- Productos reutilizables por instancia, con datos aislados por proyecto.
- Especificaciones por módulo y desarrollo guiado por contratos.
- Seguridad desde el diseño: roles, auditoría, límites de uso y configuración segura por entorno.
- Interfaces pensadas para operación diaria, no solo para demostración.

> La mayoría de los repositorios son privados. Esta página muestra el alcance general de los productos sin publicar código, credenciales ni información interna de clientes.
