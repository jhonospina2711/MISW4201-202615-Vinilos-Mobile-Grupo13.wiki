# Vinilos Mobile, Grupo 13

Wiki del proyecto **MISW4201-202615-Vinilos-Mobile-Grupo13**: versión Android de Vinilos, una app para consultar álbumes, artistas y coleccionistas, y para que los coleccionistas creen álbumes y les agreguen tracks. Se construye en Kotlin y consume la API REST de BackVynils.

La documentación está organizada por etapa: Inception (semanas 1 y 2) y tres sprints de desarrollo de dos semanas. La barra lateral tiene todas las secciones.

## Entrega del MVP

Las ocho historias HU01–HU08 están integradas en `main`. El [release `v3.0.0-sprint3-entrega`](https://github.com/jhonospina2711/MISW4201-202615-Vinilos-Mobile-Grupo13/releases/tag/v3.0.0-sprint3-entrega) está publicado con APK Debug y Release. Para revisar la entrega, la página [Sprint 3](https://github.com/jhonospina2711/MISW4201-202615-Vinilos-Mobile-Grupo13/wiki/8.Sprint-3) reúne arquitectura, resultados de pruebas, desempeño, accesibilidad y aportes del equipo. La [estrategia acumulativa](https://github.com/jhonospina2711/MISW4201-202615-Vinilos-Mobile-Grupo13/wiki/13.Estrategia-de-pruebas-Sprint-3), el [acta de semana 8](https://github.com/jhonospina2711/MISW4201-202615-Vinilos-Mobile-Grupo13/wiki/5.8-Acta-semana-8) y la [retrospectiva](https://github.com/jhonospina2711/MISW4201-202615-Vinilos-Mobile-Grupo13/wiki/14.Retrospectiva-del-Sprint-3) tienen páginas propias.

## Equipo

| Integrante | Rol | Correo |
|---|---|---|
| Juan Miguel López | Representante del Product Owner | j.lopezp2@uniandes.edu.co |
| Nicolay Cortez | Diseño UI/UX y desarrollo de la interfaz | n.cerdac@uniandes.edu.co |
| Jhon Gabriel Ospina Orozco | Desarrollo backend; estructura de la wiki y del repositorio | jg.ospina@uniandes.edu.co |
| David Santiago Combita Plazas | Desarrollo móvil | d.combita@uniandes.edu.co |

## Backlog del producto

El MVP tiene ocho historias de usuario. Cada una tiene su descripción, sus tareas y sus pantallas en el [Backlog del producto](https://github.com/jhonospina2711/MISW4201-202615-Vinilos-Mobile-Grupo13/wiki/2.Backlog-del-producto).

| ID | Historia de usuario | Actor | PHU | Sprint | Responsable |
|---|---|---|---:|---|---|
| HU01 | Consultar catálogo de álbumes | Visitante | 3 | Sprint 1 | Nicolay Cortez |
| HU02 | Consultar detalle de un álbum | Visitante | 3 | Sprint 1 | Jhon Ospina |
| HU03 | Consultar listado de artistas | Visitante | 3 | Sprint 1 | David Combita |
| HU04 | Consultar detalle de un artista | Visitante | 5 | Sprint 1 | Juan Miguel López |
| HU05 | Consultar listado de coleccionistas | Visitante | 3 | Sprint 2 | David Combita |
| HU06 | Consultar detalle de un coleccionista | Visitante | 5 | Sprint 2 | Juan Miguel López |
| HU07 | Crear un álbum | Coleccionista | 5 | Sprint 2 | Nicolay Cortez |
| HU08 | Asociar tracks con un álbum | Coleccionista | 5 | Sprint 2 | Jhon Ospina |

Los puntos fueron acordados por el equipo mediante Planning Poker el 12 de octubre de 2026 (ver [acta de la semana 2](https://github.com/jhonospina2711/MISW4201-202615-Vinilos-Mobile-Grupo13/wiki/5.2-Acta-semana-2)); el total del MVP es de 32 PHU.

## Acuerdos de trabajo

- **Reunión semanal:** lunes a las 6:30 p. m. (hora de Colombia), mínimo una hora, virtual por Microsoft Teams, con los cuatro integrantes.
- **Comunicación diaria:** grupo de WhatsApp, respuesta máxima en 24 horas.
- **Actas:** las redacta un integrante distinto cada semana y se publican en [Reuniones](https://github.com/jhonospina2711/MISW4201-202615-Vinilos-Mobile-Grupo13/wiki/5.Reuniones).
- **Código (regla del curso):** GitFlow con rama de releases, `develop` y ramas `feature/*`; cada funcionalidad entra a `develop` por pull request aprobado por otro integrante, con squash and merge.

Las reglas completas del equipo están en [Organización y acuerdos del equipo](https://github.com/jhonospina2711/MISW4201-202615-Vinilos-Mobile-Grupo13/wiki/4.Organizaci%C3%B3n-y-acuerdos-del-equipo).

## Enlaces del proyecto

| Recurso | Enlace |
|---|---|
| Repositorio de la app | [MISW4201-202615-Vinilos-Mobile-Grupo13](https://github.com/jhonospina2711/MISW4201-202615-Vinilos-Mobile-Grupo13) |
| Historias y tareas (issues) | [Issues del repositorio](https://github.com/jhonospina2711/MISW4201-202615-Vinilos-Mobile-Grupo13/issues) |
| Iteraciones | [Milestones](https://github.com/jhonospina2711/MISW4201-202615-Vinilos-Mobile-Grupo13/milestones) |
| Tablero (público) | [Vinilos Mobile - Grupo 13 en GitHub Projects](https://github.com/users/jhonospina2711/projects/1) |
| Prototipo navegable | [Figma](https://www.figma.com/proto/jxtHmnJcXuquVy41fYOqFJ/Vinilos-Mobile---Prototipo-UI--Grupo-13-?node-id=7-801&starting-point-node-id=7%3A801&scaling=contain&content-scaling=fixed) |
| Backend | [BackVynils](https://github.com/TheSoftwareDesignLab/BackVynils) |

## Etapas

| Etapa | Fechas | Página |
|---|---|---|
| Inception | 5 al 18 de octubre de 2026 | [1. Inception](https://github.com/jhonospina2711/MISW4201-202615-Vinilos-Mobile-Grupo13/wiki/1.Inception) |
| Sprint 1 | 19 de octubre al 1 de noviembre | [6. Sprint 1](https://github.com/jhonospina2711/MISW4201-202615-Vinilos-Mobile-Grupo13/wiki/6.Sprint-1) |
| Sprint 2 | 2 al 15 de noviembre | [7. Sprint 2](https://github.com/jhonospina2711/MISW4201-202615-Vinilos-Mobile-Grupo13/wiki/7.Sprint-2) |
| Sprint 3 | 16 al 29 de noviembre | [8. Sprint 3](https://github.com/jhonospina2711/MISW4201-202615-Vinilos-Mobile-Grupo13/wiki/8.Sprint-3) |
| Retrospectiva del Sprint 3 | 29 de noviembre | [14. Retrospectiva del Sprint 3](https://github.com/jhonospina2711/MISW4201-202615-Vinilos-Mobile-Grupo13/wiki/14.Retrospectiva-del-Sprint-3) |

Documentos de apoyo del cierre: [estrategia de pruebas acumulativa del Sprint 3](https://github.com/jhonospina2711/MISW4201-202615-Vinilos-Mobile-Grupo13/wiki/13.Estrategia-de-pruebas-Sprint-3) —tipos, niveles y técnicas, distribución del esfuerzo, E2E de las ocho historias, reconocimiento, accesibilidad y desempeño— y [acta de la semana 8](https://github.com/jhonospina2711/MISW4201-202615-Vinilos-Mobile-Grupo13/wiki/5.8-Acta-semana-8).

Cada sprint documenta sus historias y tareas, arquitectura, estrategia y artefactos de pruebas, entregables (APK y README), reuniones, retrospectiva y la retroalimentación recibida.
