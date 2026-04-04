# 🎟️ Tiketazo — Gestión de Rifas con Validación OCR

> **Case Study** · Arquitectura serverless con OCR y motor antifraude. No contiene código fuente por razones de confidencialidad.

![Status](https://img.shields.io/badge/Status-En_Producción-brightgreen)
![Industry](https://img.shields.io/badge/Industry-Retail_·_Promociones-blue)
![Stack](https://img.shields.io/badge/Stack-Next.js_·_Azure_Functions_·_AI_Doc_Intelligence-orange)
![Cost](https://img.shields.io/badge/Costo_Operativo-<$15_USD/mes-green)

---

## El Problema

Cafetería con programa de rifas para fidelización:

- **POS existente no captura datos** del cliente — cero base de datos para marketing
- **Validación manual de tickets** lenta, propensa a fraude y errores
- **Sorteos sin trazabilidad** ni transparencia
- **Imposibilidad de reutilizar** el sistema para diferentes campañas

## La Solución

Sistema 100% serverless con OCR automático vía Azure AI Document Intelligence, motor antifraude con hash perceptual y sorteos auditables con RNG criptográfico.

### Alcance
- **6 módulos** · Web App serverless · OCR + Antifraude + Sorteo auditable

---

## Arquitectura Serverless

```mermaid
graph TB
    subgraph "📱 Cliente — Next.js SSR"
        REG["Registro<br/>de Rifa"]
        PHOTO["📸 Captura<br/>foto ticket"]
        STATUS["Consulta<br/>de estado"]
    end

    subgraph "⚡ Azure Functions — Serverless"
        FN_REG["Registration<br/>Function"]
        FN_OCR["OCR Engine<br/>AI Doc Intelligence"]
        FN_FRAUD["Antifraude<br/>pHash"]
        FN_DRAW["Sorteo<br/>RNG Crypto"]
        FN_CAMP["Campaign<br/>Manager"]
    end

    subgraph "🔗 Azure AI"
        AI["Azure AI<br/>Document<br/>Intelligence"]
    end

    subgraph "💾 Datos"
        PG[("PostgreSQL<br/>Neon Serverless")]
        BLOB["Azure Blob<br/>Storage 📸"]
    end

    REG --> FN_REG
    PHOTO --> FN_REG
    FN_REG --> FN_OCR
    FN_OCR --> AI
    AI --> FN_OCR
    FN_OCR --> FN_FRAUD
    FN_FRAUD -->|"✅ Válido"| PG
    FN_FRAUD -->|"❌ Fraude"| FN_REG
    FN_REG --> BLOB
    FN_DRAW --> PG
    FN_CAMP --> PG
    STATUS --> PG

    style REG fill:#1e293b,stroke:#f97316,color:#f1f5f9
    style PHOTO fill:#1e293b,stroke:#f97316,color:#f1f5f9
    style STATUS fill:#1e293b,stroke:#f97316,color:#f1f5f9
    style FN_REG fill:#334155,stroke:#38bdf8,color:#f1f5f9
    style FN_OCR fill:#334155,stroke:#a855f7,color:#f1f5f9
    style FN_FRAUD fill:#334155,stroke:#ef4444,color:#f1f5f9
    style FN_DRAW fill:#334155,stroke:#22c55e,color:#f1f5f9
    style FN_CAMP fill:#334155,stroke:#38bdf8,color:#f1f5f9
    style AI fill:#7c3aed,stroke:#a855f7,color:#f1f5f9
    style PG fill:#44403c,stroke:#f97316,color:#f1f5f9
    style BLOB fill:#44403c,stroke:#f97316,color:#f1f5f9
```

---

## Pipeline de Procesamiento

```mermaid
sequenceDiagram
    participant U as 📱 Cliente
    participant API as ⚡ Azure Function
    participant OCR as 🧠 AI Doc Intelligence
    participant FRAUD as 🔒 Antifraude
    participant DB as 💾 PostgreSQL

    U->>API: Foto del ticket + datos personales
    API->>OCR: Procesar imagen

    OCR-->>API: monto: $150, folio: 8847, fecha: 03/04

    API->>API: ¿Monto mínimo? ¿Fecha válida?
    
    API->>FRAUD: Verificar hash perceptual
    
    alt Ticket duplicado/manipulado
        FRAUD-->>API: ❌ Similitud > 85%
        API-->>U: ❌ Ticket rechazado
    else Ticket válido
        FRAUD-->>API: ✅ Ticket único
        API->>DB: Crear participación + boletos
        API-->>U: ✅ Boleto #1004 generado
    end
```

---

## Decisiones Arquitectónicas Clave

### 1. Serverless para Costo Operativo Mínimo

**Problema:** Una cafetería no puede pagar $200 USD/mes de infraestructura.

**Decisión:** Arquitectura 100% serverless. Azure Functions se ejecutan solo cuando hay registros. Neon DB serverless escala a cero.

**Resultado:** Costo operativo menor a **$15 USD/mes** para ~100 tickets semanales.

### 2. Motor Antifraude con Hash Perceptual

```mermaid
graph LR
    IMG["📸 Imagen<br/>nueva"] --> HASH["Calcular<br/>pHash"]
    HASH --> COMPARE{"Comparar vs<br/>todos los hashes<br/>existentes"}
    COMPARE -->|"Similitud < 85%"| OK["✅ Ticket<br/>único"]
    COMPARE -->|"Similitud ≥ 85%"| FRAUD["❌ Duplicado<br/>detectado"]

    OK --> REGISTER["Registrar<br/>participación"]
    FRAUD --> REJECT["Rechazar<br/>+ log"]

    style OK fill:#22c55e,stroke:#16a34a,color:#fff
    style FRAUD fill:#ef4444,stroke:#dc2626,color:#fff
    style HASH fill:#7c3aed,stroke:#a855f7,color:#f1f5f9
```

**Diferencia clave:** pHash detecta variaciones de la misma imagen (rotada, recortada, diferente iluminación). Un hash criptográfico (MD5/SHA) solo detecta archivos bit-a-bit idénticos.

### 3. Sorteo Auditable con RNG Criptográfico

Proceso completamente auditable: base congelada (snapshot inmutable), número aleatorio con `crypto.getRandomValues()`, registro completo del proceso verificable por cualquier persona.

### 4. OCR con Azure AI Document Intelligence

Accuracy de ~92% de tickets procesados sin intervención humana. Solo los casos donde la confianza del OCR es baja van a revisión manual.

---

## Impacto de Negocio

| Métrica | Resultado |
|---------|-----------|
| Validación automática | 92% sin intervención humana |
| Fraude detectado | pHash bloquea duplicados y manipulaciones |
| Base de clientes | Cada participación genera registro para marketing |
| Costo operativo | < $15 USD/mes (serverless) |
| Tiempo de registro | < 30 segundos desde el celular |

---

## Lecciones Aprendidas

1. **Serverless es ideal para cargas impredecibles**: Una rifa puede tener 5 registros o 500 en un día. Pay-per-execution elimina el desperdicio.
2. **La confianza en el sorteo importa más que el premio**: Invertir en un proceso auditable generó más participación que aumentar el premio.
3. **pHash > comparación visual humana**: El motor detecta manipulaciones que un humano no vería.

---

## Autor

**Carlos Clemente Olivares**
Senior Software Engineer | IT/OT Integration Specialist

[![LinkedIn](https://img.shields.io/badge/LinkedIn-Carlos_Clemente-0A66C2?style=flat&logo=linkedin)](https://www.linkedin.com/in/carlosclemente-qbs/)
