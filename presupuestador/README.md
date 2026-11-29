# Presupuestador

App web (un solo archivo, sin servidor) para armar presupuestos formales y exportarlos a PDF.
Pensada para construcción, pero sirve para cualquier rubro.

## Uso
Abrir `presupuestador/index.html` en el navegador (o publicar la carpeta en cualquier hosting estático).

- Datos de empresa, logo y color: se guardan en el dispositivo y se reutilizan.
- Rubros/secciones con ítems (unidad, cantidad, precio), descuento, impuesto y anticipo.
- Guardado automático, historial, duplicar y respaldo en JSON.
- **Generar PDF** y compartir por WhatsApp/correo (en celular usa el menú Compartir nativo; si no, descarga el PDF y abre WhatsApp/correo con el mensaje).

Librerías (en `lib/`): jsPDF 2.5.1 y jspdf-autotable 3.8.2.
