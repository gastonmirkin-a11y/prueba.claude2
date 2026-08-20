# Automatizaciones de la escribanía — arranque en tu Mac

**Etapa 1: seguimiento de expedientes del PJN.**

El objetivo concreto: que puedas abrir Claude en tu Mac, escribir *"fijate si hubo
novedades en mis expedientes"*, y que te conteste algo como *"de las 14 causas que seguís,
en 3 hubo movimiento desde el lunes: en la de Pérez se proveyó el escrito, en la de
Gutiérrez hay traslado, en la de Rodríguez se dictó sentencia"*.

Este documento tiene cuatro pasos. El único que requiere que hagas algo manual es el
primero. El segundo es copiar y pegar un texto.

---

## Paso 1 — Preparar la Mac

### 1.1 Instalar Claude Code

Si ya lo tenés instalado, saltá al 1.2.

Bajá la app de escritorio desde **https://claude.com/claude-code** e instalala como
cualquier programa de Mac. Al abrirla te va a pedir que inicies sesión con tu cuenta de
Claude — la misma con la que estás leyendo esto.

### 1.2 Crear la carpeta del proyecto

Abrí el Finder, andá a tu carpeta de usuario (la de la casita, `gastonmirkin`) y creá una
carpeta nueva llamada:

```
Automatizaciones-Escribania
```

Sin acentos y sin espacios. No es un capricho: los espacios y los acentos en nombres de
carpeta causan problemas raros en este tipo de herramientas, y no vale la pena pelearse
con eso el primer día.

### 1.3 Abrir Claude Code en esa carpeta

Abrí Claude Code y apuntalo a esa carpeta. La app te va a pedir que elijas un directorio
de trabajo cuando la abrís, o vas a tener una opción tipo "abrir carpeta" / "cambiar
directorio". Elegí `Automatizaciones-Escribania`.

**Cómo sabés que salió bien:** en algún lugar de la pantalla vas a ver el nombre de la
carpeta. Si le escribís *"¿en qué carpeta estás trabajando?"* te tiene que contestar con
esa ruta.

### 1.4 Lo que NO tenés que hacer

No instales Node, ni Playwright, ni nada por el estilo. Claude se encarga de eso en el
paso 2 y te va a ir avisando. Si en algún momento te pide la contraseña de tu Mac, es
normal: es para instalar programas, igual que cuando instalás cualquier app.

---

## Paso 2 — El texto para pegar

Copiá **todo** lo que está en el recuadro de abajo (desde `Quiero construir` hasta el
final) y pegalo en Claude Code, en la carpeta que creaste.

Es largo a propósito. Cada párrafo está ahí para que Claude no improvise una decisión que
importa — sobre todo las de seguridad.

---

```
Quiero construir una herramienta para automatizar el seguimiento de expedientes
digitales del Poder Judicial de la Nación (PJN). Soy escribano en la Ciudad de
Buenos Aires y no programo, así que necesito que me expliques todo en castellano
llano, sin jerga técnica, y que me avises antes de cada paso que requiera algo
de mí.

QUÉ TIENE QUE HACER
Que yo pueda decirte "fijate si hubo novedades en mis expedientes" y que vos:
1. Leas un listado de causas que voy a mantener en un archivo CSV.
2. Consultes cada una en el portal de consulta de causas del PJN.
3. Compares lo que encontrás con lo que había la vez anterior.
4. Me digas en cuáles hubo movimiento nuevo y qué pasó en cada una.

REGLAS QUE NO SE NEGOCIAN
1. Nunca guardes una contraseña mía en ningún archivo, ni cifrada ni en texto
   plano. Si hace falta una sesión autenticada, abrí el navegador, dejá que yo me
   loguee a mano, y guardá únicamente la cookie de sesión resultante en una
   carpeta "datos/" que quede fuera de todo control de versiones.
2. El navegador tiene que ser visible (headed), no oculto. Quiero ver qué hace.
3. Si aparece un captcha, el programa se detiene y me espera a que lo resuelva yo.
   No intentes resolverlo, ni evitarlo, ni buscar un servicio que lo resuelva.
4. Ritmo humano: una causa por vez, con una pausa de un par de segundos entre
   consultas. Nada en paralelo. No quiero generarle carga al servidor del PJN ni
   que mi acceso parezca un ataque.
5. Todos los selectores del portal (los "nombres" internos de los campos y botones
   de la página) tienen que vivir en UN solo archivo de configuración, separado
   del programa. Estos sitios cambian sin aviso, y cuando se rompa quiero que
   arreglemos un archivo y no que reescribamos todo.

CÓMO EMPEZAR
Primero explorá el portal real de consulta de causas del PJN con el navegador y
contame qué encontraste: qué campos tiene el formulario de búsqueda, si hay
captcha, si la consulta pública alcanza o si hay que estar logueado para ver el
detalle de las actuaciones. No escribas código hasta haber mirado la página de
verdad. Si algo no se puede hacer, quiero saberlo ahora y no después.

Después pedime UN número de expediente mío para probar, y hacé que funcione esa
sola causa de punta a punta: buscarla, entrar, leer la carátula, el juzgado y la
lista de actuaciones con fecha y descripción, y mostrármelo en pantalla.

Recién cuando eso ande, agregá el resto: el archivo CSV con varias causas, el
guardado del estado de cada consulta para poder comparar, y el informe de
novedades. El informe lo quiero en dos formas: un resumen en pantalla, y un
archivo HTML con nombre fechado (por ejemplo novedades-2026-08-20.html) guardado
en datos/salidas/, que yo pueda abrir con doble clic. Ningún archivo del proyecto
se debe llamar index.html.

ESTRUCTURA QUE QUIERO
Automatizaciones-Escribania/
  CLAUDE.md               -> explicación para vos mismo en futuras sesiones
  causas.csv              -> mi listado, con columnas expediente, anio,
                             jurisdiccion, fuero, caratula_corta, notas
  config/selectores.json  -> lo único a retocar si el portal cambia
  src/                    -> el programa
  datos/                  -> estado guardado e informes (nunca versionado)
  docs/                   -> explicación en castellano de cómo funciona

El CLAUDE.md es importante: escribilo pensando en que en tres meses voy a abrir
esta carpeta y decirte "fijate novedades", y vos vas a tener que saber qué
significa eso sin que yo te lo explique de nuevo.

HERRAMIENTAS
Fijate qué hay instalado en mi Mac y instalá lo que falte (Node y Playwright,
salvo que veas una razón para elegir otra cosa). Avisame antes de instalar y
explicame en una línea qué es cada cosa.

CÓMO TRABAJAR CONMIGO
Andá de a poco y mostrame resultados intermedios. Prefiero ver una causa
funcionando en media hora que un sistema completo en cuatro horas. Cuando algo
te resulte ambiguo, preguntame en vez de suponer. Y cuando termines un pedazo,
decime qué probaste y cómo verificaste que anda — no me digas "listo" si no lo
comprobaste contra la pantalla del portal.
```

---

## Paso 3 — Verificar que anda de verdad

Tres pruebas. Hacelas en orden. **Que el programa no dé error no prueba nada**; lo que
prueba algo es que los datos coincidan con la realidad.

**Prueba 1 — Una causa que conozcas.**
Poné una sola causa tuya en el CSV, de una que sepas de memoria cómo viene. Pedile
*"fijate novedades"*. La carátula, el juzgado y las últimas actuaciones tienen que
coincidir con lo que ves a ojo entrando al portal vos mismo. Abrí el portal en paralelo y
comparalo. Si no coincide, está mal, aunque no haya dado ningún error.

**Prueba 2 — Dos veces seguidas.**
Pedíselo de nuevo, sin que haya pasado nada. Tiene que decir "sin novedades". Esto prueba
que no te va a avisar dos veces de lo mismo, que es lo que haría inservible la herramienta.

**Prueba 3 — Una causa con movimiento reciente.**
Si tenés alguna donde sepas que hubo actuación esta semana, agregala. Tiene que aparecer
listada como novedad, con la descripción correcta.

Si alguna de las tres falla, contale a Claude exactamente qué esperabas y qué te mostró.
Esa información es lo que necesita para arreglarlo.

---

## Paso 4 — Cómo seguimos

Una vez que la etapa 1 esté rodada y le tengas confianza, siguen estas, en este orden:

**Etapa 2 — Informes del RPI CABA (Formulario 1 Web).**
Pedir informes de dominio y gravámenes a partir de un listado de matrículas, con el
circuito de pago online. Es parecido en dificultad a lo del PJN.

**Etapa 3 — Minutas del RPI CABA.**
La de mayor ahorro de tiempo y la más laboriosa. La idea es cargar los datos de la
escritura una sola vez y que de ahí salga la minuta, en vez de recopiarlos. **Para
encarar esto voy a necesitar que me pases tres o cuatro minutas reales tuyas** (podés
tacharles los datos de las partes), para entender qué campos usás realmente y de dónde
sale cada uno.

**Etapa 4 — Que corra solo.**
Todas las mañanas a las 8, y el informe te llega por mail sin que hagas nada. Esto va al
final a propósito: automatizar algo en lo que todavía no confiás solo sirve para que
dejes de mirarlo.

**Lo que dejo para el final de todo:** la presentación digital notarial con token de firma.
Es la más delicada de las tres, porque ahí no estás leyendo información sino presentando
un documento con tu firma. No la toco hasta que el resto esté rodado y sepas bien cómo se
comporta la herramienta.

---

## Una nota sobre por qué esto no está en internet

Esta herramienta vive solo en tu Mac. No hay ninguna página web, ninguna dirección a la
que entrar, y nada se sube a ningún servidor. Tu web de la escribanía
(`gastonmirkin-a11y.github.io/prueba.claude3/`) es un proyecto completamente separado, en
otro repositorio, y esto no la toca ni la afecta.

La razón de fondo es de seguridad: acá van a pasar tus credenciales del PJN, y más
adelante las del RPI. Cuanto menos salga de tu máquina, mejor.
