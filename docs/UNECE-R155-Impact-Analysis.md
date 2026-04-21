---
tags: [gaia-workshop, impact-analysis, traceability, UNECE-R155]
date: 2026-04-21
---

# UNECE Regulation No.155 - Impact Analysis

> **Fråga:** Which function and design requirements will get affected if the legal requirement "UNECE Regulation No.155" gets removed?

## Subgraph

```mermaid
graph TD
    subgraph "Stakeholder Level"
        STK["Stakeholder_Req<br/>Anti theft system<br/>x0400000000037445"]
    end

    subgraph "Legal Level"
        UNECE["Legal_Requirement<br/>UNECE Regulation No.155<br/>x04000000000384CF"]
        ISO21434["Legal_Requirement<br/>ISO-SAE 21434<br/>x04000000000384D4"]
        ISO26262["Legal_Requirement<br/>ISO 26262<br/>x04000000000384D8"]
        FMVSS["Legal_Requirement<br/>FMVSS No.114<br/>x04000000000384DC"]
    end

    subgraph "Trace Bridges"
        RTI_UNECE["Req_Trace_Item<br/>UNECE Regulation No.155<br/>x0400000000038550"]
        RTI_ATS["Req_Trace_Item<br/>Anti theft system<br/>x0400000000038547"]
        RTI_ES["Req_Trace_Item<br/>Engine start-stop<br/>x0400000000039045"]
    end

    subgraph "Function Level"
        FR["Function_Requirement<br/>Engine start-stop<br/>x04000000000384E2"]
    end

    subgraph "Design Level"
        DR1["Design_Requirement<br/>Key authentication before engine start<br/>x040000000003926F"]
        DR2["Design_Requirement<br/>Engine stop on key removal<br/>x0400000000039273"]
    end

    subgraph "Test Level"
        TC1["Test_Case<br/>Engine start-stop Test Case<br/>x0400000000038E3D"]
        TC2["Test_Case<br/>Key auth before engine start Test Case<br/>x0400000000038E75"]
        TC3["Test_Case<br/>Engine stop on key removal Test Case<br/>x0400000000038E7A"]
    end

    UNECE -->|Traced_from| RTI_UNECE
    RTI_UNECE -->|Specified_Requirement| FR

    STK -->|Traced_from| RTI_ATS
    RTI_ATS -->|Specified_Requirement| FR

    FR -->|Traced_from| RTI_ES
    RTI_ES -->|Specified_Requirement| DR1
    RTI_ES -->|Specified_Requirement| DR2

    TC1 -.->|Test_Case_Requirement| FR
    TC2 -.->|Test_Case_Requirement| DR1
    TC3 -.->|Test_Case_Requirement| DR2

    ISO21434 ~~~ UNECE
    ISO26262 ~~~ UNECE
    FMVSS ~~~ UNECE

    style UNECE fill:#ef4444,color:#fff,stroke:#b91c1c,stroke-width:3px
    style FR fill:#3b82f6,color:#fff
    style DR1 fill:#22c55e,color:#fff
    style DR2 fill:#22c55e,color:#fff
    style TC1 fill:#a855f7,color:#fff
    style TC2 fill:#a855f7,color:#fff
    style TC3 fill:#a855f7,color:#fff
    style STK fill:#f59e0b,color:#fff
    style ISO21434 fill:#6b7280,color:#fff
    style ISO26262 fill:#6b7280,color:#fff
    style FMVSS fill:#6b7280,color:#fff
    style RTI_UNECE fill:#94a3b8,color:#fff
    style RTI_ATS fill:#94a3b8,color:#fff
    style RTI_ES fill:#94a3b8,color:#fff
```

## Färgkodning

| Färg | Betydelse |
|---|---|
| Röd | Legal Requirement som tas bort (UNECE R155) |
| Gul | Stakeholder Requirement (alternativ uppströms-källa) |
| Blå | Function Requirement (påverkas direkt) |
| Grön | Design Requirements (påverkas nedströms) |
| Lila | Test Cases (verifiering som berörs) |
| Grå | Sibling Legal Requirements och Trace bridges |

## Påverkade krav

### Function Requirements (1 st)

| UID | Namn | Beskrivning |
|---|---|---|
| x04000000000384E2 | **Engine start/stop** | Immobilizer-systemet ska styra motorstart/-stopp baserat på autentisering av giltig nyckel. |

### Design Requirements (2 st)

| UID | Namn | Beskrivning |
|---|---|---|
| x040000000003926F | **Key authentication before engine start** | Om nyckelautentiserings-svar ej mottas inom N ms skickar ImobMgr Blocked till ECM. |
| x0400000000039273 | **Engine stop on key removal** | Om nyckeln tas bort eller ej detekteras i mer än N sekunder skickar ImobMgr stopp-begäran till ECM. |

### Test Cases (3 st)

| UID | Namn | Testar |
|---|---|---|
| x0400000000038E3D | **Engine start/stop Test Case** | Function Req: Engine start/stop |
| x0400000000038E75 | **Key auth before engine start Test Case** | Design Req: Key authentication |
| x0400000000038E7A | **Engine stop on key removal Test Case** | Design Req: Engine stop on key removal |

## Analys

**Direkt påverkan:** Om UNECE R155 tas bort förlorar funktionskravet Engine start/stop sin regulatoriska cybersecurity-förankring via den direkta spårningskedjan.

**Alternativ uppströms-källa:** Funktionskravet är INTE ensamt beroende av UNECE R155. Det nås också via Stakeholder Requirement Anti theft system (x0400000000037445). Stakeholder-kravet ger en funktionell motivering oberoende av regulatorik.

**Sibling Legal Requirements:** Tre andra Legal Requirements finns i samma grupp (ISO/SAE 21434, ISO 26262, FMVSS No.114). Dessa har egna spårningskedjor och påverkas INTE direkt av att UNECE R155 tas bort, men de delar kontext med immobilizer-systemet.

**Gap som uppstår:** Den cybersecurity-specifika regulatoriska spårbarheten (UNECE R155 till cybersecurity measures) försvinner.

**Test-påverkan:** Tre testfall täcker de påverkade kraven. Testfallen själva påverkas inte funktionellt, men deras regulatoriska motivering försvagas.
