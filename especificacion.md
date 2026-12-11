# Mod de terror para Minecraft Java — Especificación

**Nombre del mod:** La Cueva que Respira
**Mod id:** `cuevaquesrespira` (sin espacios, sin mayúsculas)
**Versión del juego:** Minecraft Java 1.21.x
**Cargador de mods:** Fabric
**Lenguaje:** Java 21, compilado con Gradle
**Lado:** funciona en un jugador. En servidor debe funcionar, pero el diseño es para jugar solo.

El mod NO agrega armas nuevas, NO agrega jefes, NO agrega armadura. El terror sale de la oscuridad, el ruido y la soledad.

---

## 1. Estructura del proyecto

```
cueva-que-respira/
├── build.gradle
├── settings.gradle
├── gradle.properties
└── src/main/
    ├── java/net/cuevaquesrespira/
    │   ├── CuevaQueRespira.java        (entrada del mod)
    │   ├── entity/                     (criaturas)
    │   ├── sound/                      (sonidos y reproducción)
    │   ├── event/                      (reglas del mundo)
    │   ├── config/                     (opciones del jugador)
    │   └── registry/                   (registro de entidades, sonidos, items)
    └── resources/
        ├── fabric.mod.json
        ├── cave_que_respira.mixins.json  (opcional: solo si se usan mixins)
        ├── assets/cuevaquesrespira/
        │   ├── lang/es_mx.json, en_us.json
        │   ├── sounds.json
        │   ├── sounds/                 (archivos .ogg)
        │   ├── textures/entity/        (texturas de criaturas)
        │   └── textures/item/          (texturas de items)
        └── data/cuevaquesrespira/
            ├── recipe/                 (recetas)
            └── advancement/            (logros)
```

Regla: todo nombre de archivo de sonido en minúsculas y con guion bajo.

### 1.1 El archivo que detecta el mod

Minecraft reconoce el mod por **un solo archivo**: `fabric.mod.json`. Es texto, no es Java. Va en `src/main/resources/`.

Contenido mínimo:

```json
{
  "schemaVersion": 1,
  "id": "cuevaquesrespira",
  "version": "0.1.0",
  "name": "La Cueva que Respira",
  "description": "Mod de terror para cuevas.",
  "authors": ["Bryan"],
  "license": "MIT",
  "environment": "*",
  "entrypoints": {
    "main": ["net.cuevaquesrespira.CuevaQueRespira"]
  },
  "depends": {
    "fabricloader": ">=0.16.0",
    "fabric-api": "*",
    "minecraft": "~1.21"
  }
}
```

Si falta este archivo, Minecraft no ve el mod. Si el `id` de aquí no es igual al mod id del proyecto, el mod no carga.

### 1.2 El archivo Java que arranca el mod

Solo **una clase** arranca el mod: `CuevaQueRespira.java`, en `src/main/java/net/cuevaquesrespira/`. Las demás clases Java (criaturas, sonidos, reglas) son apoyo: no detectan el mod, solo trabajan.

```java
package net.cuevaquesrespira;

import net.fabricmc.api.ModInitializer;

public class CuevaQueRespira implements ModInitializer {
    public static final String MOD_ID = "cuevaquesrespira";

    @Override
    public void onInitialize() {
        // Aquí se registran criaturas, sonidos, items y recetas.
    }
}
```

Ese nombre debe ser idéntico al `entrypoints.main` de `fabric.mod.json`.

### 1.3 Qué archivo se instala

El jugador instala **un solo `.jar`**: el resultado de compilar todo el proyecto con Gradle. No se instalan archivos `.java` sueltos.

Para que el mod funcione también hace falta el `.jar` de **Fabric API**, que es otro mod aparte y va en la misma carpeta `mods`.

---

## 2. Criaturas

Todas aparecen solo bajo tierra (`y < 40`) y solo si no hay luz del sol. Ninguna aparece en el Nether ni en el End.

### 2.1 El Que Escucha (`escucha`)

La criatura principal. No te ve. Te oye.

| Propiedad | Valor |
|---|---|
| Vida | 30 (15 corazones) |
| Daño | 6 (3 corazones) |
| Velocidad | 0.21 (un poco menos que un zombi) |
| Altura / ancho | 2.2 / 0.7 |
| Aparece | cuevas oscuras, un jugador solo, cada 4–9 minutos |
| Máximo a la vez | 1 por jugador |
| Se quema con el sol | No. Se desvanece al salir a la superficie. |

**Comportamiento:**

1. Nace lejos del jugador (entre 20 y 40 bloques) y camina lento hacia el último ruido que oyó.
2. Si el jugador hace ruido fuerte a menos de 25 bloques, la criatura va directo hacia ese punto.
3. Si el jugador se queda quieto y agachado 12 segundos, la criatura pierde el rastro, da una vuelta y se va. Desaparece sin sonido.
4. Si llega a 2 bloques del jugador, ataca una vez y se retira. No persigue sin parar.
5. Sufre daño normal, pero al morir no suelta nada y deja un sonido grave.

**Qué cuenta como ruido:**

| Acción | Ruido |
|---|---|
| Correr | alto |
| Picar piedra o mineral | alto |
| Atacar | alto |
| Saltar | medio |
| Caminar | bajo |
| Agacharse y caminar | casi nada |

### 2.2 Lo Que Mira (`mirada`)

Criatura pasiva y silenciosa. Solo se queda quieta y te observa desde lejos.

| Propiedad | Valor |
|---|---|
| Vida | 10 |
| Daño | 0 |
| Aparece | cuando el nivel de locura del jugador pasa de 50 |
| Máximo a la vez | 3 |
| Ataca | nunca |

**Comportamiento:**

1. Aparece a 15–30 bloques, siempre en un lugar que el jugador pueda ver si gira la cabeza.
2. No se mueve. Solo gira la cabeza para seguir al jugador.
3. Si el jugador la mira fijo 3 segundos, se desvanece en humo negro y sube la locura en 5.
4. Si el jugador se acerca a menos de 5 bloques, también se desvanece.
5. No se puede lastimar. Los golpes la atraviesan.

### 2.3 La Aparición (`aparicion`)

El único susto de verdad. Muy rara. Una sola vez por partida.

| Propiedad | Valor |
|---|---|
| Vida | 1 |
| Daño | 0 |
| Aparece | bajo tierra, después de 3 horas de juego, 1 sola vez |
| Duración | 4 segundos y desaparece |

**Comportamiento:**

1. Se coloca justo detrás del jugador, a 3 bloques, sin sonido de aparición.
2. Al girar la vista, hay una figura inmóvil con la cara borrosa.
3. Suena un drone bajo, no un grito.
4. A los 4 segundos se desvanece. El jugador recibe el efecto "Marcado" para siempre.
5. **Marcado:** el mundo del jugador cambia un poco. Las antorchas duran la mitad, y El Que Escucha aparece el doble de seguido. No se puede quitar.

---

## 3. Sonidos

Todos los archivos en `.ogg`, mono, 44.1 kHz, normalizados a −6 dB. Sin música de fondo.

### 3.1 Archivos necesarios

| Archivo | Uso | Duración | Notas |
|---|---|---|---|
| `ambient_cueva_1.ogg` | ambiente bajo tierra | 40 s | goteo lento, viento lejano |
| `ambient_cueva_2.ogg` | ambiente bajo tierra | 35 s | crujido de roca, muy bajo |
| `susurro_1.ogg` | jugador con locura alta | 3 s | voz incomprensible, casi al oído |
| `susurro_2.ogg` | jugador con locura alta | 2.5 s | otra voz, distinta |
| `pasos_lejos_1.ogg` | tensión | 5 s | pasos lentos sobre piedra |
| `roca_cae_1.ogg` | tensión | 1.5 s | piedra que se desprende |
| `respira_cerca.ogg` | criatura cerca | 4 s | respiración lenta y pesada |
| `escucha_gruñido.ogg` | ataque | 1 s | grave, sin grito |
| `escucha_muerte.ogg` | la criatura muere | 2 s | tono que baja hasta el silencio |
| `escucha_desaparece.ogg` | se retira | 1.5 s | aire, nada más |
| `mirada_aparece.ogg` | Lo Que Mira nace | 1 s | casi imperceptible |
| `mirada_desvanece.ogg` | se va | 1 s | humo, suave |
| `aparicion_drone.ogg` | la Aparición | 4 s | drone bajo, sin picos |
| `corazon_latido.ogg` | peligro | 6 s | latido lento de corazón |

### 3.2 Reglas de reproducción

- Los sonidos de ambiente suenan cada 60–140 segundos, con volumen bajo.
- Los sonidos de tensión solo suenan si el jugador está bajo tierra y con luz menor a 4.
- Los susurros solo suenan con locura mayor a 30. Se oyen desde una dirección al azar, nunca desde la criatura.
- Nunca dos sonidos de susto en menos de 45 segundos.
- El latido solo suena si El Que Escucha está a menos de 15 bloques.
- La música de Minecraft se apaga bajo tierra cuando el mod está activo.
- Todo el audio se puede bajar por separado en el menú de opciones del mod.

### 3.3 Volumen sugerido

Ambiente 0.35 · tensión 0.5 · susurros 0.6 · criatura 0.9 · aparición 0.8.

---

## 4. Reglas del mundo

### 4.1 Luz

1. Bajo tierra, la luz natural no existe. El mod no toca esto.
2. Una antorcha colocada bajo tierra por el jugador dura **8 minutos** y luego se apaga. No se puede recargar, hay que poner otra.
3. Con la marca de La Aparición, la antorcha dura **4 minutos**.
4. Las antorchas puestas por el jugador en la superficie no se apagan.

### 4.2 Locura

Cada jugador tiene un nivel de locura de 0 a 100.

| Situación | Cambio |
|---|---|
| A oscuras (luz 0) | +1 cada 10 s |
| Luz de 1 a 4 | +1 cada 25 s |
| Luz de 5 o más | −1 cada 10 s |
| Dormir | −40 |
| Comer pan, sopa o estofado | −10 |
| Ver Lo Que Mira | +5 |
| Bajo tierra más de 10 min seguidos | +1 cada 30 s extra |

**Efectos por nivel:**

- **0–29:** nada.
- **30–49:** susurros y pasos lejanos. El cielo se ve un poco más opaco al salir.
- **50–74:** aparece Lo Que Mira. La visión se cierra un poco en los bordes.
- **75–99:** el campo de visión tiembla, el sonido se apaga por momentos, se ven figuras al borde de la vista.
- **100:** el jugador empieza a perder vida lenta (1 cada 8 s) hasta dormir o llegar a luz 10.

El nivel de locura se guarda con el jugador y no baja por morir.

### 4.3 El Que Escucha: aparición

1. Solo de noche bajo tierra, o de día a `y < 40`.
2. Nunca aparece a menos de 20 bloques de una cama.
3. Nunca aparece en los primeros 10 minutos de una partida nueva.
4. Nunca aparece en modo creativo ni espectador.
5. Nunca aparece si el jugador tiene el efecto de luz (antorcha en la mano no cuenta).

### 4.4 Aparición única

1. Solo una vez por partida y por mundo, guardado en `world/data/cuevaquesrespira.dat`.
2. Requiere 180 minutos jugados bajo tierra.
3. No puede salir en los primeros 60 minutos.
4. No puede salir en modo pacífico.

### 4.5 Compatibilidad

- El mod funciona con mundos ya creados.
- No borra bloques ni cambia el terreno generado.
- Se puede desactivar cada regla en el archivo de configuración.
- En modo pacífico no aparece ninguna criatura, pero la locura y las antorchas siguen.

---

## 5. Items y recetas

### 5.1 Item nuevo: Vela de Sebo (`vela_sebo`)

Una vela débil que alumbra poco pero **no se apaga** y **baja la locura** mientras esté encendida.

| Propiedad | Valor |
|---|---|
| Luz | 7 |
| Duración | 30 minutos |
| Locura | −1 cada 15 s si estás a menos de 5 bloques |
| Se apaga con agua | Sí |

**Receta (mesa de crafteo):**

```
[ ] [ sebo ] [ ]
[ ] [ palo ] [ ]
[ ] [ sebo ] [ ]
```
`sebo` es un item nuevo que sueltan las vacas y las ovejas (1 por animal, 25 % de probabilidad).

**Alternativa sin el item sebo:** usar `minecraft:honeycomb` en lugar de sebo, para no agregar dos items. Elegir una de las dos.

### 5.2 Receta: Antorcha de miedo (`antorchamiedo`)

Antorcha normal que dura 16 minutos en vez de 8, pero alumbra menos (luz 10 en vez de 14).

```
[ ] [ carbon ] [ ]
[ ] [ palo ]   [ ]
[ ] [ polvora ] [ ]
```
La pólvora hace que arda más lento. Una sola pólvora rinde 4 antorchas.

### 5.3 Receta: Té de raíz (`te_raiz`)

Baja la locura en 25 al beberlo. No cura vida.

```
[ ] [ raiz ]  [ ]
[ ] [ botella de agua ] [ ]
[ ] [ azucar ] [ ]
```
`raiz` = `minecraft:mangrove_roots`. Rinde 1.

### 5.4 Receta: Campana de hueso (`campana_hueso`)

Item que se coloca en el suelo. Si El Que Escucha pasa a menos de 8 bloques, suena y lo ahuyenta 30 bloques. Se rompe tras 3 usos.

```
[ ] [ hueso ] [ ]
[ ] [ hierro ] [ ]
[ ] [ piedra ] [ ]
```

### 5.5 Nada de esto da armas

No hay espadas nuevas, ni picos nuevos, ni armadura. El jugador se defiende con lo que ya tiene en Minecraft.

---

## 6. Logros (advancements)

| Logro | Cómo se consigue | Texto |
|---|---|---|
| `oido` | El Que Escucha te ataca por primera vez | "Te oyó" |
| `silencio` | El Que Escucha pierde tu rastro | "El silencio funciona" |
| `visto` | Lo Que Mira desaparece porque la miraste | "No debiste mirar" |
| `marcado` | Ves La Aparición | "Ahora te conoce" |
| `cuerdamente` | Llegas a locura 0 después de haber pasado de 75 | "Otra vez tú" |

Todos ocultos hasta conseguirse. Ninguno da recompensa.

---

## 7. Configuración

Archivo `config/cuevaquesrespira.json`, se genera solo:

```json
{
  "criaturas_activas": true,
  "locura_activa": true,
  "antorchas_se_apagan": true,
  "aparicion_unica": true,
  "volumen_ambiente": 0.35,
  "volumen_sustos": 0.8,
  "minutos_para_escucha": 4,
  "minutos_antorcha": 8
}
```

Todo se puede cambiar desde el menú de opciones del mod, sin editar el archivo.

---

## 8. Orden de trabajo sugerido

1. Proyecto Fabric que compila y arranca vacío.
2. Registrar entidad `escucha` con su modelo y textura. Probar que aparece y ataca.
3. Sistema de ruido: que `escucha` siga el ruido y pierda el rastro.
4. Ambiente y sonidos de tensión.
5. Sistema de locura con sus 5 niveles.
6. Entidad `mirada`.
7. Antorchas que se apagan y vela nueva.
8. Recetas y logros.
9. Entidad `aparicion` y marca permanente.
10. Configuración y pruebas finales.

---

## 9. Cómo saber que está listo

- [ ] El mod compila sin errores y carga en Minecraft 1.21.x con Fabric.
- [ ] El juego no se cierra al aparecer cada criatura.
- [ ] El Que Escucha te encuentra si corres y te pierde si te agachas 12 s.
- [ ] La locura sube a oscuras y baja durmiendo.
- [ ] Las antorchas se apagan a los 8 minutos bajo tierra y no en la superficie.
- [ ] Cada sonido suena una vez, sin repetirse ni cortarse.
- [ ] La Aparición sale una sola vez y la marca se queda al morir y al reiniciar.
- [ ] En modo pacífico no sale ninguna criatura.
- [ ] El mundo no se corrompe al quitar el mod.
- [ ] Funciona en un mundo ya creado antes del mod.

---

## 10. Texturas

No hacen falta texturas complejas.

- `escucha`: figura delgada y alta, gris oscuro, sin cara, con brazos largos. 64×64.
- `mirada`: cuerpo negro mate con dos puntos blancos por ojos. 32×32.
- `aparicion`: silueta negra con la cara cubierta de estática. 64×64.
- `vela_sebo`, `campana_hueso`, `te_raiz`: textura simple de 16×16.

Si no hay artista, empezar con texturas planas de color y reemplazar después. La forma del modelo importa más que el detalle.
