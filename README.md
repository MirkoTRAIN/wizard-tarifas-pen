# Wizard de Tarifas · Trainingym (versión PEN)

Configurador público de tarifas paso a paso, con **precios mostrados en soles peruanos (PEN)** y el equivalente en euros (EUR) debajo en los importes destacados.

> 💱 **Trainingym factura en euros.** Los importes en PEN son una **conversión orientativa** para facilitar la comprensión al cliente, no el precio de cobro.

> 🌐 Web standalone — sin frameworks, sin build, sin servidor. Un solo `index.html`.

---

## 💱 Tipo de cambio aplicado

- **1 EUR = 4,22 PEN**
- **Fuente**: BCRP (Banco Central de Reserva del Perú) · serie PD04648PD
- **Período**: media diaria de los últimos 12 meses
- **Método**: BCRP · serie PD04648PD (tipo de cambio venta) · media diaria de los últimos 12 meses.

El cambio se aplica en la capa de presentación. El catálogo interno y el cálculo siguen en EUR (precios reales de cobro). Para actualizar el cambio, basta con tocar la constante `FX.rate` dentro de `index.html`.

---

## 🎯 Cómo funciona

El wizard guía al cliente con **una pregunta por pantalla**. A medida que responde, el panel derecho se va llenando con los conceptos correspondientes. Los importes principales (Pago inicial y Cuota) se muestran en PEN grande con el equivalente en EUR pequeño debajo como referencia del cobro real. Los totales de sección y las líneas individuales se muestran sólo en PEN para no recargar el desglose.

---

## 🧱 Construcción progresiva del desglose

El panel derecho **arranca vacío** y solo se llena tras el primer click consciente del usuario. Cada importe destacado deja claro que:

1. El precio orientativo en PEN es lo que **previsiblemente** verá en su tarjeta o transferencia.
2. El cobro **se ejecuta en euros**, según el cambio que aplique su banco el día del pago (que puede diferir ligeramente del cambio medio mostrado aquí).

---

## ⚠️ Disclaimer de divisa (al pie de la oferta)

> 💱 **Aviso sobre la divisa**
> Los importes mostrados en **PEN son orientativos**. **Trainingym factura siempre en euros (EUR)**: el cobro se realiza en EUR y el contravalor exacto en PEN el día del pago dependerá del cambio que aplique el banco del cliente.
>
> Tipo de cambio aplicado en este wizard: **1 EUR = 4,22 PEN** · media diaria EUR/PEN del BCRP de los últimos 12 meses.

El mismo aviso aparece como bloque dedicado al final del PNG descargable.

---

## 🚀 Despliegue en GitHub Pages

1. Crea un repo público en [github.com/new](https://github.com/new) (ej. `wizard-tarifas-trainingym-pen`).
2. Arrastra `index.html` y `README.md` al repo.
3. **Settings → Pages**: source `Deploy from a branch`, branch `main` `/` (root), **Save**.
4. Espera 1-2 min → tu URL pública estará lista.

---

## 📂 Estructura del proyecto

```
.
├── index.html              ← Wizard PEN (precios principales en PEN, EUR secundarios)
└── README.md               ← Esta documentación
```

---

## ⚙️ Stack técnico

- **HTML/CSS/JS vanilla** — un solo archivo
- **Tipografía**: Host Grotesk (Google Fonts)
- **Multidivisa**: cálculos internos en EUR, presentación en PEN vía `Intl.NumberFormat('es-PE', { style: 'currency', currency: 'PEN' })` × tipo de cambio fijo
- **Sin frameworks** (no React, no Vue, no jQuery)
- **Sin localStorage/sessionStorage** — todo el estado se sincroniza en la URL

---

## 📝 Disclaimer

> Esta tarifa no contempla personalizaciones del software ni adaptaciones específicas del control de accesos. Para esos casos te atenderemos personalmente.
>
> Los importes en PEN son una conversión orientativa basada en la media de 12 meses del tipo BCRP. El cobro real se efectúa en euros y el contravalor exacto en PEN puede variar según el cambio que aplique el banco del cliente el día del pago.

---

*Trainingym · Configurador de tarifas paso a paso · versión PEN*
