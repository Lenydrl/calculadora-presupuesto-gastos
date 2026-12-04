# Calculadora de presupuesto y gastos compartidos

Organiza tu dinero y divide gastos entre varias personas, sin instalar apps llenas de anuncios y sin subir tus datos a ningún lado.

## Qué hace

**1. Presupuesto mensual**
Escribe tu ingreso mensual en pesos y reparte con deslizadores interactivos entre Necesidades, Gustos y Ahorro. La regla 50 / 30 / 20 viene lista, pero puedes ajustarla: los porcentajes siempre suman 100% y los montos en pesos son exactos al centavo.

**2. Quién debe a quién**
Agrega a las personas del grupo y anota cuánto pagó cada una. La herramienta calcula cuánto le toca a cada quien y te dice las transferencias mínimas para saldar cuentas. Ejemplo: si Ana pagó $600, Luis $300 y Carlos $0, solo hay una transferencia: Carlos le pasa $300 a Ana.

**3. Respaldo y resumen**
- Todo se guarda automáticamente en tu navegador (localStorage), no se pierde al cerrar la pestaña.
- Exporta e importa tu información en JSON.
- Copia un resumen en texto plano, listo para pegar en WhatsApp.

## Cómo usarla

Abre `index.html` en cualquier navegador. No necesita internet ni instalación. Funciona en celular y computadora.

## Detalles técnicos

- Un solo archivo HTML, sin dependencias externas.
- Los cálculos usan centavos enteros, así que dividir $100.00 entre 3 da $33.34 + $33.33 + $33.33 = $100.00 exactos, sin que se pierda un centavo.
- Valida nombres duplicados, montos negativos o en cero, y archivos JSON corruptos o con estructura incorrecta.

Uso libre.
