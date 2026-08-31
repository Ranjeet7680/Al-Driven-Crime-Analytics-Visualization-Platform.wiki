# ☁️ Chapter 24: Zoho Catalyst Cloud Infrastructure & 11-Engine QuickML Suite

## 📌 1. Cloud Architecture Overview

In addition to its zero-backend client-side execution capability, **CrimeScope AI 2.0** provides end-to-end cloud orchestration via **Zoho Catalyst Enterprise Serverless & CloudScale Infrastructure**.

The platform is integrated with Zoho Catalyst to deliver:
1. **Serverless Microservice Functions**: Python 3.11/3.13 basic and advanced I/O functions executing on-demand tactical workloads.
2. **Catalyst AppSail Containerized Service**: Direct web service hosting for CrimeScope AI via custom startup routines and high-speed port routing.
3. **QuickML Custom Machine Learning Inference**: Automated multi-horizon predictions with model explainability (SHAP factor attribution).
4. **Zia AI Biometric & Multimedia Intelligence**: Face analytics, OCR document scanning, object recognition, explicit content moderation, and multi-speaker text-to-speech.

```
┌─────────────────────────────────────────────────────────────────────────────┐
│                      CRIMESCOPE AI 2.0 - ZOHO CATALYST ARCHITECTURE         │
├─────────────────────────────────────────────────────────────────────────────┤
│                                                                             │
│  [ Web & App Client ]                                                       │
│          │                                                                  │
│          ├──► [ Zoho Catalyst AppSail ] ── (Service: KGF / Port 9000)       │
│          │        └── Live URL: https://kgf-*.catalystappsail.in            │
│          │                                                                  │
│          ├──► [ Catalyst Serverless Functions ] ── (Function: KH / Python)  │
│          │        └── Live Endpoint: /server/KH/execute                     │
│          │                                                                  │
│          └──► [ Unified ML Intelligence Service ] (CatalystMLUnifiedService) │
│                   │                                                         │
│                   ├── 1. Zia Face Analytics                                  │
│                   ├── 2. Zia OCR (Multi-Lingual Text Extraction)            │
│                   ├── 3. Zia Face Comparison & Verification                 │
│                   ├── 4. Zia Image Moderation                               │
│                   ├── 5. Zia Object Detection                               │
│                   ├── 6. Zia Barcode & QR Scanner                           │
│                   ├── 7. Zia NLP & Sentiment Analytics                      │
│                   ├── 8. QuickML VLM (Qwen 3.6 - 35B Multimodal)            │
│                   ├── 9. QuickML GLM-4.7-Flash LLM (30B MoE Agent Calling)  │
│                   ├── 10. QuickML Zia TTS (English, Hindi, Kannada Speech)  │
│                   └── 11. QuickML Custom Crime Prediction & XAI Engine       │
│                                                                             │
└─────────────────────────────────────────────────────────────────────────────┘
```

---

## ⚡ 2. Serverless Function (`KH`)

The `KH` function is a production-grade **Catalyst Basic I/O** serverless function engineered for low-latency backend execution.

- **Project Name:** `CrimeGPT`
- **Project ID:** `42969000000023001`
- **Catalyst Organization:** `Ranjeet (60072891766)`
- **Environment:** `Development`
- **Runtime Stack:** `Python 3.11`
- **Live Endpoint:**
  ```http
  POST https://crimegpt-60072891766.development.catalystserverless.in/server/KH/execute
  ```

### Function Implementation (`functions/KH/main.py`)
```python
def handler(context, basicio):
    basicio.write('Hello from main.py')
    name = basicio.get_argument('name')
    if name:
        basicio.write(f', welcome {name}!')

    context.log('Successfully executed basicio function KH')
    context.close()
```

---

## 🚢 3. Catalyst AppSail Deployment (`KGF`)

The CrimeScope AI 2.0 command center is deployed as a standalone containerized web application on **Zoho Catalyst AppSail**:

- **Service Name:** `KGF`
- **Runtime Stack:** `Python 3.13` (Catalyst-Managed Runtime)
- **Listen Port:** `9000` (Bound to `0.0.0.0` via `X_ZOHO_CATALYST_LISTEN_PORT`)
- **Startup Command:** `python server.py`
- **Live URL:** `https://kgf-50042729275.development.catalystappsail.in`

---

## 🔬 4. The 11-Engine Catalyst ML Suite (`CatalystMLUnifiedService.java`)

`CatalystMLUnifiedService.java` unites 11 specialized AI/ML intelligence engines under a single, cohesive Java SDK interface:

| Engine | Name | Capabilities & Protocols |
| :---: | :--- | :--- |
| **01** | **Face Analytics** | Age estimation, gender classification, dominant emotion detection, facial landmarks. |
| **02** | **Optical Character Recognition (OCR)** | Multilingual text extraction from evidence documents (`eng,tam,kan`). |
| **03** | **Face Comparison & Verification** | Biometric mugshot matching against CCTV snapshots with match score confidence. |
| **04** | **Image Moderation** | Explicit content screening and violence detection for evidence intake safety. |
| **05** | **Object Detection** | Identifying vehicles, weapons, and contraband items with bounding box coordinates. |
| **06** | **Barcode & QR Scanner** | Decoding 1D/2D barcodes, evidence tags, and tracking labels. |
| **07** | **Text Analytics & NLP** | Keyword extraction, Named Entity Recognition (NER), sentiment classification. |
| **08** | **QuickML Vision Language Model (VLM)** | Qwen 3.6 (35B) multimodal visual question answering and structured JSON extraction. |
| **09** | **QuickML GLM-4.7-Flash LLM** | 30B MoE reasoning engine with function calling, 200k token context, deep thinking. |
| **10** | **QuickML Zia Speech Synthesis (TTS)** | Multilingual voice generation (English, Hindi, Kannada) with custom emotions and speeds. |
| **11** | **QuickML Custom Crime Prediction & XAI** | Multi-horizon risk inference and automated SHAP feature attribution (`explainModel=true`). |

### QuickML Predict & Explainability Endpoint Integration
```java
public String predictCrimeWithQuickML(
    String authToken, 
    String endpointKey, 
    String catalystOrg, 
    String environment, 
    JSONObject inputFeatures, 
    boolean explainModel
) throws Exception
```

**Configured Endpoint & Headers:**
- **URL:** `https://api.catalyst.zoho.in/quickml/v1/project/42969000000023001/endpoints/predict?explainModel=true`
- **Method:** `POST`
- **Headers:**
  - `X-QUICKML-ENDPOINT-KEY`: `23ef9e31f307a005bba25397c8cd7bdaf17a8198f9ed8be35e7393d44359a0cbe358374638ef4afd527d8fe9288fc045`
  - `Authorization`: `Zoho-oauthtoken <access-token>`
  - `CATALYST-ORG`: `60072891766`
  - `Environment`: `Development`
