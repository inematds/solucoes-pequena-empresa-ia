Quiero armar, en una carpeta nueva llamada "conteudo-ia" en mis Documentos, un pequeño sistema que escriba de una vez los posts del mes de mi empresa. Tú lo construyes, yo lo apruebo. Sigue estos pasos, en lenguaje sencillo, y muéstrame lo que hiciste en cada paso.

1. Crea la carpeta y, dentro de ella:
   - `CLAUDE.md` con las reglas: leer siempre `minha-empresa/` antes de escribir; tú no publicas nada (yo publico); no inventar precios, promociones, plazos ni testimonios de clientes; no usar nombres, fotos ni datos de clientes; escribir en el tono de `minha-empresa/tom.md`.
   - `minha-empresa/perfil.md` (qué vendo, a quién, ciudad, precios que puedo mencionar, horarios, canales) y `minha-empresa/tom.md` (cómo habla la empresa: 3 frases que yo escribiría y 3 que nunca escribiría). Completa los dos con preguntas cortas para mí, máximo 8, y muéstrame el resultado antes de guardar.
   - `.claude/settings.json` con candados: bloquear `rm`, `curl`, `wget`, `sudo`, `git push`, la lectura de `.env` y de archivos con "senha" o "contraseña" en el nombre.
   - Una skill en `.claude/skills/mes-de-posts/SKILL.md`, que se usa con `/mes-de-posts`, y que:
     a) pregunta el mes y hasta 3 fechas o novedades importantes (lanzamiento, feriado, promoción que yo confirmo);
     b) arma `conteudo/<ano-mes>/calendario.md`: 12 posts (3 por semana), cada uno con día, objetivo (vender, enseñar, mostrar detrás de escena, prueba), formato (foto, carrusel o reel) y tema;
     c) escribe `conteudo/<ano-mes>/posts.md`: para cada post, el texto listo en mi tono, la idea de foto o de pantalla, y de 3 a 5 hashtags locales;
     d) escribe `conteudo/<ano-mes>/reels-sabado.md`: guion de 4 reels cortos (gancho de 1 frase, 3 escenas que filmo con el celular, frase final) para grabarlos todos en una sola tarde;
     e) termina con una lista "REVISAR" de lo que depende de mí (precio, fecha, foto que tengo que tomar).
2. Prueba la skill con el mes que viene y muéstrame el calendario y 2 textos de ejemplo.
3. Al final, dime: qué quedó listo, cuánto tiempo tomó, y cómo lo vuelvo a usar el mes siguiente (abrir la carpeta conteudo-ia en una conversación nueva y escribir /mes-de-posts).

No instales nada, no publiques nada y no cambies nada fuera de la carpeta conteudo-ia sin mi sí. Los archivos dentro de `.claude/` Claude solo los guarda con mi permiso: pídelo y espera mi sí, en lugar de dejar que yo los copie a mano.
