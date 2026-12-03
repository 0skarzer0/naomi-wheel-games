# Juegos cargados en la Raspberry del mueble Crazy Taxi (2026-11-13)

> 🇬🇧 **English:** [the English version is at the end of this page ↓](#english)

La Raspberry Pi 3 con **WiPi Netbooter** del mueble está en la red de casa en `192.168.68.60` y llega a la NetDIMM
de la NAOMI 2 por `10.0.0.4`. Cada juego es un `.bin.gz` en `/boot/roms/` más una fila en `/boot/config/romsinfo.csv`
(importada a la web con `/sbin/piforce/importcsv.py`). Los juegos de Dreamcast (`dc2naomi`) llevan además su tarjeta
de memoria en un `.vmu` del mismo nombre (scripts de [dc2naomi/wipi](https://github.com/0skarzer0/dc2naomi/tree/main/wipi)).
Las credenciales de acceso no se guardan en ningún repositorio.

Leyenda: ✅ funciona en la placa · 🧪 subido, sin probar en placa · ⚠️ funciona con problemas conocidos · — sin datos
en este proyecto (es el juego original y no se ha documentado su prueba).
Prefijos del nombre de fichero: `n1-`/`n2-` NAOMI / NAOMI 2 originales, `aw-` Atomiswave convertido, `h-` homebrew o
port propio, `dc-` juego de Dreamcast convertido con dc2naomi (`_dc2naomict` = mandos del mueble Crazy Taxi).

## Originales de NAOMI, NAOMI 2 y Atomiswave

| Fichero | Juego | Estado |
|---|---|---|
| `n1-crazy_taxi-[840-0002]` | Crazy Taxi | ✅ |
| `n1-jambo_safari_ct_cruzado` | Jambo! Safari con parche de palanca | ✅ ([naomi-ct-patches](https://github.com/0skarzer0/naomi-ct-patches/tree/main/jambo-safari)) |
| `n1-18_wheeler_std-[840-0036]` | 18 Wheeler Standard | ✅ |
| `n1-18wheeler_std_ct` | 18 Wheeler con parche de controles | 🧪 (la BIOS multirregión cuelga este juego) |
| `n1-tokyo_bus_tour-[840-0045]` | Tokyo Bus Guide | — |
| `n1-wave_runner_gp-[840-0064]` | Wave Runner GP | — (manillar analógico: debería ir) |
| `n2-club_kart_european_session-[840-0062]` | Club Kart European Session | ✅ |
| `n2-the_king_of_route66-[840-0087]` | The King of Route 66 | ⚠️ funcionaba, pero el 2026-11-13 el fichero no pasa `pigz -t` (gzip incompleto): hay que volver a copiarlo desde un volcado bueno |
| `n2-wild_riders-[840-0046]` | Wild Riders | ✅ |
| `n2-initial_d_export_rev.a`, `_2_export`, `_3_export` | Initial D Arcade Stage 1, 2 y 3 (Export) | ⚠️ piden lector de tarjetas; la Rev A se cuelga en el attract después de jugar una partida (ver nota de abajo) |
| `n2-initiald_exp_reva_ct` | Initial D Rev A con parche de cambio y CARD R/W apagado por defecto | 🧪 ([naomi-ct-patches](https://github.com/0skarzer0/naomi-ct-patches/tree/main/initial-d)) |
| `initiald_exp_reva_vcard` (sin fila en el CSV de la web hasta que el usuario la añada) | Initial D Rev A con parche de cambio, **lector de tarjetas virtual** y free play | 🧪 arranca en placa y habla con el juego sin errores (36-56 paquetes, 0 NAK); falta comprobar que da y graba la tarjeta ([card-reader](https://github.com/0skarzer0/naomi-ct-patches/tree/main/card-reader)) |
| `aw-faster_than_speed_AW10` | Faster Than Speed | ✅ |
| `aw-maximum_speed_AW09` | Maximum Speed | ✅ |

## Ports y homebrew

| Fichero | Juego | Estado |
|---|---|---|
| `h-outrun_1986` | Cannonball (OutRun) | ✅ 60 fps |
| `h-Daytona_USA_(MODEL2)` | Daytona USA, port nativo | ✅ 60 fps |
| `h-hangon_mame4all_naomi` | Hang-On (MAME4ALL) | ⚠️ lento en placa |
| `h-konamigt_mame4all_naomi` | Konami GT (MAME4ALL) | ⚠️ lento en placa |
| `h-ssprint_mame4all_naomi` | Super Sprint (MAME4ALL): pantalla completa con bilinear, volante analógico, sonido 11 kHz | ✅ 60 fps |
| `h-outrunners_dcport` | OutRunners, port nativo ([estudio de OutRunners](https://github.com/0skarzer0/outrunners-port/blob/naomi/ports/naomi/docs/study.md)), fila «OutRunners (System32)» del menú: imagen PowerVR2 a ~60 fps; sonido por el AICA aún sin probar. La versión nueva con fondos desde un almacén de tiles (`or_tiles1`, 2026-12-03) iba más lenta en placa y se quitó; sigue la anterior | 🧪 |
| `h-nesterse_naomi` | NesterDC SE v1.1 **compilado desde sus fuentes para NAOMI** ([dc2naomi/homebrew/nesterse](https://github.com/0skarzer0/dc2naomi/tree/main/homebrew/nesterse)), con los mismos ROMs en `NES/` (carpeta Arcade Ports incluida); perfil de mandos `nes`, VMU emulada (2026-11-26) | ✅ con sonido; START + volante derecha vuelve al explorador (2026-11-26) |

## Juegos de Dreamcast convertidos con [dc2naomi](https://github.com/0skarzer0/dc2naomi)

| Fichero | Juego | Estado |
|---|---|---|
| `dc-ct2h8_dc2naomi` | Crazy Taxi 2 | ✅ |
| `dc-nmus7_dc2naomi` | Namco Museum (Pole Position) | ✅ |
| `dc-daytona5_dc2naomi` | Daytona USA 2001 | ✅ |
| `dc-f355b_dc2naomi` | F355 Challenge | ✅ |
| `dc-18wheeler2_dc2naomi` | 18 Wheeler: American Pro Trucker | ✅ |
| `dc-sega_rally2_dc2naomi` | Sega Rally 2 (Windows CE; 30 FPS de serie; sin la música de carrera, que es audio de CD) | ✅ |
| `dc-sr2dx_dc2naomi` | Sega Rally 2 DX Edition (versión mejorada de PITITO sobre el disco japonés, en castellano; músicas de los menús a 22 kHz para que quepa; VMU nueva: L 14 veces en el título lo desbloquea todo) | ✅ guarda en la VMU (2026-11-26); el corte de mandos está arreglado, falta confirmarlo jugando un rato |
| `dc-sr2eu_dc2naomi` | Sega Rally 2 DX European (variante europea de la DX, mismo autor; su propia VMU) | ✅ guarda en la VMU (2026-11-26); el corte de mandos está arreglado, falta confirmarlo jugando un rato |
| `dc-ysgw7_dc2naomi` | Yu Suzuki Game Works Vol. 1, disco entero | ✅ |
| `dc-outrun_dc2naomict` | OutRun (de Yu Suzuki GW) | ✅ |
| `dc-hangon_dc2naomict` | Hang-On (de Yu Suzuki GW) | ✅ |
| `dc-powerdrift_dc2naomict` | Power Drift (de Yu Suzuki GW): petardeo de la música resuelto | ✅ |
| `dc-afterburner2_dc2naomict` | After Burner II: disparo automático, acelerador = gases, freno = misil, START + acelerador = frenar, START + freno = quitar o poner el disparo automático; luces del arcade en el botón START | ✅ |
| `dc-spaceharrier_dc2naomict` | Space Harrier: disparo rápido (10 por segundo) en el acelerador | ✅ |
| `dc-td6_dc2naomict` | Test Drive 6 | ✅ |
| `dc-tdlemans_dc2naomict` | Test Drive Le Mans | ✅ |
| `dc-wackyraces_dc2naomict` | Wacky Races | ✅ |
| `dc-jmsx2000_dc2naomict` | Jeremy McGrath Supercross 2000 | 🧪 |
| `dc-swracer_dc2naomict` | Star Wars Episode I Racer | 🧪 |
| `dc-demolition_dc2naomict` | Demolition Racer No Exit (vídeos recodificados) | 🧪 |
| `dc-tnnhh_dc2naomict` | TNN Motorsports Hardcore Heat (vídeos recodificados) | 🧪 |
| `dc-txr2_dc2naomict` | Tokyo Xtreme Racer 2 (vídeos recodificados) | 🧪 |
| `dc-msr_dc2naomict` | Metropolis Street Racer (audio a mono) | ✅ |
| `dc-rush2049_dc2naomict` | San Francisco Rush 2049 (música en mono) | 🧪 (en placa, tras START el menú va lento: sin resolver) |
| `dc-mk64es_dc2naomict` | Mario Kart 64 (port de Dreamcast compilado con KallistiOS parcheada: [receta](https://github.com/0skarzer0/dc2naomi/tree/main/homebrew/mk64)): acelerador = A, freno = B, palanca adelante = salto/derrape, atrás = objeto, volante 2,5 veces más rápido; sin VMU todavía | ✅ (la versión con la palanca cambiada, del 2026-11-13 tarde, está en la carpeta `dc2naomi` del PC: la Pi estaba apagada) |
| `dc-dkr_dc2naomict` | Diddy Kong Racing (port de Dreamcast de Bruceleeto compilado con KallistiOS parcheada: [dkr-naomi](https://github.com/0skarzer0/dkr-naomi)); mandos de Mario Kart 64 por ahora | ✅ la demo se ve y suena bien (2026-11-26); sin probar jugando |
| `dc-gens4all_dc2naomict` | Gens4All 4.3 (emulador de Mega Drive de TapamN) **compilado para NAOMI**: [gens4all-naomi](https://github.com/0skarzer0/gens4all-naomi); 85 ROMs del usuario en dos listas (coches / top); mandos `nes` (acelerador = B, freno = A, acelerador + freno a la vez = C, START pulsado 2 s = volver a la lista) (2026-11-26) | ✅ sonido, mandos, fondos y cursor de la lista (2026-12-01). Sonic visible (2026-12-02); START largo para volver a la lista ✅ (2026-12-02); pedales B / A / los dos C ✅. Versión 1.0 (2026-12-02); OutRun, Hang-On y Monaco GP con fallos del emulador |
| `dc-fzerox_dc2naomict` | F-Zero X (decompilación de N64 compilada para NAOMI: [fzerox-naomi](https://github.com/0skarzer0/fzerox-naomi)); mandos `fzx` (START al soltar, palanca abajo = acelerar, arriba = turbo, pedales = inclinarse Z/R; con START: palanca = arriba/abajo, freno = freno de aire, acelerador = Z+R, volante = cámaras) (2026-11-27) | sin probar: primera subida (imagen, sonido y mandos solo vistos en Flycast) |
| `dc-vr32x_dc2naomict` | Virtua Racing Deluxe (32X) con el núcleo de VirtuaRacingDeluxeEnhanced (PicoDrive + el 3D de la carrera en C, dibujado por el PowerVR): [vr32x-naomi](https://github.com/0skarzer0/vr32x-naomi); música pregrabada; mandos `wheelud` como un pad de Mega Drive de 3 botones (volante y pedales en analógico; palanca = marchas arriba/abajo, acelerador = B, freno = A, START al soltar, START con el acelerador pisado = vista) (2026-12-02) | ✅ carrera a 60, menús 25-35, música bien (2026-12-02); mandos nuevos subidos sin probar |
| `dc-rr_dc2naomict` | Ridge Racer (PlayStation, SLPS-00001) sobre la descompilación de kazuyette: [rr-naomi](https://github.com/0skarzer0/rr-naomi); como un neGcon: volante, acelerador = I, freno = II, palanca = arriba/abajo (marchas), START + palanca = B/A; con efectos y música (`MUSIC.BIN` en la imagen, 48 MB); contador de fps | se juega en placa (2026-12-03) a 30 cuadros/s, música probada (el usuario: perfecta); gráficos arreglados (el usuario, 2026-12-03); 2026-12-04: cielo y líneas del asfalto (sin ver), los 12 coches y el negro desbloqueados, récords en la VMU (`.vmu` al lado) |
| `dc-240p_dc2naomict` | 240p Test Suite (Artemio Urbina, versión de Dreamcast) **compilado desde sus fuentes para NAOMI** ([dc2naomi/homebrew/240p](https://github.com/0skarzer0/dc2naomi/tree/main/homebrew/240p)): arranca en 480p con scanlines (monitor de 31 kHz); perfil de mandos `nes`, VMU emulada para sus ajustes | ✅ funciona en placa (2026-12-03) |
| `h-or2006_dc2naomi` | OutRun 2006 Coast 2 Coast, demo de ArkRetro v24 | 🧪 |
| `h-or37_dc2naomict` | OutRun 2006 Coast 2 Coast, demo de ArkRetro v37: 4 de sus 28 canciones largas (las demás suenan como una de esas cuatro) | 🧪 |
| `h-orc2c8_dc2naomict` | OutRun 2006 Coast 2 Coast "Turbo v3" de ArkRetro **compilado desde sus fuentes para NAOMI** ([dc2naomi/homebrew/orc2cdc](https://github.com/0skarzer0/dc2naomi/tree/main/homebrew/orc2cdc)): 30 fps fijos, 32 MB de RAM, sin vídeos ni OutRunners, con el taxi, 8 canciones largas a 22 kHz, rayas de la carretera más lejos, reflejo del escenario y sombras sobre la carrocería, cristales transparentes, cambio de marchas en la palanca ([medidas](https://github.com/0skarzer0/dc2naomi/blob/main/homebrew/orc2cdc/MEDIDAS.md)) | 🧪 |

En `/boot/roms/` hay además un fichero sin fila en el CSV (no sale en el menú): `initiald_exp_reva_vcard.bin.gz`,
versión de prueba. Borrados el 2026-12-02 a petición del usuario: `daytona_native_naomi`, `dc-mk64_dc2naomict`,
`dc-mk64dbg_dc2naomict` (queda `dc-mk64es`), `h-ssprint_nosound_mame4all_naomi`, `h-jvstest`, `h-nesterdc_naomi`, `dc-rush2049_9_dc2naomict` (con su `.vmu`) y la partida
`dc-jmsx2000_dc2naomict.vmu`, que estaba dañada (sustituida por una vacía de `vmutool.py format`; la partición `/boot` se puso en solo lectura; reparada con
`fsck.vfat -a` tras desmontarla).

## Free play y attract sin sonido en todas las imágenes (2026-11-13)

Con [`tools/sysdef_all.py`](https://github.com/0skarzer0/naomi-ct-patches/blob/main/tools/sysdef_all.py) se cambiaron en
la cabecera de **49 de las 50 imágenes** los ajustes por defecto de las 8 regiones (free play, attract mudo); la 50
(King of Route 66) está corrupta. Los originales están en `/boot/roms_orig/` de la Pi. La BIOS aplica esos valores solo
al cambiar de juego, y algunos juegos tienen además su propio ajuste de sonido en GAME ASSIGNMENTS. Las imágenes
nuevas hay que pasarlas también por el script.

### Segunda Raspberry: mueble NAOMI estándar, `192.168.68.250` (2026-11-18)

Misma operación en la otra Pi (NetDIMM en `10.0.0.3`, dos joysticks y 6 botones por jugador), pero con
[`tools/sysdef_inplace.py`](https://github.com/0skarzer0/naomi-ct-patches/blob/main/tools/sysdef_inplace.py):
las imágenes se **sobrescriben sin guardar originales** (así no hay que tocar `romsinfo.csv`) y **solo** se parchean
las NAOMI, NAOMI 2 y Atomiswave (prefijos `aw-`, `n1-`, `n2-`). Las conversiones de Dreamcast (`dc-*`) y el homebrew
(`h-*`) no se tocan en esa Pi.

Resultado sobre 190 imágenes (cabeceras comprobadas una a una): **159 parcheadas**; 29 dc2naomi/homebrew con la zona
de la cabecera a ceros (se parchearon por error y se **reconstruyeron**, ver abajo); **2 sin tocar** por no tener
cabecera NAOMI: `n1-ninja_assault-[25469801_NJA3_Ver.A]` y `n1-the_house_of_the_dead_2-[834-13636]`.

Lecciones: filtrar siempre por prefijo antes de sobrescribir en lote (sin originales, deshacerlo exige reconstruir la
cabecera); la Pi se reinició a mitad y dejó un `*.tmp` (se borra y se relanza, salta lo ya hecho). El detalle está en
el [HANDOFF de naomi-ct-patches](https://github.com/0skarzer0/naomi-ct-patches/blob/main/HANDOFF.md).

2026-11-19: ERROR 02 («THIS GAME IS NOT ACCEPTABLE BY MAIN BOARD») en imágenes solo para Japón: arreglado con
[`tools/region_ff.py`](https://github.com/0skarzer0/naomi-ct-patches/blob/main/tools/region_ff.py) en Capcom vs SNK Pro
(✅ en placa), Guilty Gear XX #Reload y VF4 Evolution Ver.B. Solo quedan VF4 Ver.B, Evolution Ver.B y Final Tuned
Ver.B, y el CSV tiene una fila por fichero (174).

## Initial D: se cuelga en el attract tras una partida (2026-11-12)

Tras una partida, en el attract (modo de repetición), el juego se cuelga igual con el volcado **original sin parchear**,
con el parche de controles y con el lector virtual, por lo que no es de los parches. Coincide con lo publicado en
arcade-projects sobre la BIOS multirregión antigua en NAOMI 2 (Initial D 3 y Spawn; lo arregla la v2.01, rev C/H). Falta
comprobar la versión de BIOS de la placa (menú de test, SYSTEM INFORMATION). Mismo problema de fondo que 18 Wheeler.

El detalle de cada conversión (parches, tamaños, partidas guardadas, pruebas) está en el
[HANDOFF de dc2naomi](https://github.com/0skarzer0/dc2naomi/blob/main/HANDOFF.md).

---

## English

*Translation of the Spanish text above. If the two ever disagree, the Spanish one is the up-to-date one.*

### Games loaded on the Crazy Taxi cabinet's Raspberry Pi (2026-11-13)

The cabinet's Raspberry Pi 3 with **WiPi Netbooter** is on the home network at `192.168.68.60` and reaches the NAOMI 2's
NetDIMM at `10.0.0.4`. Each game is a `.bin.gz` in `/boot/roms/` plus a row in `/boot/config/romsinfo.csv` (imported
into the web page with `/sbin/piforce/importcsv.py`). Dreamcast games (`dc2naomi`) also carry their memory card in a
`.vmu` of the same name (scripts in [dc2naomi/wipi](https://github.com/0skarzer0/dc2naomi/tree/main/wipi)). Access
credentials are not kept in any repository.

Legend: ✅ works on the board · 🧪 uploaded, untested on the board · ⚠️ works with known problems · — no data in this
project (it is the original game and its test has not been documented).
File name prefixes: `n1-`/`n2-` original NAOMI / NAOMI 2, `aw-` converted Atomiswave, `h-` homebrew or own port, `dc-`
Dreamcast game converted with dc2naomi (`_dc2naomict` = Crazy Taxi cabinet controls).

#### Original NAOMI, NAOMI 2 and Atomiswave games

| File | Game | Status |
|---|---|---|
| `n1-crazy_taxi-[840-0002]` | Crazy Taxi | ✅ |
| `n1-jambo_safari_ct_cruzado` | Jambo! Safari with the shifter patch | ✅ ([naomi-ct-patches](https://github.com/0skarzer0/naomi-ct-patches/tree/main/jambo-safari)) |
| `n1-18_wheeler_std-[840-0036]` | 18 Wheeler Standard | ✅ |
| `n1-18wheeler_std_ct` | 18 Wheeler with the control patch | 🧪 (the multi-region BIOS hangs this game) |
| `n1-tokyo_bus_tour-[840-0045]` | Tokyo Bus Guide | — |
| `n1-wave_runner_gp-[840-0064]` | Wave Runner GP | — (analogue handlebar: it should work) |
| `n2-club_kart_european_session-[840-0062]` | Club Kart European Session | ✅ |
| `n2-the_king_of_route66-[840-0087]` | The King of Route 66 | ⚠️ it worked, but on 2026-11-13 the file fails `pigz -t` (incomplete gzip): it has to be copied again from a good dump |
| `n2-wild_riders-[840-0046]` | Wild Riders | ✅ |
| `n2-initial_d_export_rev.a`, `_2_export`, `_3_export` | Initial D Arcade Stage 1, 2 and 3 (Export) | ⚠️ they ask for a card reader; Rev A hangs in attract mode after playing a game (see the note below) |
| `n2-initiald_exp_reva_ct` | Initial D Rev A with the shift patch and CARD R/W off by default | 🧪 ([naomi-ct-patches](https://github.com/0skarzer0/naomi-ct-patches/tree/main/initial-d)) |
| `initiald_exp_reva_vcard` (no row in the web CSV until the user adds it) | Initial D Rev A with the shift patch, **virtual card reader** and free play | 🧪 boots on the board and talks to the game without errors (36-56 packets, 0 NAK); it remains to check that it issues and writes the card ([card-reader](https://github.com/0skarzer0/naomi-ct-patches/tree/main/card-reader)) |
| `aw-faster_than_speed_AW10` | Faster Than Speed | ✅ |
| `aw-maximum_speed_AW09` | Maximum Speed | ✅ |

#### Ports and homebrew

| File | Game | Status |
|---|---|---|
| `h-outrun_1986` | Cannonball (OutRun) | ✅ 60 fps |
| `h-Daytona_USA_(MODEL2)` | Daytona USA, native port | ✅ 60 fps |
| `h-hangon_mame4all_naomi` | Hang-On (MAME4ALL) | ⚠️ slow on the board |
| `h-konamigt_mame4all_naomi` | Konami GT (MAME4ALL) | ⚠️ slow on the board |
| `h-ssprint_mame4all_naomi` | Super Sprint (MAME4ALL): full screen with bilinear filtering, analogue wheel, 11 kHz sound | ✅ 60 fps |
| `h-outrunners_dcport` | OutRunners, native port ([OutRunners study](https://github.com/0skarzer0/outrunners-port/blob/naomi/ports/naomi/docs/study.md)), menu row "OutRunners (System32)": PowerVR2 picture at ~60 fps; sound through the AICA not yet tested. The new version with backgrounds from a tile store (`or_tiles1`, 2026-12-03) was slower on the board and was taken off; the previous one is back | 🧪 |
| `h-nesterse_naomi` | NesterDC SE v1.1 **built from its sources for the NAOMI** (dc2naomi/homebrew/nesterse), with the same ROMs in `NES/` (Arcade Ports folder included); `nes` control profile, emulated VMU (2026-11-26) | ✅ with sound; START + wheel right goes back to the file browser (2026-11-26) |

#### Dreamcast games converted with [dc2naomi](https://github.com/0skarzer0/dc2naomi)

| File | Game | Status |
|---|---|---|
| `dc-ct2h8_dc2naomi` | Crazy Taxi 2 | ✅ |
| `dc-nmus7_dc2naomi` | Namco Museum (Pole Position) | ✅ |
| `dc-daytona5_dc2naomi` | Daytona USA 2001 | ✅ |
| `dc-f355b_dc2naomi` | F355 Challenge | ✅ |
| `dc-18wheeler2_dc2naomi` | 18 Wheeler: American Pro Trucker | ✅ |
| `dc-sega_rally2_dc2naomi` | Sega Rally 2 (Windows CE; 30 FPS by default; without the race music, which is CD audio) | ✅ |
| `dc-sr2dx_dc2naomi` | Sega Rally 2 DX Edition (PITITO's improved version of the Japanese disc, in Spanish; menu music at 22 kHz so that it fits; new VMU: press L 14 times on the title screen to unlock everything) | ✅ saves to the VMU (2026-11-26); the controls dropping out is fixed, still to be confirmed by playing for a while |
| `dc-sr2eu_dc2naomi` | Sega Rally 2 DX European (European variant of the DX, same author; its own VMU) | ✅ saves to the VMU (2026-11-26); the controls dropping out is fixed, still to be confirmed by playing for a while |
| `dc-ysgw7_dc2naomi` | Yu Suzuki Game Works Vol. 1, whole disc | ✅ |
| `dc-outrun_dc2naomict` | OutRun (from Yu Suzuki GW) | ✅ |
| `dc-hangon_dc2naomict` | Hang-On (from Yu Suzuki GW) | ✅ |
| `dc-powerdrift_dc2naomict` | Power Drift (from Yu Suzuki GW): music crackling fixed | ✅ |
| `dc-afterburner2_dc2naomict` | After Burner II: auto-fire, accelerator = throttle, brake = missile, START + accelerator = slow down, START + brake = auto-fire on or off; the arcade's lamps on the START button | ✅ |
| `dc-spaceharrier_dc2naomict` | Space Harrier: rapid fire (10 per second) on the accelerator | ✅ |
| `dc-td6_dc2naomict` | Test Drive 6 | ✅ |
| `dc-tdlemans_dc2naomict` | Test Drive Le Mans | ✅ |
| `dc-wackyraces_dc2naomict` | Wacky Races | ✅ |
| `dc-jmsx2000_dc2naomict` | Jeremy McGrath Supercross 2000 | 🧪 |
| `dc-swracer_dc2naomict` | Star Wars Episode I Racer | 🧪 |
| `dc-demolition_dc2naomict` | Demolition Racer No Exit (re-encoded videos) | 🧪 |
| `dc-tnnhh_dc2naomict` | TNN Motorsports Hardcore Heat (re-encoded videos) | 🧪 |
| `dc-txr2_dc2naomict` | Tokyo Xtreme Racer 2 (re-encoded videos) | 🧪 |
| `dc-msr_dc2naomict` | Metropolis Street Racer (mono audio) | ✅ |
| `dc-rush2049_dc2naomict` | San Francisco Rush 2049 (mono music) | 🧪 (on the board the menu after START is slow: unsolved) |
| `dc-mk64es_dc2naomict` | Mario Kart 64 (Dreamcast port built with a patched KallistiOS: [recipe](https://github.com/0skarzer0/dc2naomi/tree/main/homebrew/mk64)): accelerator = A, brake = B, shifter forward = hop/drift, back = item, wheel 2.5 times faster; no VMU yet | ✅ (the version with the changed shifter, from late 2026-11-13, is in the PC's `dc2naomi` folder: the Pi was off) |
| `dc-dkr_dc2naomict` | Diddy Kong Racing (Bruceleeto's Dreamcast port built with a patched KallistiOS: [dkr-naomi](https://github.com/0skarzer0/dkr-naomi)); Mario Kart 64 controls for now | ✅ the demo looks and sounds right (2026-11-26); not tried playing yet |
| `dc-gens4all_dc2naomict` | Gens4All 4.3 (TapamN's Mega Drive emulator) **built for the NAOMI**: [gens4all-naomi](https://github.com/0skarzer0/gens4all-naomi); 85 of the user's ROMs in two lists (racing / top); `nes` controls (gas = B, brake = A, gas + brake together = C, START held 2 s = back to the list) (2026-11-26) | ✅ sound, controls, backgrounds and list cursor (2026-12-01). Sonic visible (2026-12-02); long START back to the list ✅ (2026-12-02); pedals B / A / both C ✅. Version 1.0 (2026-12-02); OutRun, Hang-On and Monaco GP glitch (emulator limitation) |
| `dc-fzerox_dc2naomict` | F-Zero X (N64 decompilation built for the NAOMI: [fzerox-naomi](https://github.com/0skarzer0/fzerox-naomi)); `fzx` controls (START on release, lever back = accelerate, forward = boost, pedals = lean Z/R; with START: lever = up/down, brake = air brake, gas = Z+R, wheel = cameras) (2026-11-27) | not tried yet: first upload (picture, sound and controls only seen in Flycast) |
| `dc-vr32x_dc2naomict` | Virtua Racing Deluxe (32X) on the core of VirtuaRacingDeluxeEnhanced (PicoDrive + the race 3D in C, drawn by the PowerVR): [vr32x-naomi](https://github.com/0skarzer0/vr32x-naomi); pre-recorded music; `wheelud` controls like a 3-button Mega Drive pad (analog wheel and pedals; lever = gears up/down, gas = B, brake = A, START on release, START with the gas pressed = view) (2026-12-02) | ✅ race at 60, menus 25-35, music fine (2026-12-02); new controls uploaded, not tried yet |
| `dc-rr_dc2naomict` | Ridge Racer (PlayStation, SLPS-00001) on kazuyette's decompilation: [rr-naomi](https://github.com/0skarzer0/rr-naomi); as a neGcon: wheel, gas = I, brake = II, lever = up/down (gears), START + lever = B/A; with effects and music (`MUSIC.BIN` in the image, 48 MB); fps counter | plays on the board (2026-12-03) at 30 fps, music tested (the user: perfect); graphics fixed (the user, 2026-12-03); 2026-12-04: sky and road lines (not seen yet), the 12 cars and the black one unlocked, records in the VMU (`.vmu` next to it) |
| `dc-240p_dc2naomict` | 240p Test Suite (Artemio Urbina, Dreamcast version) **built from its sources for the NAOMI** ([dc2naomi/homebrew/240p](https://github.com/0skarzer0/dc2naomi/tree/main/homebrew/240p)): starts in 480p with scanlines (31 kHz monitor); `nes` control profile, emulated VMU for its settings | ✅ works on the board (2026-12-03) |
| `h-or2006_dc2naomi` | OutRun 2006 Coast 2 Coast, ArkRetro's demo v24 | 🧪 |
| `h-or37_dc2naomict` | OutRun 2006 Coast 2 Coast, ArkRetro's demo v37: 4 of its 28 long songs (the others play as one of those four) | 🧪 |
| `h-orc2c8_dc2naomict` | OutRun 2006 Coast 2 Coast "Turbo v3" by ArkRetro **built from its sources for the NAOMI** (dc2naomi/homebrew/orc2cdc): locked 30 fps, 32 MB of RAM, no movies or OutRunners, taxi included, 8 long songs at 22 kHz, road lines further away, scenery reflection and road shadows on the body, see-through glass, gear shift on the lever | 🧪 |

`/boot/roms/` also holds one file without a CSV row (not in the menu): `initiald_exp_reva_vcard.bin.gz`, a test
version. Deleted on 2026-12-02 at the user's request: `daytona_native_naomi`, `dc-mk64_dc2naomict`,
`dc-mk64dbg_dc2naomict` (`dc-mk64es` stays), `h-ssprint_nosound_mame4all_naomi`, `h-jvstest`, `h-nesterdc_naomi`, `dc-rush2049_9_dc2naomict` (with its `.vmu`) and the
`dc-jmsx2000_dc2naomict.vmu` save, which was damaged (replaced with a blank one from `vmutool.py format`; the `/boot` partition went read-only; repaired with
`fsck.vfat -a` after unmounting it).

#### Free play and silent attract in every image (2026-11-13)

With [`tools/sysdef_all.py`](https://github.com/0skarzer0/naomi-ct-patches/blob/main/tools/sysdef_all.py) the default
settings of the 8 regions (free play, silent attract) were changed in the header of **49 of the 50 images**; the 50th
(King of Route 66) is corrupt. The originals are in `/boot/roms_orig/` on the Pi. The BIOS only applies those values
when the game changes, and some games also have their own sound setting in GAME ASSIGNMENTS. New images have to go
through the script too.

#### Second Raspberry Pi: standard NAOMI cabinet, `192.168.68.250` (2026-11-18)

Same operation on the other Pi (NetDIMM at `10.0.0.3`, two joysticks and 6 buttons per player), but with
[`tools/sysdef_inplace.py`](https://github.com/0skarzer0/naomi-ct-patches/blob/main/tools/sysdef_inplace.py): the
images are **overwritten without keeping originals** (so `romsinfo.csv` needs no change) and **only** NAOMI, NAOMI 2
and Atomiswave images (prefixes `aw-`, `n1-`, `n2-`) are patched. Dreamcast conversions (`dc-*`) and homebrew (`h-*`)
are left alone on that Pi.

Result over 190 images (headers checked one by one): **159 patched**; 29 dc2naomi/homebrew with the header zone at
zeros (they were patched by mistake and **reconstructed**, see below); **2 untouched** because they have no NAOMI
header: `n1-ninja_assault-[25469801_NJA3_Ver.A]` and `n1-the_house_of_the_dead_2-[834-13636]`.

Lessons: always filter by prefix before overwriting in bulk (with no originals, undoing it means rebuilding the
header); the Pi rebooted halfway and left a `*.tmp` (delete it and relaunch; it skips what is done). Details in the
[naomi-ct-patches HANDOFF](https://github.com/0skarzer0/naomi-ct-patches/blob/main/HANDOFF.md).

2026-11-19: ERROR 02 ("THIS GAME IS NOT ACCEPTABLE BY MAIN BOARD") on Japan-only images: fixed with
[`tools/region_ff.py`](https://github.com/0skarzer0/naomi-ct-patches/blob/main/tools/region_ff.py) on Capcom vs SNK Pro
(✅ on the board), Guilty Gear XX #Reload and VF4 Evolution Ver.B. Only VF4 Ver.B, Evolution Ver.B and Final Tuned
Ver.B remain, and the CSV has one row per file (174).

#### Initial D: hangs in attract mode after a game (2026-11-12)

After a game, in attract mode (replay), the game hangs the same way with the **original unpatched** dump, with the
control patch and with the virtual reader, so it is not the patches. It matches what was published on arcade-projects
about the old multi-region BIOS on the NAOMI 2 (Initial D 3 and Spawn; v2.01, rev C/H, fixes it). The board's BIOS
version is still to be checked (test menu, SYSTEM INFORMATION). Same underlying problem as 18 Wheeler.

The details of each conversion (patches, sizes, saves, tests) are in the
[dc2naomi HANDOFF](https://github.com/0skarzer0/dc2naomi/blob/main/HANDOFF.md).
