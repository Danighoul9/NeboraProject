# Nébora Project

> Monitorización inteligente, abierta y en tiempo real para invernaderos.

## Descripción
Sistema de monitorización de invernaderos pensado para digitalizar mediciones manuales y centralizar el control de clima, suelo y estado de los sensores (inspirado en entornos como *Las Palmerillas*). Está dirigido a técnicos agrícolas, responsables de invernadero y administradores del sistema, mediante nodos ESP32 + LoRa (o simulador en desarrollo), ingesta por MQTT, panel web en tiempo real, alarmas multicanal y un asistente con IA para consultar datos en lenguaje natural.

## Funcionalidades principales
- [ ] Ingesta automática de datos cada 5 minutos desde MQTT/sensores (o simulador) a base de datos.
- [ ] Panel web en tiempo real sin recargar, con control de acceso por roles (administrador y técnico).
- [ ] Consulta de histórico, gráficas por módulo/variable/fechas y exportación a CSV.
- [ ] Gestión de usuarios, módulos, sensores y umbrales de alarma (con margen/histéresis).
- [ ] Sistema de alarmas (fallos de nodo/sensor y valores fuera de rango) con estados y avisos en app, push, email y Telegram.
- [ ] Asistente con IA (Spring AI) para consultar históricos y alarmas en lenguaje natural mediante funciones seguras de solo lectura.
- [ ] Integración opcional con FIWARE / Smart Data Models sin alterar el núcleo del sistema.

    ## Tecnologías
| Capa | Tecnología |
| --- | --- |
| Backend | Spring Boot |
| Frontend | React |
| Base de datos | PostgreSQL |
| IA / ML | Spring AI |
| Hardware y comunicaciones | ESP32, LoRa, MQTT |
| Despliegue | Docker |
```[cite: 6, 7]

---

### `README.md` completo actualizado

```markdown
# Nébora

> Monitorización inteligente, abierta y en tiempo real para invernaderos.

## Descripción
Sistema de monitorización de invernaderos pensado para digitalizar mediciones manuales y centralizar el control de clima, suelo y estado de los sensores (inspirado en entornos como *Las Palmerillas*). Está dirigido a técnicos agrícolas, responsables de invernadero y administradores del sistema, mediante nodos ESP32 + LoRa (o simulador en desarrollo), ingesta por MQTT, panel web en tiempo real, alarmas multicanal y un asistente con IA para consultar datos en lenguaje natural.

## Funcionalidades principales
- [ ] Ingesta automática de datos cada 5 minutos desde MQTT/sensores (o simulador) a base de datos.
- [ ] Panel web en tiempo real sin recargar, con control de acceso por roles (administrador y técnico).
- [ ] Consulta de histórico, gráficas por módulo/variable/fechas y exportación a CSV.
- [ ] Gestión de usuarios, módulos, sensores y umbrales de alarma (con margen/histéresis).
- [ ] Sistema de alarmas (fallos de nodo/sensor y valores fuera de rango) con estados y avisos en app, push, email y Telegram.
- [ ] Asistente con IA (Spring AI) para consultar históricos y alarmas en lenguaje natural mediante funciones seguras de solo lectura.
- [ ] Integración opcional con FIWARE / Smart Data Models sin alterar el núcleo del sistema.

## Tecnologías
| Capa | Tecnología |
| --- | --- |
| Backend | Spring Boot |
| Frontend | React |
| Base de datos | PostgreSQL |
| IA / ML | Spring AI |
| Hardware y comunicaciones | ESP32, LoRa, MQTT |
| Despliegue | Docker |

## Arquitectura
Dispositivos/simulador (ESP32 + LoRa) → Broker MQTT (opcionalmente en paralelo con FIWARE) → Backend Spring Boot (API REST, roles, motor de alarmas, avisos y Spring AI) ↔ PostgreSQL, conectado a la web en React y a servicios externos de aviso/IA.

*(Pendiente de insertar aquí la imagen definitiva del diagrama de arquitectura).*

## Prototipo
*(Pendiente de añadir el enlace al prototipo de Figma).*

## Equipo
| Nombre | Ciclo | Rol | GitHub |
| --- | --- | --- | --- |
| Daniel Díaz Campoy | DAW | Jefe/Encargado del proyecto | @Danighoul9 |
| Mirian Gonzalez Rodriguez | DAW | Frontend | @miriangrr |
| Hugo Cayuela Egea | DAW | Backend | @Hugo2526 |
| Mohamed Khddach | DAW | DevOps y QA | @khddach |

## Licencia
MIT *(modelo híbrido Open Source para el código base + SaaS/servicios).*
```[cite: 2, 4, 6, 7, 8, 9]

## Arquitectura
Dispositivos/simulador (ESP32 + LoRa) → Broker MQTT (opcionalmente en paralelo con FIWARE) → Backend Spring Boot (API REST, roles, motor de alarmas, avisos y Spring AI) ↔ PostgreSQL, conectado a la web en React y a servicios externos de aviso/IA.

*<img width="697" height="459" alt="image" src="https://github.com/user-attachments/assets/a7652d20-ce95-4b2e-afee-4f1c530b9e3a" />*

## Prototipo
*(Pendiente de añadir el enlace al prototipo de Figma).*

## Equipo
| Nombre | Ciclo | Rol | GitHub |
| --- | --- | --- | --- |
| Daniel | DAW | Jefe | @Danighoul9 |
| Mirian | DAW | Frontend | @Miriangrr |
| Hugo | DAW | Backend | @Hugo2425 |
| Mohamed | DAW | Base de datos | @Khddach |

* Esta parte puede estar sujeta a cambios y que x personas de este proyecto se ayuden entre si.

## Licencia
MIT *(modelo híbrido Open Source para el código base + SaaS/servicios).*
