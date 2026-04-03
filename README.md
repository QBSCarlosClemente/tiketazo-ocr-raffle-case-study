# 🎟️ Tiketazo — Gestión de Rifas con Validación OCR

> **Case Study** · Arquitectura serverless con OCR y motor antifraude. No contiene código fuente por razones de confidencialidad.

![Status](https://img.shields.io/badge/Status-En_Producción-brightgreen)
![Industry](https://img.shields.io/badge/Industry-Retail_·_Promociones-blue)
![Stack](https://img.shields.io/badge/Stack-Next.js_·_Azure_Functions_·_AI_Doc_Intelligence-orange)
![Cost](https://img.shields.io/badge/Costo_Operativo-<$15_USD/mes-green)

---

## El Problema

Cafetería con programa de rifas para fidelización de clientes:

- **POS existente no captura datos** del cliente — cero base de datos para marketing
- **Validación manual de tickets** lenta, propensa a fraude y errores
- **Sorteos sin trazabilidad** ni transparencia — desconfianza de participantes
- **Imposibilidad de reutilizar** el sistema para diferentes campañas

## La Solución

Sistema 100% serverless con OCR automático vía Azure AI Document Intelligence, motor antifraude con hash perceptual y sorteos auditables con RNG criptográfico.

### Alcance
- **6 módulos** · Web App serverless · OCR + Antifraude + Sorteo auditable

---

## Arquitectura Serverless

```
┌─────────────────────────────────────────────────────────┐
│                CLIENTE (Next.js SSR)                     │
│  1. Escanea rifa    2. Captura foto    3. Registra datos│
│     desde celular      del ticket         nombre/tel    │
└──────────────────────────┬──────────────────────────────┘
                           │ HTTPS
┌──────────────────────────▼──────────────────────────────┐
│               AZURE FUNCTIONS (Serverless)               │
│                                                          │
│  ┌──────────────┐    ┌───────────────┐    ┌───────────┐│
│  │  Registration │───▶│   OCR Engine  │───▶│ Antifraude││
│  │   Function    │    │  (AI Doc Int) │    │  (Hash)   ││
│  └──────────────┘    └───────────────┘    └─────┬─────┘│
│                                                  │      │
│  ┌──────────────┐    ┌───────────────┐          │      │
│  │   Sorteo     │    │   Campaign    │◀─────────┘      │
│  │  (RNG Crypto)│    │   Manager     │                  │
│  └──────────────┘    └───────────────┘                  │
└──────────────────────────┬──────────────────────────────┘
                           │
┌──────────────────────────▼──────────────────────────────┐
│          PostgreSQL (Neon - Serverless DB)                │
│  ┌──────────┐ ┌──────────┐ ┌──────────┐ ┌────────────┐│
│  │Campaigns │ │ Tickets  │ │  Users   │ │  Draws     ││
│  └──────────┘ └──────────┘ └──────────┘ └────────────┘│
└─────────────────────────────────────────────────────────┘
```

### Pipeline de Procesamiento de Ticket
```
Foto del ticket
    │
    ▼
Azure AI Document Intelligence
    │ Extrae: monto, folio, fecha, negocio
    ▼
Validación de reglas
    │ ¿Monto mínimo? ¿Fecha válida? ¿Negocio correcto?
    ▼
Motor Antifraude (Hash Perceptual)
    │ ¿Duplicado? ¿Manipulado? ¿Reutilizado?
    ▼
Aprobación automática o revisión manual
    │
    ▼
Generación de boletos (1 boleto por cada $X de compra)
```

---

## Decisiones Arquitectónicas Clave

### 1. Serverless para Costo Operativo Mínimo

**Problema:** Una cafetería no puede pagar $200 USD/mes de infraestructura para un sistema de rifas.

**Decisión:** Arquitectura 100% serverless. Azure Functions se ejecutan solo cuando hay registros. Neon DB serverless escala a cero cuando no hay tráfico.

**Resultado:** Costo operativo menor a $15 USD/mes para ~100 tickets semanales. El cliente paga menos que una línea telefónica.

### 2. OCR con Azure AI Document Intelligence

**Problema:** Capturar manualmente monto, folio y fecha de cada ticket es lento y propenso a errores.

**Decisión:** El cliente toma foto del ticket con su celular. Azure AI Document Intelligence extrae los campos automáticamente. Solo los casos donde la confianza del OCR es baja van a revisión manual.

**Accuracy:** ~92% de tickets procesados sin intervención humana.

### 3. Motor Antifraude con Hash Perceptual

**Problema:** Participantes intentan registrar el mismo ticket múltiples veces, o manipular fotos de tickets.

**Decisión:** Cada imagen se convierte en un hash perceptual (pHash). Al registrar un nuevo ticket, se compara contra todos los hashes existentes. Similitud > 85% = ticket duplicado/manipulado.

**Diferencia con hash criptográfico:** pHash detecta variaciones de la misma imagen (rotada, recortada, con diferente iluminación). MD5/SHA solo detecta archivos idénticos bit a bit.

### 4. Sorteo Auditable con RNG Criptográfico

**Problema:** "La rifa está arreglada" — desconfianza natural de los participantes.

**Decisión:** Proceso de sorteo completamente auditable:
1. Base de participantes se congela (snapshot inmutable)
2. Se genera número aleatorio con `crypto.getRandomValues()` (RNG criptográfico)
3. Se registra seed, timestamp, participantes elegibles y ganador
4. Cualquier persona puede verificar el resultado con los datos del registro

---

## Impacto de Negocio

| Métrica | Resultado |
|---------|-----------|
| Validación de tickets | Automática al 92% — solo 8% requiere revisión |
| Fraude detectado | Hash perceptual bloquea duplicados y manipulaciones |
| Base de clientes | Cada participación genera registro para marketing |
| Costo operativo | < $15 USD/mes (serverless) |
| Tiempo de registro | < 30 segundos desde el celular del cliente |

### Escalabilidad
Sistema diseñado como multi-campaign: diferentes reglas, premios y fechas por campaña. Reutilizable para cualquier negocio retail con tickets de compra.

---

## Autor

**Carlos Clemente Olivares**
Senior Software Engineer | IT/OT Integration Specialist

[![LinkedIn](https://img.shields.io/badge/LinkedIn-Carlos_Clemente-0A66C2?style=flat&logo=linkedin)](https://www.linkedin.com/in/carlosclemente-qbs/)
