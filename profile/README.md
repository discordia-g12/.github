# Discordia

Plataforma de comunicación en tiempo real: servidores con canales de texto y voz, mensajes directos, llamadas,
roles y moderación, notificaciones, puntos y boosts, y un backoffice para el staff. Grupo 12, Ingeniería del
Software II.

**Empezá por [discordia-orchestrator](https://github.com/discordia-g12/discordia-orchestrator):** junta todos
los repos, explica cómo levantar el sistema y tiene la arquitectura, las decisiones generales y la bitácora.

| Repo | Qué es |
|---|---|
| [discordia-orchestrator](https://github.com/discordia-g12/discordia-orchestrator) | Punto de entrada: documentación, compose de los tres nodos, CD y Terraform |
| [Discordia-WebApp](https://github.com/discordia-g12/Discordia-WebApp) | Web, backoffice y app mobile |
| [Gateway](https://github.com/discordia-g12/Gateway) | API Gateway (Kong) |
| [Auth-User-Service](https://github.com/discordia-g12/Auth-User-Service) | Usuarios, perfiles, relaciones y 2FA |
| [Server-Roles-Core-Service](https://github.com/discordia-g12/Server-Roles-Core-Service) | Servidores, canales, roles, permisos y moderación |
| [Chat-Engine-Service](https://github.com/discordia-g12/Chat-Engine-Service) | Mensajes en tiempo real, DMs e historial |
| [Voice-Signaling-Session-Service](https://github.com/discordia-g12/Voice-Signaling-Session-Service) | Canales de voz y llamadas privadas |
| [Notification-Audit-Metrics-Service](https://github.com/discordia-g12/Notification-Audit-Metrics-Service) | Notificaciones, auditoría y métricas |
| [Payments-Monetization-Service](https://github.com/discordia-g12/Payments-Monetization-Service) | Puntos y boosts |
| [observability](https://github.com/discordia-g12/observability) | Prometheus y Grafana |
