# ¿Cuánto cuestan 100 vídeos de 10 segundos por API con un vídeo de referencia?

[English](reference-video-api-cost.md) · [Русский](stoimost-video-api.md) · [Español](coste-api-video.md) · [Français](prix-api-video.md)

*FrameHush ofrece acceso por API a estos modelos. Comprobamos seis de nuestras tarifas públicas el 26 de diciembre de 2026. Todos los importes están en dólares estadounidenses.*

En FrameHush, generar 10 segundos de HappyWan a 720p a partir de texto cuesta 0,30 USD tanto con la opción #49 como con la #65. Al añadir un vídeo de referencia de cinco segundos, la #49 mantiene el precio y la #65 sube a 0,45 USD. La diferencia alcanza 15 USD por cada 100 intentos con referencia.

## Precio por intento y por lote

La salida dura 10 segundos a 720p en todos los casos. La última columna presupone que cada petición incluye cinco segundos de vídeo. La tabla compara importes. La fidelidad al movimiento original debe evaluarse por separado.

| Modelo y opción | Solo texto | Referencia de 5 s | 100 intentos con referencia |
| --- | ---: | ---: | ---: |
| [WAN 3.0 #38](https://framehush.com/es/models/wan-3-0#offer-38-720p-base) | 0,28 | 0,28 | 28 |
| [HappyWan #49](https://framehush.com/es/models/happywan#offer-49-720p-base) | 0,30 | 0,30 | 30 |
| [HappyWan #65](https://framehush.com/es/models/happywan#offer-65-720p-base) | 0,30 | 0,45 | 45 |
| [Kling 4.0 #46](https://framehush.com/es/models/kling-4-0#offer-46-720p-base) | 0,36 | 0,36 | 36 |
| [Seedance 2.5 #67](https://framehush.com/es/models/seedance-2-5#offer-67-720p-base) | 0,48 | 0,48 | 48 |
| [Seedance 2.6 #60](https://framehush.com/es/models/seedance-2-6#offer-60-720p-base) | 0,50 | 0,50 | 50 |

## ¿Qué pasa si solo se aprovecha una parte de las tomas?

Una agencia necesita 20 planos de producto. Con WAN 3.0 #38, 60 intentos con referencia cuestan 16,80 USD. Si el equipo acepta 20, cada plano útil sale a 0,84 USD. Con Kling 4.0 #46, 46 intentos cuestan 16,56 USD. Si consigue los mismos 20 planos útiles, paga 0,828 USD por plano.

El punto de corte está en el intento 47 de Kling, que eleva el coste a 16,92 USD. Las cifras de aceptación son hipotéticas. Para comparar tus pruebas, divide el gasto neto de todas las tomas, incluidos los descartes, entre el número de planos aprobados.

## Recalcular el presupuesto

[Tarifas vigentes](https://framehush.com/es/pricing) · [Coste por plano útil](https://framehush.com/articles/video-production-budget-es.html) · [Precios en JSON](https://framehush.com/pricing.json)
