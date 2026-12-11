
<!DOCTYPE html>
<html lang="es">

<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">

    <title>Herrería Vázquez 13</title>

    <style>

        * {
            margin: 0;
            padding: 0;
            box-sizing: border-box;
        }

        body {
            font-family: Arial, sans-serif;
            background: #f4f8ff;
            color: #222;
        }

        /* ENCABEZADO */

        header {
            background: #123d72;
            color: white;
            text-align: center;
            padding: 30px 15px;
        }

        header h1 {
            font-size: 36px;
            margin-bottom: 10px;
        }

        header p {
            font-size: 16px;
        }

        /* MENU */

        nav {
            background: white;
            padding: 18px;
            text-align: center;
            box-shadow: 0 2px 8px #0001;
        }

        nav a {
            color: #123d72;
            text-decoration: none;
            margin: 12px;
            font-weight: bold;
        }

        nav a:hover {
            color: #3984d8;
        }

        /* PORTADA */

        .inicio {
            background:
            linear-gradient(#123d7299, #123d7299),
            url("imagenes/portada.jpg");

            background-size: cover;
            background-position: center;

            padding: 130px 20px;
            color: white;
            text-align: center;
        }

        .inicio h2 {
            font-size: 40px;
            margin-bottom: 20px;
        }

        .inicio p {
            font-size: 19px;
        }

        /* SECCIONES */

        section {
            padding: 55px 20px;
            text-align: center;
        }

        section h2 {
            color: #123d72;
            font-size: 30px;
            margin-bottom: 25px;
        }

        /* GALERIA */

        .galeria {
            display: grid;
            grid-template-columns:
            repeat(auto-fit, minmax(230px, 1fr));

            gap: 22px;
            max-width: 1100px;
            margin: auto;
        }

        .trabajo {
            background: white;
            border-radius: 12px;
            overflow: hidden;
            box-shadow: 0 3px 12px #0002;
            transition: transform .3s;
        }

        .trabajo:hover {
            transform: translateY(-5px);
        }

        .trabajo img {
            width: 100%;
            height: 230px;
            object-fit: cover;
        }

        .trabajo h3 {
            padding: 18px;
            color: #123d72;
        }

        /* NOSOTROS */

        .nosotros {
            background: #e2edfc;
        }

        .nosotros p {
            max-width: 800px;
            margin: auto;
            line-height: 1.8;
            font-size: 18px;
        }

        /* FORMULARIO */

        .formulario {
            background: white;
        }

        .formulario p {
            margin-bottom: 20px;
        }

        form {
            max-width: 600px;
            margin: auto;
            padding: 30px;
            background: #eaf2fc;
            border-radius: 15px;
            box-shadow: 0 3px 12px #0002;
            text-align: left;
        }

        form label {
            display: block;
            margin-top: 17px;
            color: #123d72;
            font-weight: bold;
        }

        form input,
        form select,
        form textarea {
            width: 100%;
            padding: 14px;
            margin-top: 8px;
            border: 1px solid #b5c9e3;
            border-radius: 7px;
            font-size: 15px;
            font-family: Arial;
        }

        form textarea {
            height: 110px;
            resize: vertical;
        }

        .boton {
            display: block;
            width: 100%;
            padding: 16px;
            margin-top: 25px;
            border: none;
            border-radius: 8px;
            background: #123d72;
            color: white;
            font-size: 17px;
            font-weight: bold;
            cursor: pointer;
        }

        .boton:hover {
            background: #205b9e;
        }

        /* WHATSAPP */

        .whatsapp {
            background: #e9f5ec;
        }

        .whatsapp p {
            font-size: 17px;
        }

        .boton-whatsapp {
            display: inline-block;
            background: #25D366;
            color: white;
            padding: 17px 30px;
            border-radius: 8px;
            text-decoration: none;
            font-size: 18px;
            font-weight: bold;
            margin-top: 22px;
        }

        .boton-whatsapp:hover {
            background: #1eae53;
        }

        /* FACEBOOK */

        .facebook {
            background: #e2edfc;
        }

        .facebook p {
            font-size: 17px;
            line-height: 1.6;
        }

        .boton-facebook {
            display: inline-block;
            background: #1877F2;
            color: white;
            padding: 17px 30px;
            border-radius: 8px;
            text-decoration: none;
            font-weight: bold;
            font-size: 17px;
            margin-top: 22px;
        }

        .boton-facebook:hover {
            background: #0d5ec4;
        }

        /* CONTACTO */

        .contacto {
            background: #123d72;
            color: white;
        }

        .contacto h2 {
            color: white;
        }

        .contacto p {
            margin: 12px;
            font-size: 17px;
        }

        /* PIE DE PAGINA */

        footer {
            background: #092748;
            color: white;
            text-align: center;
            padding: 22px;
        }

        /* ADAPTACION A CELULARES */

        @media(max-width: 600px) {

            header h1 {
                font-size: 28px;
            }

            nav a {
                display: inline-block;
                margin: 8px;
            }

            .inicio {
                padding: 90px 15px;
            }

            .inicio h2 {
                font-size: 28px;
            }

            form {
                padding: 20px;
            }

        }

    </style>

</head>

<body>

    <!-- ENCABEZADO -->

    <header>

        <h1>HERRERÍA VÁZQUEZ 13</h1>

        <p>Calidad, diseño y resistencia</p>

    </header>


    <!-- MENU -->

    <nav>

        <a href="#inicio">Inicio</a>

        <a href="#trabajos">Trabajos</a>

        <a href="#nosotros">Nosotros</a>

        <a href="#cotizar">Cotizar</a>

        <a href="#contacto">Contacto</a>

    </nav>


    <!-- PORTADA -->

    <div class="inicio" id="inicio">

        <h2>Bienvenidos a Herrería Vázquez 13</h2>

        <p>
            Fabricamos trabajos de herrería
            con calidad y a tu medida.
        </p>

    </div>


    <!-- GALERIA DE TRABAJOS -->

    <section id="trabajos">

        <h2>Nuestros Trabajos</h2>

        <div class="galeria">

            <div class="trabajo">

                <img src="imagenes/porton.jpg"
                alt="Portones de herrería">

                <h3>Portones</h3>

            </div>


            <div class="trabajo">

                <img src="imagenes/protecciones.jpg"
                alt="Protecciones">

                <h3>Protecciones</h3>

            </div>


            <div class="trabajo">

                <img src="imagenes/barandales.jpg"
                alt="Barandales">

                <h3>Barandales</h3>

            </div>


            <div class="trabajo">

                <img src="imagenes/estructuras.jpg"
                alt="Estructuras metálicas">

                <h3>Estructuras metálicas</h3>

            </div>

        </div>

    </section>


    <!-- SOBRE NOSOTROS -->

    <section class="nosotros" id="nosotros">

        <h2>Sobre Nosotros</h2>

        <p>

            En Herrería Vázquez 13 nos dedicamos
            a fabricar trabajos de herrería con
            calidad, responsabilidad y excelentes
            acabados.

            Nuestro objetivo es ofrecer diseños
            resistentes, modernos y a la medida
            de cada cliente.

        </p>

    </section>


    <!-- FORMULARIO DE COTIZACION -->

    <section class="formulario" id="cotizar">

        <h2>Solicita tu cotización</h2>

        <p>
            Déjanos tus datos y cuéntanos
            qué trabajo necesitas.
        </p>


        <form onsubmit="enviarCotizacion(event)">

            <label>Nombre completo:</label>

            <input
                type="text"
                id="nombre"
                placeholder="Escribe tu nombre"
                required
            >


            <label>Teléfono:</label>

            <input
                type="tel"
                id="telefono"
                placeholder="Tu número de teléfono"
                required
            >


            <label>Tipo de diseño:</label>

            <select id="diseno" required>

                <option value="">
                    Selecciona un trabajo
                </option>

                <option>Portón</option>

                <option>Protecciones</option>

                <option>Barandales</option>

                <option>Puertas</option>

                <option>Ventanas</option>

                <option>Estructuras metálicas</option>

                <option>Escaleras</option>

                <option>Otro diseño</option>

            </select>


            <label>Describe tu proyecto:</label>

            <textarea
                id="descripcion"
                placeholder="Cuéntanos cómo quieres tu trabajo..."
            ></textarea>


            <button type="submit" class="boton">

                Enviar cotización por WhatsApp

            </button>

        </form>

    </section>


    <!-- WHATSAPP -->

    <section class="whatsapp">

        <h2>¡Cotiza con nosotros!</h2>

        <p>
            ¿Tienes un proyecto en mente?
            Envíanos un mensaje por WhatsApp.
        </p>

        <a
            href="https://wa.me/+5218122941496?text=Hola%2C%20quiero%20cotizar%20un%20trabajo%20de%20herreria."
            target="_blank"
            rel="noopener noreferrer"
            class="boton-whatsapp"
        >

            WhatsApp - Cotizar ahora

        </a>

    </section>


    <!-- FACEBOOK -->

    <section class="facebook">

        <h2>¡Visítanos en Facebook!</h2>

        <p>
            Conoce más de nuestros diseños,
            trabajos realizados y proyectos
            de herrería.
        </p>

        <a
            href="https://www.facebook.com/share/1A69brtHg6/?mibextid=wwXIfr"
            target="_blank"
            rel="noopener noreferrer"
            class="boton-facebook"
        >

            Visitar nuestra página de Facebook

        </a>

    </section>


    <!-- CONTACTO -->

    <section class="contacto" id="contacto">

        <h2>Herrería Vázquez 13</h2>

        <p>
            Calidad y confianza en cada trabajo.
        </p>

        <p>
            ¡Gracias por visitarnos!
        </p>

    </section>


    <!-- PIE DE PAGINA -->

    <footer>

        <p>
            © 2026 Herrería Vázquez 13
            - Todos los derechos reservados
        </p>

    </footer>


    <!-- FUNCION PARA ENVIAR DATOS A WHATSAPP -->

    <script>

        function enviarCotizacion(event) {

            event.preventDefault();

            let nombre =
            document.getElementById("nombre").value;

            let telefono =
            document.getElementById("telefono").value;

            let diseno =
            document.getElementById("diseno").value;

            let descripcion =
            document.getElementById("descripcion").value;


            let mensaje =
            "Hola, quiero cotizar un trabajo de herrería.\n\n" +

            "Nombre: " + nombre + "\n" +

            "Teléfono: " + telefono + "\n" +

            "Tipo de diseño: " + diseno + "\n" +

            "Descripción: " + descripcion;


            let numero = "+5218122941496";


            let url =
            "https://wa.me/" + +5218122941496 +
            "?text=" + encodeURIComponent(mensaje);


            window.open(url, "_blank");

        }

    </script>

</body>

</html>
