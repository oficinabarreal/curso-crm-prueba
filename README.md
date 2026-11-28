# 🏨 CRM IA Hotelero — Curso Interactivo

Infoproducto + sistema de gestión hotelera que corre **en un celular Android, con costo $0 de infraestructura**. Incluye curso offline, instalador guiado y el CLI del CRM.

> Empezá por acá → **[`1_PASOS_AQUI.html`](./1_PASOS_AQUI.html)** (o [`index.html`](./index.html) para el curso completo)

---

## 📦 Qué contiene

| Ruta | Qué es |
| --- | --- |
| `1_PASOS_AQUI.html` | Onboarding del cliente — instalación paso a paso (F-Droid → Termux → CRM) |
| `index.html` + `curso-interactivo/` | Curso interactivo local en HTML, navegable offline |
| `install.sh` | Instalador interactivo guiado para Termux |
| `crm-hotelero/` | **CLI npm** — `crm-hotelero init` / `doctor`, con 3 agentes |
| `core-crm/` | Motor del CRM en Python: orquestador, store, conectores (Gmail, Google, Telegram, Kommo) |
| `config/` | Setup de Zira |
| `docs/` | Guías: cliente, Google Cloud, Meta Developers, secuencia de email, flujo real |
| `pruebas/` | Scripts de prueba del instalador |
| `PRODUCT_README.md` | Copy comercial del producto |
| `AUDIT_REPORT.md` | Auditoría de seguridad del repo `rancho-raiz-zira` (fase 1) |

## 🤖 Agentes del CLI

```bash
npm install -g crm-hotelero
crm-hotelero init
crm-hotelero doctor
```

| Agente | Rol |
| --- | --- |
| `lead-qualifier` | Califica y enruta los leads entrantes |
| `account-manager` | Dueño de la relación y del próximo paso |
| `churn-watcher` | Detecta y explica el riesgo de churn temprano |

## 🧩 Stack

- **Móvil/infra:** Termux en Android (servidor 24/7)
- **CRM core:** Python 3
- **CLI:** Node ≥ 20, TypeScript, Vitest
- **Canales:** WhatsApp, Instagram, Gmail, Google Sheets/Calendar, Telegram, Kommo
- **Hosting:** GitHub Pages ($0)

## 🔐 Configuración

Todo el CRM lee credenciales **solo de variables de entorno** — no hay secretos hardcodeados. Copiá el ejemplo y completalo:

```bash
cp core-crm/config.example.json config.json
```

Variables esperadas (ver `core-crm/config.example.json`):
`CRM_GMAIL_USER`, `CRM_GMAIL_APP_PASSWORD`, `CRM_TG_TOKEN`, `CRM_TG_CHAT_ID`,
`CRM_GOOGLE_CREDS`, `CRM_STATE_DIR`, `CRM_KOMMO_*`, etc.

`.env` está en `.gitignore` — nunca se sube.

## ▶️ Correrlo

```bash
# Curso / onboarding
python3 -m http.server 8000        # → http://localhost:8000/1_PASOS_AQUI.html

# Instalador (en Termux)
bash install.sh

# CRM
npm install -g crm-hotelero && crm-hotelero doctor

# Tests
cd crm-hotelero && npm test
```

## 📄 Licencia

MIT — usá, modificá, compartí.

---

📩 Consultas: `contacto@oficinabarreal.dev`
