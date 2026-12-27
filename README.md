# Pokémon Verde — Traducción al español

[![Invítame a un café en Ko-fi](https://ko-fi.com/img/githubbutton_sm.svg)](https://ko-fi.com/johanderohan)

Ficha del proyecto, capturas y más traducciones al castellano en **[Parches en Castellano](https://parchesencastellano.com/traducciones/game-boy/pokemon-verde)**.

Traducción al castellano de España de Pocket Monsters Midori para Game Boy, hecha directamente a partir de la revisión 1 japonesa. Conserva los gráficos de Verde y las referencias culturales del guion japonés. Los dos parches comparten el texto y cambian la nomenclatura. Puedes elegir, por ejemplo, entre Oak, Pueblo Paleta y Bulbasaur u Okido, Masara y Fushigidane.

## Descargas

**[Versión 1.0 en revisión](https://github.com/johanderohan/pokemon-verde-traduccion-es/releases/tag/v1.0)** · 27 de diciembre de 2026

| Parche | MD5 de la ROM resultante |
| --- | --- |
| [Nombres de España](https://github.com/johanderohan/pokemon-verde-traduccion-es/releases/download/v1.0/pokemon-verde-v1.0-nombres-es.xdelta) | `e82fcd5fc648d67bbc38c50a51d4d336` |
| [Nombres japoneses](https://github.com/johanderohan/pokemon-verde-traduccion-es/releases/download/v1.0/pokemon-verde-v1.0-nombres-jp.xdelta) | `1ac246b5f465029b6bf9732766aba778` |

## Instalación

1. Comprueba que tienes una copia propia de Pocket Monsters - Midori (Japan) (Rev 1) (SGB Enhanced).gb, de 524 288 bytes y MD5 16ddd8897092936fbc0e286c6a6b23a2.
2. Descarga un solo archivo XDELTA. El sufijo nombres-es indica nombres habituales en España y nombres-jp indica nombres japoneses romanizados. Ambos están en castellano.
3. Aplica el parche sobre la ROM limpia con Delta Patcher o xdelta3 y guarda el resultado con otro nombre. Para probar ambos parches, usa dos copias independientes del original.
4. Verifica que el resultado ocupa 1 048 576 bytes y que su MD5 coincide con la variante elegida. Empieza una partida nueva y usa archivos de guardado separados.

Ejemplo para los nombres habituales en España, con la copia original llamada `midori.gb`.

```sh
xdelta3 -d -s midori.gb pokemon-verde-v1.0-nombres-es.xdelta verde-es.gb
```

## Comprobaciones y límites

- Se ha jugado desde el inicio hasta el laboratorio y el primer combate con el rival en ambas variantes. Se ha comprobado el guardado y la carga en una nueva instancia de PyBoy.
- Las pruebas del Centro Pokémon, la compra y la venta en Ciudad Verde usaron una partida con cambios dirigidos de posición, PS y banderas. El Hall de la Fama y los créditos se probaron mediante un salto dirigido.
- Traducción y revisión asistidas por IA, sin partida completa ni revisión humana independiente.
- Los nombres del jugador, del rival y los motes admiten cinco caracteres. El equipo y otras listas estrechas usan nombres abreviados. Los movimientos se abrevian a siete celdas cuando hace falta.
- No se ha probado el cable de enlace entre dos consolas, el juego en hardware real ni todas las rutas opcionales. Pueden quedar erratas o ajustes de texto pendientes.
- La ROM traducida usa MBC3 con batería. No se garantiza la compatibilidad con partidas previas, otras versiones o intercambios. Se conservan el logotipo japonés y pequeños rótulos del escenario original.

## Cambios de la versión 1.0

- Primera versión en castellano con dos opciones de nombres para la edición japonesa de Game Boy.
- Incluye diálogos, menús, las 151 fichas de la Pokédex, 165 movimientos, objetos, mapas y créditos.
- Tipografía de trazo uniforme con tildes y eñes. Los nombres de las especies pueden ocupar hasta once letras en la ficha y en el marcador de combate.

## Huellas SHA-256

- ROM japonesa Rev 1 original · `3f0dc460ca8d06be1c9ac96307c939c0ea7baa366b40c2f1f4ad63242b6c4816`
- ROM traducida · Nombres de España · `8c24fa0576d1120d9ef71b96c410dc0b3cc47ccd61382edcc7e53ed9d242d610`
- Parche XDELTA · Nombres de España · `bf8a3032aa02f031669ad4232778c280b4f4525939c3e58e4dfddb39de3fc9c4`
- ROM traducida · Nombres japoneses · `69e4c58f8e8563f37e41324551c934410d0b4379eaeac80bf6a484a90f680472`
- Parche XDELTA · Nombres japoneses · `99b5dae6e800c8ff1464e546a805ec87fe38eff454ff4811019b29937f3b15a1`

## Aviso

Proyecto de aficionados sin vinculación oficial con Nintendo, Game Freak o Creatures. Los derechos del juego y las marcas pertenecen a sus titulares. Solo se distribuyen los parches. Necesitas tu propia copia del juego.
