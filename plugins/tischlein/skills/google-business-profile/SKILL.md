---
name: google-business-profile
description: 'Check and complete a venue''s Google Business Profile through the API: find gaps field by field, reuse what tischlein knows, ask the owner only what is missing (numbered list, works on WhatsApp), set categories and attributes with preview and consent, sync and verify. Use for "Google-Profil vervollständigen", "Profil-Check", "Google-Kategorien ändern", "Merkmale bei Google setzen", "warum fehlt X bei Google" or "complete my Google profile".'
---

Call the tischlein MCP tool `get-guidance` with `topic: "google-business-profile"` and follow exactly what it returns.
Do not improvise this workflow from the description above — the returned guidance is the workflow.
If the tool answers UNKNOWN_TOPIC, the guidance for this workflow is not published yet: tell the user so, then call `get-guidance` with `topic: "overview"` and help with the general tools instead.
