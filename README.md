# 🏦 Arquitectura de Integración: Modernización Bancaria

Bienvenido al repositorio de la propuesta arquitectónica para la modernización de sistemas bancarios. Este diseño aborda la transición segura y escalable desde un Core Tradicional hacia una estrategia de coexistencia con un Core Digital (SaaS), garantizando alta disponibilidad y cumplimiento normativo.

📄 **[Descargar Documento PDF Oficial](./Propuesta_Arquitectura_Bancaria.pdf)** *(Reemplaza con el nombre exacto de tu PDF)*

---

## 🎯 Resumen Ejecutivo

La solución propone una arquitectura de integración basada en **Microservicios y Event-Driven Architecture (EDA)** desplegada íntegramente en Microsoft Azure. Permite procesar picos de hasta 5 millones de usuarios concurrentes mediante la separación de responsabilidades (CQRS), orquestación de sagas para transacciones distribuidas y protección del sistema legacy a través de colas de eventos (Throttling).

## 🛠 Stack Tecnológico y Patrones

* **Cloud Provider:** Microsoft Azure (AKS, API Management, Event Hubs, Cosmos DB).
* **Capa de Integración (Microservicios):** Java y Spring Boot (Core Router, ACL, Saga Orchestrators).
* **Mensajería y Eventos:** Azure Event Hubs (Kafka protocol) para alta concurrencia y Change Data Capture (CDC).
* **Orquestación y Tolerancia a Fallos:** Kubernetes (AKS) con escalado automático (HPA/KEDA).
* **Observabilidad y Seguridad:** OpenTelemetry para trazas distribuidas y Azure Key Vault para gestión de cifrado.

---

## 📐 Diagrama de Contexto (C4 - Nivel 1)

El siguiente diagrama ilustra la interacción de alto nivel entre los clientes, los sistemas satélites y la plataforma de integración multicore.

```mermaid
C4Context
title Nivel 1: Contexto del Sistema Bancario Modernizado
Person(customer, "Cliente", "Banca Web y Móvil")
System_Ext(satelites, "Sistemas Satélites", "Cajeros, Ventanillas (Inmodificables)")
System_Ext(fintech, "Terceros / Open Finance", "Fintechs autorizadas")

System_Boundary(azure_cloud, "Plataforma Azure") {
    System(api_platform, "Capa de Integración y APIs", "Gestión de tráfico y orquestación")
    System(mambu, "Core Digital (Mambu)", "Cuentas digitales y préstamos")
    System(core_legacy, "Core Propio", "Cuentas tradicionales y contabilidad")
}

Rel(customer, api_platform, "Opera vía", "HTTPS/REST")
Rel(satelites, api_platform, "Consultan", "REST/SOAP (Formato Legacy)")
Rel(fintech, api_platform, "Consumen", "API Open Finance (OIDC)")
Rel(api_platform, mambu, "Transacciona", "REST API")
Rel(api_platform, core_legacy, "Sincroniza", "ExpressRoute")