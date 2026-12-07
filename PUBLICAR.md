# Publicación programada Oktem (plan Q1)

Alek aprobó las piezas en https://claude.ai/artifact/9A3GgwQ2SFCT8QDrpsTeeD (colección "aprobaciones") y autorizó publicarlas en sus fechas (7 dic 2026).

Para la pieza indicada (`id`):
1. Lee su entrada en `programacion-q1.json` (local tras `git pull`, o https://raw.githubusercontent.com/AlekseiBaez/oktem-redes/main/programacion-q1.json).
2. Confirma con ArtifactData (list, colección `aprobaciones`) que el doc `id` siga en `status: "aprobado"`. Si no, NO publiques y avisa a Alek.
3. Instagram (Windsor `instagram`, cuenta 17841449150107770): 2+ imágenes → `create_carousel_post` con `image_urls` y `caption`; 1 imagen → `create_image_post`.
4. Facebook (Windsor `facebook_organic`, página 1408243885715622): si `fb_scheduled_now` es true ya está programado, no hagas nada. Si es false, publícalo ahora con `create_photo_post` (`image_url` = primera imagen, mismo `caption`, sin `scheduled_publish_time`).
5. Si algo falla, avisa a Alek con SendUserMessage y PushNotification. Si todo sale bien, no notifiques.
