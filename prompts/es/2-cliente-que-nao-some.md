Quiero armar, en una carpeta nueva llamada "cliente-ia" en mis Documentos, un pequeño sistema para que los clientes no desaparezcan: presupuesto al instante, seguimiento para quien pidió precio y no respondió, y recordatorio para quien tiene una cita o un encargo. Tú lo construyes, yo lo apruebo y yo lo envío. Sigue estos pasos, en lenguaje sencillo, y muéstrame lo que hiciste en cada paso.

1. Crea la carpeta y, dentro de ella:
   - `CLAUDE.md` con las reglas: tú solo escribes borradores de mensajes, el que envía soy yo; nunca prometer precios, descuentos ni plazos que no estén en `minha-empresa/precos.md`; nunca insistir más de 2 veces con el mismo cliente; tratar los datos de clientes con cuidado (LGPD, la ley brasileña de protección de datos): solo el primer nombre y lo que pidió, nada de teléfono, CPF (número de documento) ni dirección en archivos.
   - `minha-empresa/precos.md` (mi lista: producto o servicio, precio, plazo, qué incluye) y `minha-empresa/tom.md` (cómo le hablo a mis clientes). Complétalos con preguntas cortas para mí, máximo 8, o a partir de una lista que yo pegue.
   - `controle/pendentes.md`: una línea por presupuesto abierto (fecha, primer nombre, qué pidió, monto, estado). El `.gitignore` deja la carpeta `controle/` solo en mi computadora.
   - `.claude/settings.json` con candados: bloquear `rm`, `curl`, `wget`, `sudo`, `git push`, la lectura de `.env` y de archivos con "senha" o "contraseña" en el nombre.
   - Tres skills en `.claude/skills/`:
     a) `/orcamento`: yo pego el pedido del cliente; tú armas el presupuesto a partir de `precos.md`, en texto listo para WhatsApp (productos, total, plazo, validez de 7 días, cómo pagar sin escribir la clave Pix, que es el sistema de pago instantáneo de Brasil: usa [CLAVE PIX]); lo que no esté en la lista se marca como "REVISAR"; lo anotas en `pendentes.md`.
     b) `/retorno`: lee `pendentes.md` y lista a quienes llevan 2 días o más sin responder; para cada uno, un borrador corto y amable (el 1º el 2º día, el 2º y último el 7º día; después de eso, marca "cerrado").
     c) `/lembrete`: yo pego la agenda del día siguiente (hora, primer nombre, servicio); tú escribes el recordatorio de confirmación para cada uno, pidiendo que respondan "1 confirma, 2 reprograma".
2. Prueba las tres con una empresa inventada (por ejemplo, un pequeño taller o un salón de belleza): 2 presupuestos, 1 seguimiento y 3 recordatorios. Muéstrame los borradores.
3. Al final, dime qué quedó listo y cómo lo uso en el día a día (abrir la carpeta cliente-ia en una conversación nueva y escribir /orcamento, /retorno o /lembrete).

No instales nada, no le envíes nada a nadie y no cambies nada fuera de la carpeta cliente-ia sin mi sí. Los archivos dentro de `.claude/` Claude solo los guarda con mi permiso: pídelo y espera mi sí, en lugar de dejar que yo los copie a mano.
