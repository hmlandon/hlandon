=== Traveler ↔︎ Bókun Sync Pro ===
Contributors: OEM
Requires at least: 5.8
Tested up to: 6.7
Requires PHP: 7.4
Stable tag: 2.0.3
License: GPLv2 or later

Sincronización bidireccional entre el tema Traveler y Bókun (REST v2). Compatible con API Key (Booking API) incluyendo firma HMAC y validación de webhooks.
**Esta versión añade logging extendido**: registra código, cabeceras y cuerpo de respuesta de Bókun cuando hay error.

== Cambios 2.0.3 ==
* Logging extendido en `ApiClient::parse()` (código, cabeceras, cuerpo y payload enviado).
* Logs de fallo detallados en `Sync::push_to_bokun()`.
* Ajustes menores de robustez en payload.

2025-10-15
