# 🛡️ Proyecto Sesión 1: Arquitectura Segura y Flujo de Datos

Repositorio oficial del equipo para el desarrollo de la asignación práctica basada en el **AWS Well-Architected Framework (Pilar de Seguridad)** y el modelado de amenazas mediante **Diagramas de Flujo de Datos (DFD)**.

---

## 👥 Integrantes del Equipo
* Leonel Contreras
* Nabil Tabel

---

## 📑 1. Análisis del Pilar de Seguridad (AWS)

El pilar de seguridad trata la capacidad de proteger datos, sistemas y activos aprovechando las tecnologías de nube. Sus principios de diseño parten de la **defensa en profundidad**: ningún control aislado es suficiente, por lo que se combinan controles en cada capa y se automatizan.

### 1.1 Principios de diseño

| Principio | Implicación técnica |
|---|---|
| Base sólida de identidad | Mínimo privilegio, separación de funciones e identidad centralizada |
| Trazabilidad | Monitoreo, auditoría y alertas en tiempo real |
| Seguridad en todas las capas | Controles en borde, VPC, balanceador, cómputo, sistema operativo, aplicación y código |
| Automatización | Controles definidos como código y versionados |
| Protección de datos | Clasificación, cifrado, tokenización y control de acceso |
| Alejar a las personas de los datos | Menos acceso y procesamiento manual |
| Preparación ante eventos | Procedimientos de respuesta, simulaciones y automatización |

### 1.2 Gestión de Identidades y Accesos (IAM)
* **Control:** acceso federado con IAM Identity Center y roles con credenciales temporales para las cargas de trabajo.
* **Privilegios:** políticas de mínimo privilegio, MFA obligatorio y revisión periódica con IAM Access Analyzer.
* **Riesgo que mitiga:** robo o abuso de credenciales de larga duración.

### 1.3 Detección y Respuesta a Incidentes
* **Registro:** AWS CloudTrail (llamadas a la API), VPC Flow Logs (tráfico) y Amazon CloudWatch (métricas y logs).
* **Detección:** Amazon GuardDuty para actividad anómala y AWS Security Hub para centralizar hallazgos.
* **Respuesta:** automatización con Amazon EventBridge y AWS Lambda, con un plan que cubra contención, erradicación y recuperación.

### 1.4 Protección de Datos (en tránsito y en reposo)
* **Clasificación:** público, interno, confidencial y restringido. Amazon Macie ayuda a descubrir datos sensibles en S3.
* **En reposo:** cifrado con AWS KMS en S3, EBS y RDS.
* **En tránsito:** TLS 1.2 o superior, con certificados gestionados por AWS Certificate Manager.
* **Secretos:** AWS Secrets Manager, nunca en el código ni en el repositorio.

### 1.5 Seguridad de la Infraestructura
* **Aislamiento:** VPC con subredes públicas y privadas. La base de datos no tiene acceso desde Internet.
* **Perímetro:** AWS WAF y AWS Shield en el borde.
* **Segmentación:** grupos de seguridad que solo permiten el tráfico necesario entre capas.

---

## 📊 2. Diagrama de Flujo de Datos (DFD) y Límites de Confianza

> Arquitectura de ejemplo: una aplicación web de tres capas. Debe ajustarse al sistema real del proyecto.

```mermaid
flowchart LR
    U[Usuario]
    subgraph TB1["Límite 1: Borde de AWS"]
        W(("CloudFront + WAF"))
    end
    subgraph TB2["Límite 2: VPC, subred pública"]
        L(("Balanceador ALB"))
    end
    subgraph TB3["Límite 3: VPC, subred privada de aplicación"]
        A(("Aplicación"))
    end
    subgraph TB4["Límite 4: VPC, subred privada de datos"]
        D[("Base de datos RDS")]
    end

    U -->|"F1: HTTPS"| W
    W -->|"F2: HTTPS"| L
    L -->|"F3: HTTPS"| A
    A -->|"F4: SQL sobre TLS"| D
    D -->|"F5: resultados"| A
    A -->|"F6: respuesta"| L
    L -->|"F7: respuesta"| W
    W -->|"F8: HTTPS"| U
```

### 2.1 Modelado de amenazas (STRIDE)

| Amenaza | Punto afectado | Mitigación propuesta |
|---|---|---|
| Suplantación (Spoofing) | F1 | MFA y tokens de sesión de corta duración |
| Manipulación (Tampering) | F1 a F4 | TLS y validación de entradas |
| Repudio | Aplicación | CloudTrail y logs de aplicación protegidos contra cambios |
| Divulgación de información | Base de datos | Cifrado con KMS y subred privada |
| Denegación de servicio | Borde | AWS Shield, límites de tasa en WAF y autoescalado |
| Elevación de privilegios | Aplicación | Roles de mínimo privilegio |

---

## 🔎 3. Conclusiones
* La identidad y la segmentación de red son las primeras barreras, y deben complementarse con cifrado y detección.
* Cada cruce de un límite de confianza requiere autenticar, autorizar, cifrar y registrar.
* Definir la infraestructura como código permite revisar los controles y repetirlos de forma consistente.

---

## 📚 Referencias
* [Pilar de seguridad](https://docs.aws.amazon.com/es_es/wellarchitected/latest/framework/security.html)
* [Principios de diseño](https://docs.aws.amazon.com/es_es/wellarchitected/latest/framework/sec-design.html)
