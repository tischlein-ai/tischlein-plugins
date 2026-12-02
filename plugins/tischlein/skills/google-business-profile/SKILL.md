---
name: google-business-profile
description: 'Check and complete a venue''s Google Business Profile through the API instead of by hand: find the gaps field by field, take what tischlein and the website already know, ask the owner only what is missing (a numbered list that works on WhatsApp), set categories and attributes with preview and consent, sync and verify. Use for "Google-Profil vervollständigen", "Google Business Profil prüfen", "Profil-Check", "Google-Kategorien ändern", "Merkmale bei Google setzen", "Atmosphäre/Live-Musik/Parken bei Google", "warum fehlt X bei Google", "complete my Google profile" or "Google Business Profile check".'
---

Call the tischlein MCP tool `get-guidance` with `topic: "google-business-profile"` and follow exactly what it returns.
Do not improvise this workflow from the description above — the returned guidance is the workflow.
If the tool answers UNKNOWN_TOPIC, the guidance for this workflow is not published yet: tell the user so, then call `get-guidance` with `topic: "overview"` and help with the general tools instead.
