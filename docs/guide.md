# ARA 2638 — Seasons Chronicler · Snow: detailed usage guide

## English

### What this agent is for
ARA 2638 is a local-first, trilingual (EN/PT/ES) earth & climate agent page themed on **Snow** and voiced as a **Seasons Chronicler**. A chronicler does not just note that snow fell; they record how a winter unfolded — first lasting snow, deepest pack, the week the melt began, the last patch in the shade. This page gives that diary numbers: wind chill for how each cold spell actually felt, and snow water equivalent for how much water the season stored and later released. Used week after week, the two tools turn impressions (“a hard winter”, “an early spring”) into a comparable record across years. Everything runs in your browser from a single `index.html`, with no account, tracking or network call, so the chronicle can be kept at home, at school or offline at a cabin.

### Opening the page
Open the published GitHub Pages site, or download the repository and open `index.html` in any modern browser. No build step or install. Switch language (EN / PT / ES) in the header; the choice is stored locally and every label, hint and result is translated — useful when a chronicle is shared across languages.

### The tools, one by one
1. **Wind chill estimator.** Enter air temperature (°C) and wind speed (km/h) on notable days: the first frost with teeth, the storm that closed the road, the thaw that felt colder than it was. Felt temperature is what memory keeps; recording it explains why some −5 °C days are remembered as brutal and others as mild.
2. **Snow water equivalent (SWE).** Enter depth (cm) and density at regular dates — say the first of each month. The millimetres of liquid water trace the season's savings account: deposits with each storm, withdrawals during thaws, the final balance before melt.
3. **Guided checks.** Prompts remind you to measure in the same sheltered spot each time and to note surface state (powder, crust, wet), because a chronicle is only comparable if its methods stay constant.

### A recommended workflow
- **Autumn:** record first snow, first lasting cover, and the wind chill of the first hard frost.
- **Midwinter:** monthly SWE entries; note the deepest pack and the coldest felt temperature of the season.
- **Late winter:** watch SWE plateau — the pack stops gaining even as snow still falls, a classic sign of ripening.
- **Spring:** weekly SWE until bare ground; record melt-out date and compare with previous years' chronicles.
- **Year's end:** summarise the season in three numbers — coldest felt temperature, peak SWE, melt-out date — and one sentence of story.

### Chronicler's honesty
Memory edits; dated numbers do not. Write entries on the day, not from recollection, and note method changes (new measuring spot, new density assumption) so future readers are not misled. This page supports a personal or educational chronicle; it is not an official climate record, forecast or avalanche advice.

### Your data
Inputs and language stay in local browser storage; nothing is uploaded. Keep your chronicle itself in a notebook or file you control.

### Troubleshooting
- *Wind in m/s?* Multiply by 3.6 for km/h.
- *SWE fell while depth rose:* new light snow on a settling pack — density fell faster than depth grew; a real and interesting entry.
- *Felt temperature equals air temperature:* normal in calm or warm air.

### Verifying the project
Run `node tests/run.mjs` (Node 20); tests check trilingual strings, snow tools and the banner reference.

---

## Português (pt-BR)

### Para que serve este agente
O ARA 2638 é uma página de agente de terra e clima, local-first e trilíngue (EN/PT/ES), com tema **Neve** e voz de **Cronista das Estações**. Um cronista não anota só que nevou; registra como o inverno se desenrolou — primeira neve duradoura, manto mais profundo, a semana em que o degelo começou, o último pedaço na sombra. Esta página dá números a esse diário: sensação térmica pelo vento para como cada onda de frio realmente foi sentida, e equivalente em água da neve para quanta água a estação guardou e depois liberou. Usadas semana após semana, as duas ferramentas transformam impressões (“um inverno duro”, “uma primavera precoce”) num registro comparável entre anos. Tudo roda no navegador a partir de um único `index.html`, sem conta, rastreamento ou rede, para manter a crônica em casa, na escola ou offline numa cabana.

### Abrindo a página
Abra o site publicado no GitHub Pages ou baixe o repositório e abra `index.html` em qualquer navegador moderno. Sem build ou instalação. Troque o idioma (EN / PT / ES) no cabeçalho; a escolha fica guardada localmente e cada rótulo, dica e resultado é traduzido — útil quando a crônica é compartilhada entre idiomas.

### As ferramentas, uma a uma
1. **Estimador de sensação térmica pelo vento.** Informe temperatura do ar (°C) e vento (km/h) nos dias marcantes: a primeira geada forte, a tempestade que fechou a estrada, o degelo que pareceu mais frio do que era. A temperatura sentida é o que a memória guarda; registrá-la explica por que alguns dias de −5 °C são lembrados como brutais e outros como amenos.
2. **Equivalente em água da neve (SWE).** Informe profundidade (cm) e densidade em datas regulares — por exemplo, no dia primeiro de cada mês. Os milímetros de água líquida traçam a poupança da estação: depósitos a cada tempestade, retiradas nos degelos, o saldo final antes da fusão.
3. **Verificações guiadas.** Lembretes para medir sempre no mesmo local abrigado e anotar o estado da superfície (fofa, crosta, úmida), porque uma crônica só é comparável se os métodos forem constantes.

### Fluxo recomendado
- **Outono:** registre primeira neve, primeira cobertura duradoura e a sensação térmica da primeira geada forte.
- **Meio do inverno:** SWE mensal; anote o manto mais profundo e a menor temperatura sentida da estação.
- **Fim do inverno:** observe o platô do SWE — o manto para de ganhar mesmo com neve caindo, sinal clássico de amadurecimento.
- **Primavera:** SWE semanal até o solo descoberto; registre a data do degelo completo e compare com crônicas de anos anteriores.
- **Fim do ano:** resuma a estação em três números — menor temperatura sentida, SWE máximo, data do degelo — e uma frase de história.

### Honestidade do cronista
A memória edita; números datados, não. Escreva no dia, não de lembrança, e anote mudanças de método (novo local de medição, nova densidade) para não enganar leitores futuros. Esta página apoia uma crônica pessoal ou educacional; não é registro climático oficial, previsão ou orientação sobre avalanches.

### Seus dados
Entradas e idioma ficam no armazenamento local; nada é enviado. Guarde a crônica num caderno ou arquivo sob seu controle.

### Solução de problemas
- *Vento em m/s?* Multiplique por 3,6 para km/h.
- *SWE caiu e a profundidade subiu:* neve nova e leve sobre manto assentando — a densidade caiu mais rápido que a profundidade cresceu; um registro real e interessante.
- *Temperatura sentida igual à do ar:* normal com calma ou calor.

### Verificando o projeto
Execute `node tests/run.mjs` (Node 20); os testes conferem strings trilíngues, ferramentas de neve e o banner.

---

## Español

### Para qué sirve este agente
ARA 2638 es una página de agente de tierra y clima, local-first y trilingüe (EN/PT/ES), con tema **Nieve** y voz de **Cronista de las Estaciones**. Un cronista no anota solo que nevó; registra cómo se desarrolló el invierno: primera nieve duradera, manto más profundo, la semana en que empezó el deshielo, el último parche a la sombra. Esta página da números a ese diario: sensación térmica por viento para cómo se sintió realmente cada ola de frío, y equivalente en agua de la nieve para cuánta agua guardó la estación y luego liberó. Usadas semana tras semana, las dos herramientas convierten impresiones (“un invierno duro”, “una primavera temprana”) en un registro comparable entre años. Todo funciona en el navegador desde un único `index.html`, sin cuenta, rastreo ni red, para llevar la crónica en casa, en la escuela o sin conexión en una cabaña.

### Abrir la página
Abre el sitio publicado en GitHub Pages o descarga el repositorio y abre `index.html` en cualquier navegador moderno. Sin compilación ni instalación. Cambia el idioma (EN / PT / ES) en el encabezado; la elección se guarda localmente y cada etiqueta, ayuda y resultado está traducido, útil cuando la crónica se comparte entre idiomas.

### Las herramientas, una a una
1. **Estimador de sensación térmica por viento.** Ingresa temperatura del aire (°C) y viento (km/h) en los días señalados: la primera helada fuerte, la tormenta que cerró la carretera, el deshielo que se sintió más frío de lo que era. La temperatura sentida es lo que guarda la memoria; registrarla explica por qué algunos días de −5 °C se recuerdan como brutales y otros como suaves.
2. **Equivalente en agua de la nieve (SWE).** Ingresa profundidad (cm) y densidad en fechas regulares, por ejemplo el día primero de cada mes. Los milímetros de agua líquida trazan la cuenta de ahorros de la estación: depósitos con cada tormenta, retiros en los deshielos, el saldo final antes de la fusión.
3. **Comprobaciones guiadas.** Recordatorios para medir siempre en el mismo lugar resguardado y anotar el estado de la superficie (suelta, costra, húmeda), porque una crónica solo es comparable si sus métodos se mantienen constantes.

### Flujo recomendado
- **Otoño:** registra primera nieve, primera cobertura duradera y la sensación térmica de la primera helada fuerte.
- **Mitad del invierno:** SWE mensual; anota el manto más profundo y la menor temperatura sentida de la estación.
- **Final del invierno:** observa la meseta del SWE: el manto deja de ganar aunque siga nevando, señal clásica de maduración.
- **Primavera:** SWE semanal hasta el suelo descubierto; registra la fecha de deshielo completo y compárala con crónicas de años anteriores.
- **Fin del año:** resume la estación en tres números — menor temperatura sentida, SWE máximo, fecha de deshielo — y una frase de historia.

### Honestidad del cronista
La memoria edita; los números fechados, no. Escribe el mismo día, no de recuerdo, y anota cambios de método (nuevo lugar de medición, nueva densidad) para no engañar a lectores futuros. Esta página apoya una crónica personal o educativa; no es un registro climático oficial, un pronóstico ni orientación sobre avalanchas.

### Tus datos
Las entradas y el idioma quedan en el almacenamiento local; nada se sube. Guarda la crónica en un cuaderno o archivo bajo tu control.

### Solución de problemas
- *¿Viento en m/s?* Multiplica por 3,6 para km/h.
- *El SWE bajó y la profundidad subió:* nieve nueva y ligera sobre un manto que se asienta: la densidad cayó más rápido de lo que creció la profundidad; un registro real e interesante.
- *Temperatura sentida igual a la del aire:* normal con calma o calor.

### Verificar el proyecto
Ejecuta `node tests/run.mjs` (Node 20); las pruebas comprueban cadenas trilingües, herramientas de nieve y el banner.
