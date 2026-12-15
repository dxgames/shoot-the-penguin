# 🐧 Shoot The Penguin — Rescate gratuito

Este es un **rescate gratuito de DX GAMES** de un juego Flash que se
consideraba perdido (lost media).

## La historia
El juego original solo sobrevivía dentro de un APK antiguo
(`Shoot_The_Penguin_1.3`), empaquetado con Adobe AIR y librerías de 32 bits,
por lo que ya no funcionaba en teléfonos actuales. El archivo Flash (SWF)
estaba escondido y entrelazado dentro de una librería nativa del APK.
El 15 de diciembre de 2026 fue recuperado íntegro mediante ingeniería inversa
del cargador y hoy vuelve a ser jugable en el navegador con
[Ruffle](https://ruffle.rs/).

🎮 Jugar: https://dxgames.github.io/shoot-the-penguin/

## Aviso importante
- Este rescate es **gratuito y sin monetizar**. No se vende ni se gana dinero
  con él.
- El juego **no es de DX GAMES**: todos los derechos pertenecen a su creador
  original.
- **Si eres el creador original** (o conoces a quien lo sea): contáctanos.
  Con gusto te devolvemos tu juego, te compartimos el archivo recuperado y,
  si lo prefieres, retiramos esta copia. Sabemos que a veces hasta al propio
  autor se le pierde su obra; esto es un homenaje y una preservación, nada más.

## Detalles técnicos del rescate
- SWF versión 8 (ActionScript 2), 550x400, 33 fps, 225 fotogramas.
- Estaba incrustado al final de `libGame.so`, dividido en 23 trozos
  entrelazados; el último byte de cada trozo formaba el texto
  `com.shootthe.penguin`.
- Reordenando los trozos y retirando esos bytes, el SWF descomprime íntegro
  (882,029 bytes).
