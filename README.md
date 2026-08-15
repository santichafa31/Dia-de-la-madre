<!DOCTYPE html>
<html lang="es">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">

    <title>Para Mamá ❤️</title>

    <style>
        * {
            margin: 0;
            padding: 0;
            box-sizing: border-box;
        }

        body {
            min-height: 100vh;
            overflow: hidden;
            font-family: "Georgia", serif;
            background: linear-gradient(135deg, #ff758c, #ff7eb3, #ffc3a0);
            display: flex;
            justify-content: center;
            align-items: center;
        }

        /* Fondo brillante */
        .brillo {
            position: fixed;
            width: 100%;
            height: 100%;
            background:
                radial-gradient(circle at 20% 20%, rgba(255,255,255,.4), transparent 15%),
                radial-gradient(circle at 80% 30%, rgba(255,255,255,.3), transparent 15%),
                radial-gradient(circle at 50% 80%, rgba(255,255,255,.3), transparent 20%);
            pointer-events: none;
        }

        /* Tarjeta */
        .tarjeta {
            position: relative;
            width: min(90%, 700px);
            max-height: 90vh;
            overflow-y: auto;
            padding: 45px 35px;
            text-align: center;

            background: rgba(255, 255, 255, 0.93);
            border-radius: 30px;

            box-shadow:
                0 20px 60px rgba(120, 0, 50, .3),
                0 0 30px rgba(255,255,255,.5);

            animation: aparecer 2s ease;
            z-index: 5;
        }

        @keyframes aparecer {
            from {
                opacity: 0;
                transform: scale(.7) translateY(50px);
            }
            to {
                opacity: 1;
                transform: scale(1) translateY(0);
            }
        }

        .flor {
            font-size: 60px;
            animation: flotar 3s infinite ease-in-out;
        }

        @keyframes flotar {
            0%,100% {
                transform: translateY(0);
            }

            50% {
                transform: translateY(-12px);
            }
        }

        h1 {
            margin: 15px 0;
            font-size: clamp(32px, 7vw, 58px);
            color: #d6336c;
            text-shadow: 2px 2px 8px rgba(214,51,108,.25);
        }

        .subtitulo {
            color: #9c3157;
            font-size: 21px;
            margin-bottom: 25px;
        }

        .mensaje {
            color: #54263a;
            font-size: 18px;
            line-height: 1.8;
        }

        .mensaje strong {
            color: #d6336c;
        }

        .separador {
            margin: 25px auto;
            width: 150px;
            height: 3px;
            background: linear-gradient(to right, transparent, #d6336c, transparent);
        }

        .boton {
            margin-top: 30px;
            border: none;
            padding: 15px 30px;
            border-radius: 50px;

            background: linear-gradient(45deg, #d6336c, #ff4d88);
            color: white;

            font-size: 18px;
            font-weight: bold;
            cursor: pointer;

            box-shadow: 0 8px 20px rgba(214,51,108,.35);
            transition: .3s;
        }

        .boton:hover {
            transform: scale(1.08);
            box-shadow: 0 12px 25px rgba(214,51,108,.5);
        }

        #sorpresa {
            display: none;
            margin-top: 25px;
            animation: aparecer 1s ease;
        }

        .firma {
            margin-top: 30px;
            color: #c2185b;
            font-size: 25px;
            font-weight: bold;
        }

        /* Corazones */
        .corazon {
            position: fixed;
            bottom: -50px;
            font-size: 25px;
            animation: subir linear infinite;
            z-index: 1;
            pointer-events: none;
        }

        @keyframes subir {
            from {
                transform: translateY(0) rotate(0deg);
                opacity: 1;
            }

            to {
                transform: translateY(-110vh) rotate(360deg);
                opacity: 0;
            }
        }

        /* Estrellitas */
        .estrella {
            position: fixed;
            color: white;
            animation: brillar 2s infinite alternate;
            z-index: 1;
        }

        @keyframes brillar {
            from {
                opacity: .2;
                transform: scale(.7);
            }

            to {
                opacity: 1;
                transform: scale(1.4);
            }
        }

        @media (max-width: 500px) {
            .tarjeta {
                padding: 30px 20px;
            }

            .mensaje {
                font-size: 16px;
            }

            .subtitulo {
                font-size: 18px;
            }
        }
    </style>
</head>

<body>

<div class="brillo"></div>

<!-- Tarjeta principal -->
<div class="tarjeta">

    <div class="flor">🌷</div>

    <h1>Feliz Día, Mamá ❤️</h1>

    <div class="subtitulo">
        Una pequeña sorpresa hecha con muchísimo amor
    </div>

    <div class="separador"></div>

    <div class="mensaje">

        <p>
            Mamá, hoy queremos recordarte algo que quizás
            no te decimos todos los días...
        </p>

        <br>

        <p>
            <strong>¡Te queremos muchísimo! ❤️</strong>
        </p>

        <br>

        <p>
            Gracias por cada abrazo, cada consejo,
            cada sonrisa, cada momento y por todo el amor
            que nos das.
        </p>

        <br>

        <p>
            Eres una persona increíble y estamos muy
            agradecidos de tenerte en nuestras vidas.
        </p>

        <br>

        <p>
            Esperamos que este día esté lleno de felicidad,
            porque te mereces todo lo bonito del mundo.
            🌸✨
        </p>

    </div>

    <button class="boton" onclick="mostrarSorpresa()">
        💌 Abrir una sorpresa
    </button>

    <div id="sorpresa">

        <div class="separador"></div>

        <p class="mensaje">
            Mamá, pase lo que pase, siempre tendrás
            un lugar enorme en nuestros corazones. ❤️
        </p>

        <p class="firma">
            Con todo nuestro amor,<br>
            Santi & Gia 💕
        </p>

        <div style="font-size:45px; margin-top:20px;">
            🌹🌷💐🌷🌹
        </div>

    </div>

</div>

<script>

    function mostrarSorpresa() {

        document.getElementById("sorpresa").style.display = "block";

        crearCorazonesExtra();

        alert("❤️ ¡Te queremos muchísimo, mamá! ❤️");
    }


    // Crear corazones flotantes
    function crearCorazon() {

        const corazon = document.createElement("div");

        corazon.className = "corazon";

        const corazones = ["❤️", "💕", "💖", "💗", "💓"];

        corazon.innerHTML =
            corazones[Math.floor(Math.random() * corazones.length)];

        corazon.style.left = Math.random() * 100 + "vw";

        corazon.style.fontSize =
            (15 + Math.random() * 30) + "px";

        corazon.style.animationDuration =
            (5 + Math.random() * 6) + "s";

        document.body.appendChild(corazon);

        setTimeout(() => {
            corazon.remove();
        }, 12000);
    }


    // Corazones constantemente
    setInterval(crearCorazon, 500);


    // Crear estrellitas
    function crearEstrella() {

        const estrella = document.createElement("div");

        estrella.className = "estrella";

        estrella.innerHTML = "✦";

        estrella.style.left = Math.random() * 100 + "vw";

        estrella.style.top = Math.random() * 100 + "vh";

        estrella.style.fontSize =
            (10 + Math.random() * 20) + "px";

        estrella.style.animationDelay =
            Math.random() * 2 + "s";

        document.body.appendChild(estrella);
    }


    for (let i = 0; i < 35; i++) {
        crearEstrella();
    }


    // Muchos corazones cuando se abre la sorpresa
    function crearCorazonesExtra() {

        for (let i = 0; i < 40; i++) {

            setTimeout(() => {
                crearCorazon();
            }, i * 80);

        }
    }

</script>

</body>
</html>
