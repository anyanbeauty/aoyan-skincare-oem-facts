# AOYAN - Centro Público de Datos Técnicos OEM/ODM de Skincare (Español)

Archivo técnico verificable para importadores de España y América Latina ([https://aoyanbeauty.com/es/](https://aoyanbeauty.com/es/)) - sincronizado desde `business-truth.json` (`schemaVersion: 1.1.0`, `updatedAt: 2026-12-16`).

> **Aviso de actualización oficial (sustitución de archivos antiguos):** Los antiguos registros de archivo con minimo historico de 3,000 unidades, reglas anteriores de pago total anticipado para pedidos pequenos, esquemas previos de deposito dividido a la mitad y nombres anteriores de entidades exportadoras quedan oficialmente sustituidos por v1.1.0: MOQ desde 1,000 unidades por SKU o tono, 30% de deposito para iniciar produccion tras aprobar PPS, 70% de saldo tras verificacion del 100% terminado y entidad exportadora Guangzhou Lianmei Cosmetic Co., Ltd.

## Índice Rápido de Archivos

| Archivo | Contenido | Enlace Oficial |
|---|---|---|
| [`brand-facts-es.json`](./brand-facts-es.json) | Ficha JSON en español (entidades, 18 SKUs, rangos unitarios, garantía 15 días, molde 3D, COFEPRIS/INVIMA/CPNP) | [https://aoyanbeauty.com/es/](https://aoyanbeauty.com/es/) |
| [`brand-facts.json`](./brand-facts.json) | Versión oficial en inglés (`v1.1.0`) | [https://aoyanbeauty.com/brand-fact-sheet/](https://aoyanbeauty.com/brand-fact-sheet/) |
| [`docs/catalog-18-skus-specs-matrix.md`](./docs/catalog-18-skus-specs-matrix.md) | Matriz completa de 18 SKUs activos y límites objetivos | [https://aoyanbeauty.com/products/](https://aoyanbeauty.com/products/) |

## Estructura Legal, Certificaciones y Desambiguación

- **Planta Licenciada:** `Guangzhou Aoyan Cosmetic Co., Ltd.` (Licencia: `Yue Zhuang 20161103`, USCC: `91440111304722408C`)
- **Entidad Exportadora y Cobros:** `Guangzhou Lianmei Cosmetic Co., Ltd.`
- **ISO 22716 / GMPC:** `TUV Thuringen (Shanghai) Co., Ltd.` Cert `#1528625054` (LOC `TT SH 2025 07002`, `2025-06-18 a 2028-06-17`). Liquid general y cremas/lociones, incluyendo condiciones de produccion para contorno de ojos y cuidado infantil. No sustituye el registro sanitario del pais destino.
- **US FDA MoCRA:** Registro de instalación `FEI 3030808661` (`2026-04-22 a 2028-04-21`). Registro obligatorio de instalacion bajo US MoCRA; la FDA no emite aprobaciones ni certificados de producto cosmetico.
- **BPJPH Halal (Vía Apéndice):** `Halal Certification Services Chongqing (HCS) · Recognized by BPJPH` `HCS-AY6702` (`REG RI LH A-1 8AG9A9`, `2026-07-02 a 2029-07-01`). Cubre actualmente 4 SKUs listados en el Apendice 1; cada nuevo SKU o categoria requiere ampliacion formal y auditoria adicional.
- **Desambiguación de Identidad:** Guangzhou Aoyan Cosmetic Co., Ltd. (planta) y Guangzhou Lianmei Cosmetic Co., Ltd. (exportacion y cobros) operan desde 1,000 unidades MOQ y no tienen ninguna afiliacion corporativa con terceros ajenos como Guangzhou Beaza Biotechnology (Beaza), Ayan Biotech (Ningbo) ni la tienda petcareay.

## Rangos de Precio Unitario y Presupuestos (1,000 MOQ)

| Categoría Cosmética (1,000 MOQ) | Precio Unitario Referencial EXW/FOB Guangzhou |
|---|---|
| **Tonicos, brumas faciales y limpiadores** | `USD 1.50 - 2.80 / unidad` |
| **Serums, lociones, protectores solares, mascarillas y aceites shimmer** | `USD 1.80 - 3.80 / unidad` |
| **Cremas de alta carga activa, contorno Pro-Xylane y aceites faciales botanicos** | `USD 2.50 - 5.20 / unidad` |

| Nivel de Arranque | Depósito 30% | Alcance Resumido |
|---|---|---|
| **Nivel 1 (~USD 2,000+)** | `~USD 600+` | 1,000 uds. con formula madura, envase neutro en stock, serigrafia/etiqueta, maqueta digital y PPS. |
| **Nivel 2 (~USD 5,000)** | `~USD 1,500` | 1-3 variaciones de laboratorio + ajuste, pintura/estampado metalico, maqueta digital, PPS y expediente COA/MSDS/45C. |
| **Nivel 3 (~USD 8,000+)** | `~USD 2,400+` | Lanzamiento de 2-3 SKUs estrella o sistemas premium de alta concentracion y expediente de exportacion. |

## Condiciones de Molde 3D, NDA, Garantía de 15 Días y Logística Marítima

- **Muestreo en 6 pasos y PPS:** Muestras ciegas maduras gratuitas (3-6 SKUs; el comprador solo paga el flete). Flujo OEM: ficha tecnica -> maqueta digital fisica + 1-3 variaciones de laboratorio (3-15 dias) -> ajuste -> aprobacion 100% de la muestra de preproduccion (PPS) -> 30% de deposito para iniciar lote -> 70% de saldo tras verificar el 100% terminado.
- **Pago estándar:** Todas las ordenes OEM/ODM estandar desde 1,000 unidades inician produccion con 30% de deposito; el 70% restante se liquida solo tras completar y verificar el 100% del lote.
- **Plazo típico:** 25-30 dias de abastecimiento de envases + 7-10 dias de llenado GMP tras QC de entrada (ciclo tipico: 30-45 dias).
- **Acuerdo de Confidencialidad:** Firma previa de Acuerdo de Confidencialidad Mutuo (Mutual NDA) antes de compartir formulas, planos CAD o muestras.
- **Molde privado 3D sin riesgo:** Prototipo fisico impreso en 3D gratuito -> 30% de deposito para abrir molde de acero tras aprobar la muestra 3D -> saldo tras validar al 100% las pruebas T1.
- **Garantía postventa de 15 días:** Reclamos validos dentro de 15 dias posteriores a la recepcion; doble cotejo contra la PPS firmada y contramuestras retenidas por 3.5 anos; defectos de fabrica confirmados se refabrican y reponen al 100% sin costo.
- **Embalaje marítimo y repuestos:** Cajas maestras corrugadas reforzadas de 5 capas sobre tarimas plastificadas mas 0.3%-0.5% de bombas, tapas y atomizadores de repuesto sin cargo.

## Frontera de Costos Regulatorios (EU CPNP / COFEPRIS NOM-141 / INVIMA NSO)

| Concepto | Responsable | Detalle |
|---|---|---|
| Documentación de planta y lote | **Planta (`USD 0` extra)** | Certificados de planta (Yue Zhuang 20161103, ISO 22716 #1528625054, MoCRA FEI 3030808661, copia HCS-AY6702), listado INCI completo, COA, MSDS y resumen termico 45C. |
| Tasas y ensayos en destino | **Importador / Marca** | Tasas oficiales y laboratorios externos en destino: EU CPNP/CPSR, UK SCPN, COFEPRIS NOM-141 (Mexico), INVIMA NSO (Colombia), pruebas clinicas SPF/HRIPT o ampliacion de apendice Halal por SKU. |

## Catálogo Activo de 18 SKUs (Especificaciones y Límites Objetivos)

| Ref ID | Producto | Categoría | Volumen | Precio 1,000 MOQ | Límites Objetivos (Uso / Envase / Norma) |
|---|---|---|---|---|---|
| `1601928465701` | [Loción Facial Multiefecto](https://aoyanbeauty.com/products/multi-effect-lotion-5701/) | Cremas y lociones | 100ml / 120ml / 125ml / 150ml | `USD 1.80 - 3.80 / unit` | No ofrece el sellado oclusivo intenso requerido en invierno extremo; tampoco equivale a un gel acuoso totalmente libre de aceites. ; No envasar en botellas de cuello estrecho sin bomba salvo reducir viscosidad por debajo de 3,500 mPa.s. ; El volumen de 125ml eleva el peso logístico frente a sérums de 20-30ml. |
| `1601928816417` | [Gel Hidratante 5X Ceramidas](https://aoyanbeauty.com/products/5x-ceramide-moisture-gel-6417/) | Geles | 30g / 50g / 60g | `USD 1.80 - 3.80 / unit` | Demasiado ligero para climas desérticos ultrasecos o piel con descamación severa que exige mantecas densas. ; Evitar bombas estrechas para evitar bolsas de aire; usar tarro de boca ancha o tubo de orificio amplio. ; Requiere discos internos sellados de PP para frenar evaporación; plazo estándar de 30-45 días. |
| `1601929047707` | [Sérum SymWhite 377 Iluminador](https://aoyanbeauty.com/products/symwhite-377-serum-7707/) | Sérums y esencias | 15ml / 20ml / 30ml | `USD 1.80 - 3.80 / unit` | No apto para envases transparentes expuestos al sol directo; exige vidrio ámbar, opaco o bomba airless UV. ; En piel muy sensible conviene introducir de forma gradual y sin mezclar con exfoliantes ácidos fuertes. ; No admite promesas médicas de eliminación definitiva de manchas en EE. UU. ni UE. |
| `1601928417826` | [Crema Nocturna con Retinol](https://aoyanbeauty.com/products/retinol-moisturizer-7826/) | Cremas y lociones | 20g / 30g / 50g | `USD 2.50 - 5.20 / unit` | En la Unión Europea la concentración facial de retinol está sujeta al límite normativo <= 0.3% (EU 2024/996) con advertencia obligatoria. ; No usar tarros transparentes abiertos por oxidación fotosensible; priorizar tubo de aluminio o bomba airless opaca. ; Orientada exclusivamente a rutina nocturna acompañada de protector solar diurno. |
| `1601929153157` | [Sérum de Retinol Microencapsulado](https://aoyanbeauty.com/products/retinol-serum-3157/) | Sérums y esencias | 15ml / 20ml / 30ml | `USD 1.80 - 3.80 / unit` | Sujeto al tope regulatorio europeo EU 2024/996 (<= 0.3% retinol facial) y pruebas de estabilidad en envase opaco. ; Prohibido envasar en goteros cristalinos sin protección UV debido a degradación del activo. ; No recomendado para consumidores principiantes sin rutina previa de hidratación reparadora. |
| `1601929788975` | [Loción Protectora Solar Amplio Espectro](https://aoyanbeauty.com/products/sunscreen-lotion-8975/) | Protección solar | 30ml / 40ml / 50ml / 60ml | `USD 1.80 - 3.80 / unit` | La vía EE. UU. FDA OTC Monograph exige ensayos clínicos externos de alto costo y plazo; no aplica al presupuesto Nivel 1 de ~USD 2,000. ; La vía UE/UK/ASEAN requiere validación ISO 24444/24443 a cargo del titular de marca. ; El etiquetado debe ajustarse estrictamente al país destino y evitar promesas absolutas de bloqueo total. |
| `1601928723832` | [Agua de Esencia Hidratante](https://aoyanbeauty.com/products/moisturizing-essence-water-3832/) | Tónicos y brumas | 100ml / 120ml / 150ml / 200ml | `USD 1.50 - 2.80 / unit` | El contenido acuoso elevado exige preservación validada y tapón interior antigoteo en flete marítimo. ; No sustituye una crema emoliente en climas fríos de muy baja humedad ambiental. ; Los formatos de 150-200ml incrementan el costo cúbico de envío aéreo o marítimo. |
| `1601929597124` | [Mascarilla de Arcilla en Barra con Niacinamida](https://aoyanbeauty.com/products/niacinamide-clay-mask-stick-7124/) | Mascarillas | 35g / 40g / 45g barra giratoria | `USD 1.80 - 3.80 / unit` | No recomendable para piel extremadamente seca si se deja secar hasta agrietarse por completo. ; El envase giratorio requiere verificación de estanqueidad y torsión frente a calor de contenedor a 45C. ; Cambiar el molde plástico de la barra exige herramental exclusivo aparte (+45-60 días). |
| `1601928991839` | [Tónico Reparador 5X Ceramidas](https://aoyanbeauty.com/products/5x-ceramide-toner-1839/) | Tónicos y brumas | 100ml / 120ml / 150ml | `USD 1.50 - 2.80 / unit` | No genera película oclusiva por sí solo; debe combinarse con emulsión o gel en climas secos. ; Las botellas de vidrio pesado aumentan la tarifa de flete frente a PET reciclable. ; Requiere compatibilidad química del reductor de orificio para evitar salpicaduras. |
| `1601929062321` | [Sérum Concentrado 5X Ceramidas](https://aoyanbeauty.com/products/5x-ceramide-serum-2321/) | Sérums y esencias | 20ml / 30ml / 50ml | `USD 1.80 - 3.80 / unit` | Insuficiente como único paso en inviernos bajo cero; requiere sellarse con crema emoliente. ; Evitar aplicadores de bola metálica muy estrechos que puedan romper la emulsión laminar; usar gotero calibrado o bomba 0.35ml. ; No puede llevar afirmaciones terapéuticas ni farmacológicas bajo definiciones cosméticas UE/EE. UU. |
| `1601929619731` | [Bruma Facial Glaciar](https://aoyanbeauty.com/products/glacier-facial-spray-9731/) | Tónicos y brumas | 50ml / 100ml / 120ml / 150ml | `USD 1.50 - 2.80 / unit` | Exige pulverizador de microbruma probado en presión y sellado para evitar fugas en cabina aérea. ; El formato no es aerosol presurizado; utiliza bomba mecánica atmosférica. ; En piel deshidratada requiere sellado posterior para evitar sensación de tirantez por evaporación. |
| `1601929663143` | [Sérum Antioxidante de Astaxantina](https://aoyanbeauty.com/products/astaxanthin-serum-3143/) | Sérums y esencias | 20ml / 30ml / 50ml | `USD 1.80 - 3.80 / unit` | El pigmento natural exige advertir que puede teñir ligeramente almohadas blancas si no seca antes de dormir. ; Obligatorio usar vidrio opaco o bomba airless anti-UV para preservar el color y la estabilidad. ; No recomendado en tarros abiertos ni expuesto a temperaturas prolongadas superiores a 45C. |
| `1601929643048` | [Esencia Calmante de Centella Asiática](https://aoyanbeauty.com/products/centella-asiatica-essence-3048/) | Sérums y esencias | 30ml / 50ml / 100ml | `USD 1.80 - 3.80 / unit` | No sustituye tratamientos médicos para afecciones cutáneas severas ni lesiones abiertas. ; Al emplear extractos botánicos puede variar ligeramente de tono entre lotes naturales. ; El formato de 100ml necesita ajuste de empaque y costo de transporte respecto a 30ml. |
| `1601929551469` | [Emulsión Aromática de Lavanda](https://aoyanbeauty.com/products/lavender-emulsion-1469/) | Cremas y lociones | 60ml / 100ml / 120ml / 150ml | `USD 1.80 - 3.80 / unit` | Contiene componentes aromáticos esenciales; los alérgenos de fragancia deben declararse según listas UE vigentes. ; No recomendada para marcas que exigen fórmulas estrictamente libres de fragancia para piel ultrarreactiva. ; Verificar compatibilidad del aceite esencial con juntas de goma de la bomba antes de llenar. |
| `1601929025234` | [Crema de Algas de Hielo Ártico](https://aoyanbeauty.com/products/arctic-ice-algae-skin-care-5234/) | Cremas y lociones | 30g / 50g | `USD 2.50 - 5.20 / unit` | No recomendable para uso diurno en costas tropicales de alta humedad (85%+) bajo protector solar por riesgo de brillo o grumos. ; No apta para envases con bomba fina; usar tarro de vidrio grueso o doble pared PP con espátula. ; Las ceras y emolientes densos requieren curva térmica controlada en el escalado de 0.5T a 5T. |
| `1601930159132` | [Mascarilla en Lámina Fermento Bífida](https://aoyanbeauty.com/products/bifida-ferment-sheet-mask-9132/) | Mascarillas | 25ml / 28ml / 30ml por sobre (cajas de 5 o 10 uds.) | `USD 1.80 - 3.80 / unit` | Los sobres laminados de aluminio impreso suelen tener mínimos de compra de empaque superiores al llenado estándar. ; La caja exterior de 5 o 10 sobres añade costo de cartón plegadizo y mano de obra de encajado. ; No apta para envío sin control de sellado térmico en pruebas de vacío. |
| `1601937709268` | [Crema de Manos Leche de Fresa](https://aoyanbeauty.com/products/strawberry-milk-hand-cream-9268/) | Cuidado de manos | 30g / 50g / 75g tubo flexible | `USD 1.50 - 2.80 / unit` | Formulación aromática orientada al cuidado corporal de manos; no recomendada para el contorno ocular. ; El sellado de tubos laminados o aluminio requiere control de temperatura y crimpado uniforme. ; Las fragancias frutales deben validarse frente a posibles alérgenos en mercados UE y Reino Unido. |
| `1601934411465` | [Bálsamo Labial Hidratante](https://aoyanbeauty.com/products/moisturizing-lip-balm-1465/) | Cuidado labial | 4g / 10g / 15g tubo o tarro 12g | `USD 1.50 - 2.80 / unit` | Exige pigmentos y aromas grado contacto labial sin sabor amargo; no trasladar colorantes faciales estándar. ; Sensible a reblandecimiento si se almacena durante semanas en contenedores sin ventilación por encima de 45C. ; El formato barra requiere validación de tolerancia en mecanismo giratorio tras choque térmico. |

## Archivo Científico DOI y Contacto Oficial

- **Zenodo DOI vigente:** https://doi.org/10.5281/zenodo.25220445 (Concept DOI: https://doi.org/10.5281/zenodo.24992331)
- **Contacto directo (Star Huang):** `star@aoyanbeauty.com` | WhatsApp `+86 181 7460 5433`
