# Complutum en el móvil · Ruta digital

Página web autocontenida para el **apartado 3** de la ficha de la práctica externa
(Herencia Material: Introducción a la Arqueología, UAM, curso 2026-27).

**En línea:** <https://ozelopez.github.io/ruta-complutum/>

## Qué contiene

| Archivo | Qué es |
|---|---|
| `index.html` | La ruta: mapa interactivo, 5 paradas, vídeo del liberto, selector fotorrealista/acuarela y QR dinámico. |
| `img/01_vista_aerea.jpg` | Reconstrucción fotorrealista · vista aérea (portada). |
| `img/02_conjunto_forense.jpg` | Reconstrucción fotorrealista · conjunto forense. |
| `img/03_casa_grifos_interior.jpg` | Reconstrucción fotorrealista · salón de la Casa de los Grifos. |
| `img/04_casa_hippolytus.jpg` | Reconstrucción fotorrealista · peristilo de Hippolytus. |
| `img/05_liberto.jpg` | Fotograma/imagen inicial del liberto (póster del vídeo). |
| `img/acuarela_0*.jpg` | Las cuatro reconstrucciones en acuarela arqueológica (para comparar). |
| `img/actual_grifos_*.jpg` | Tres fotografías reales de la Casa de los Grifos (visita de diciembre de 2026). |
| `img/actual_foro_*.jpg` | Foro: columnas y viviendas, nave de protección y panel 1970/2021. |
| `img/actual_anti_*.jpg` | Antiquarium: sala, vitrina «La cocina» y mosaico de la necrópolis norte. |
| `img/actual_hippo_*.jpg` | Hippolytus: nave de protección, columna y mosaico del peristilo. |
| `img/actual_marpa_*.jpg` | MARPA: mosaico de Leda (foto de Mario Torquemada) y Pátera de Titulcia (Outisnn, CC BY 3.0, Wikimedia Commons). |
| `img/liberto.mp4` | Vídeo de 10 s del liberto (720p, con el audio original). |
| `img/skyline.jpg` | Skyline hipotético hacia el 300 d. C., con código de certeza. |

## Ver en local

```bash
python3 -m http.server 8000
# abre http://localhost:8000
```

No abras `index.html` con doble clic si quieres probar el QR y el vídeo:
con `file://` el QR codifica una ruta local. Con el servidor local funciona todo
salvo que el QR seguirá apuntando a `localhost`; para un QR público hay que publicar.

## Repositorio

El proyecto ya está inicializado como repositorio git (`main`) con un primer
commit. Para publicarlo en GitHub:

```bash
# crea el repositorio vacío en GitHub y conecta el remoto
gh repo create ruta-complutum --public --source=. --remote=origin --push
# o, si el repositorio ya existe:
git remote add origin git@github.com:<usuario>/ruta-complutum.git
git push -u origin main
```

## Publicar (para tener enlace público + QR)

La carpeta está lista para cualquier alojamiento estático. Opciones sin instalar nada:

1. **Netlify Drop** (la más rápida): entra en <https://app.netlify.com/drop> y arrastra
   la carpeta `ruta_complutum` completa. Te da una URL pública al instante.
2. **GitHub Pages**: este repositorio ya está preparado. Súbelo y activa
   *Settings → Pages → Deploy from a branch → main / (root)*. La URL será
   `https://<usuario>.github.io/<repositorio>/`.
3. **Google Sites**: inserta la página como *Embed → código* o sube los archivos a
   Drive y enlaza.

Una vez publicada, abre la URL pública: el QR de la sección «Comparte» se genera
solo con esa dirección. El botón **Imprimir o guardar en PDF** sirve para la ficha.

> El **mapa es un esquema SVG autocontenido**: no usa teselas, claves de API ni
> conexión. Solo el QR y las fuentes cargan desde CDN; si fallan, la página muestra
> la URL y sigue funcionando con las fuentes del sistema.

## Notas de método y avisos

- Las reconstrucciones son **ilustraciones hipotéticas generadas con IA**; no son
  documentación arqueológica. Así se indica en la página y en cada pieza.
- El **estilo no añade certeza**: fotorrealista y acuarela parten del mismo grado
  de hipótesis. El selector está para comparar, no para jerarquizar.
- La **Casa de los Grifos está cerrada al público** mientras se investiga y se
  trabaja en ella; la ficha lo dice.
- **Audio del vídeo**: se conserva el audio sintético original. Contiene la
  pronunciación «visitentes» en lugar de «visitantes». Se probó una locución
  alternativa en español (ElevenLabs), pero no hay voces con acento peninsular en
  el catálogo y se prefirió mantener el audio original. La alternativa queda en
  `assets/video/alternativa_vo_es.mp3` y `alternativa_video_vo_es_1080p.mp4` por si
  se quiere recuperar.
- **Coordenadas**: OpenStreetMap (foro, Casa de los Grifos, Antiquarium, Plaza de
  las Bernardas) y Wikipedia en español (Casa de Hippolytus). Verificar antes de
  imprimir cartelería.
- **Créditos de imagen**: DaVinci AI (Nano Banana 3 para las imágenes, Magi 2 para
  el vídeo). Textos, mapa y edición: Claude.

## Coste de generación (DaVinci AI)

- Desglose: 5 imágenes fotorrealistas 2K (95 cr) + 4 acuarelas 2K (76 cr) + vídeo de
  10 s 1080p (170 cr) + locución alternativa probada y descartada (25 cr)
  ≈ **366 créditos**.
- Saldo real al terminar: **143 créditos** (se partía de 899). El consumo fue mayor
  que el desglose teórico por los reintentos que impuso el límite de 2 generaciones
  simultáneas del plan.
