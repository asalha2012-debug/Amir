# Contexto del proyecto (para el chat nuevo)

Este proyecto parte de una copia exacta de **fiebros v29** (idéntica a la v27): una página web donde una persona habla por voz con 3 bots. Ahora se va a reenfocar a **educación para niños**.

## Los bots
- **Pipo** (b1): enérgico.
- **Niko** (b2): curioso, con gafas. Su aspecto no se cambia.
- **Momo** (b3): tierno y mudo. Solo se expresa con caras, gestos y emojis. Nunca habla.

## Archivos (planos, en la raíz del repo)
- `index.html`: toda la página. Las imágenes van incrustadas dentro del archivo, así que pesa unos 1,5 MB.
- `server.js`: servidor Node 20 sin frameworks. Usa el SDK oficial de Anthropic y tiene estas rutas:
  - `/api/config`
  - `/api/chat`: respuestas cortas de cada bot.
  - `/api/lesson`: clases en el lienzo, en streaming NDJSON paso a paso.
  - `/api/tts`: voz con ElevenLabs o Azure.
- `package.json`: se arranca con `npm start`.

## Despliegue
- Repo de GitHub actualizado desde el celular: Add file → Upload files → Commit changes.
- Render: Web Service, plan Free, Build `npm install`, Start `npm start`.
- **Las claves van SOLO como variables de entorno en Render**, nunca en el código ni en el chat.
  - Claude:
    - `ANTHROPIC_API_KEY`
    - `CLAUDE_MODEL`, `CLAUDE_CHAT_MODEL`, `CLAUDE_LESSON_MODEL`, `CLAUDE_EFFORT` (estas cuatro son opcionales)
  - Voz:
    - `ELEVEN_API_KEY`
    - `ELEVEN_VOICE_PIPO`, `ELEVEN_VOICE_NIKO`, `ELEVEN_VOICE_MOMO`
    - `ELEVEN_MODEL` (opcional)
    - Alternativa con Azure: `AZURE_SPEECH_KEY`, `AZURE_SPEECH_REGION`, `AZURE_VOICE_*`
  - Otras: `MAX_REQ_PER_MIN`, `TTS_PROVIDER`

## Qué ya funciona
- **Voz y conversación:** reconocimiento de voz del navegador y la regla "una pregunta de verdad abre el lienzo; la charla va a conversación".
- **Explicaciones:** paso a paso, "de la mano", desde el primer intento. Al final hay una pregunta de verificación con celebración si se entiende.
- **Lienzo mágico:**
  - escritura de luz, polvo de estrellas y números que cuentan hacia arriba;
  - formatos modernos: numero, ecuacion, comparar, puntos, curva;
  - emojis 3D Fluent desde jsDelivr, con respaldo al emoji normal.
- **Micrófono:**
  - un toque escucha una vez;
  - arrastrar hasta el candado deja la conversación continua, con un camino estilo WhatsApp en los colores de la marca;
  - tocar mientras hablan los interrumpe.
- **Pantalla:**
  - en horizontal, el lienzo ocupa la mitad izquierda y los bots la derecha; el micrófono va en el borde derecho;
  - pantalla completa, deslizar hacia abajo para recargar y tocar el logo para reiniciar.

## Preferencias de la dueña o dueño del proyecto
- Habla español y trabaja solo desde el celular.
- **Fondo siempre blanco.** No usar otros fondos.
- **Nunca poner texto explicativo alrededor del micrófono**, en ningún contexto.
- Entrega de cada versión:
  - un zip numerado (v1, v2…) con solo los archivos que cambiaron;
  - los pasos para subirlo desde el celular, en español;
  - sin README.
- Antes de cambios grandes, discutir opciones.

## Ideas pendientes del proyecto anterior
- **Velocidad:**
  - usar un modelo más rápido para la charla y uno intermedio para las clases (se cambia con las variables de entorno);
  - una reacción instantánea del bot mientras piensa;
  - menos espera de silencio al final de la frase;
  - evitar que Render se duerma.
- **Juego de colores para niños de 2 a 3 años:** existió en una versión descartada (v28). Se puede rehacer si se pide.
