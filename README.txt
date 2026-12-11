GRAZIA - pagina oficial

SUBIR A VERCEL (1 vez):
1. Descomprime esta carpeta.
2. Abre la terminal dentro de la carpeta "grazia".
3. Corre:  npx vercel --prod
   - Te pide iniciar sesion (con tu cuenta de Vercel).
   - "Set up and deploy?" -> Y
   - Nombre del proyecto -> grazia
   - Lo demas: Enter.
4. Te da el link: https://grazia-xxxx.vercel.app  (en Vercel > Settings > Domains puedes ponerle grazia.vercel.app o tu dominio).

ACTUALIZAR (marcar vendido, cambiar precio):
- Edita products.json. Para marcar vendido agrega "status": "Vendido" a la pieza, ej:
  {"id": "14", "code": 14, ..., "price": 320, "status": "Vendido"}
- Vuelve a correr:  npx vercel --prod

FOTOS: img/<numero>.jpg (640x800).  WhatsApp: esta en index.html (WHATSAPP = '5219991043313').
