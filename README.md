<!DOCTYPE html>
<html lang="es">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Hoja de Vida - Edwin Alfonzo</title>
    <style>
        :root {
            --primary-color: #0078D4; /* Azul estilo Microsoft/Azure */
            --text-color: #333;
            --bg-color: #f4f7f6;
            --container-bg: #ffffff;
        }
        
        body {
            font-family: 'Segoe UI', Tahoma, Geneva, Verdana, sans-serif;
            line-height: 1.6;
            color: var(--text-color);
            background-color: var(--bg-color);
            margin: 0;
            padding: 20px;
        }

        .container {
            max-width: 800px;
            margin: auto;
            background: var(--container-bg);
            padding: 40px;
            border-radius: 8px;
            box-shadow: 0 4px 6px rgba(0,0,0,0.1);
        }

        header {
            text-align: center;
            border-bottom: 2px solid var(--primary-color);
            padding-bottom: 20px;
            margin-bottom: 20px;
        }

        h1 {
            margin: 0;
            color: var(--primary-color);
            font-size: 2.5em;
        }

        .subtitle {
            font-size: 1.2em;
            color: #555;
            margin-top: 5px;
        }

        .contact-info {
            display: flex;
            justify-content: center;
            gap: 15px;
            flex-wrap: wrap;
            margin-top: 10px;
            font-size: 0.9em;
        }

        .contact-info a {
            color: var(--primary-color);
            text-decoration: none;
        }

        .contact-info a:hover {
            text-decoration: underline;
        }

        h2 {
            color: var(--primary-color);
            border-bottom: 1px solid #ddd;
            padding-bottom: 5px;
            margin-top: 30px;
        }

        .job-title {
            font-weight: bold;
            font-size: 1.1em;
            margin-bottom: 2px;
        }

        .job-date {
            font-style: italic;
            color: #666;
            font-size: 0.9em;
            margin-bottom: 10px;
        }

        ul {
            padding-left: 20px;
        }

        li {
            margin-bottom: 8px;
        }

        table {
            width: 100%;
            border-collapse: collapse;
            margin-top: 15px;
        }

        th, td {
            text-align: left;
            padding: 10px;
            border-bottom: 1px solid #ddd;
        }

        th {
            background-color: #f9f9f9;
            color: var(--primary-color);
        }

        @media (max-width: 600px) {
            .container {
                padding: 20px;
            }
        }
    </style>
</head>
<body>

    <div class="container">
        <header>
            <h1>Edwin Alfonzo</h1>
            <div class="subtitle">Software Developer | Power Platform & AI Enthusiast</div>
            <div class="contact-info">
                <span>Bogotá, Colombia</span>
                <span>|</span>
                <a href="mailto:exeedward@gmail.com">exeedward@gmail.com</a>
                <span>|</span>
                <span>324 628 9814</span>
                <span>|</span>
                <a href="#">LinkedIn</a>
                <span>|</span>
                <a href="#">GitHub</a>
            </div>
        </header>

        <section>
            <h2>Perfil Profesional</h2>
            <p>Desarrollador de software apasionado por la tecnología y la innovación. Con más de 3 años de experiencia transformando procesos manuales en soluciones digitales eficientes. Actualmente lidero implementaciones Low-Code integradas con Azure, mientras avanzo en mi carrera hacia el desarrollo Fullstack con React. Usuario activo de herramientas de IA Generativa para potenciar el ciclo de desarrollo. Busco un entorno retador donde pueda aportar mi disciplina y curiosidad técnica.</p>
        </section>

        <section>
            <h2>Habilidades Técnicas</h2>
            <ul>
                <li><strong>Desarrollo & Low-Code:</strong> Power Platform (Expert), Power Automate Flows, JavaScript (ES6), React.js (Learning).</li>
                <li><strong>Cloud & Datos:</strong> Azure Integration.</li>
                <li><strong>Metodologías & Herramientas:</strong> Git/Scrum Agile, AI & Prompt Engineering.</li>
            </ul>
        </section>

        <section>
            <h2>Experiencia Profesional</h2>
            
            <div class="job">
                <div class="job-title">Líder Técnico de Desarrollo | ARSA BI - Bogotá</div>
                <div class="job-date">Enero 2024 - 20 de marzo de 2026</div>
                <ul>
                    <li>Liderazgo de escuadrón técnico enfocado en automatización de procesos de negocio.</li>
                    <li>Integración de servicios de Azure Logic Apps y bases de datos SQL con interfaces modernas en Power Apps.</li>
                    <li>Uso de herramientas de IA para optimización de lógica y documentación de código.</li>
                    <li>Gestión de entregables bajo metodologías ágiles y trato directo con cliente.</li>
                </ul>
            </div>

            <div class="job">
                <div class="job-title">Desarrollador Junior Power Platform | ARSA BI - Bogotá</div>
                <div class="job-date">2021 - 2023</div>
                <ul>
                    <li>Desarrollo de aplicaciones empresariales y flujos de trabajo automatizados.</li>
                    <li>Diseño de dashboards analíticos en Power BI para visualización de KPIs.</li>
                    <li>Soporte y mantenimiento de bases de datos en ecosistema Microsoft 365.</li>
                </ul>
            </div>
        </section>

        <section>
            <h2>Proyectos Destacados</h2>
            <ul>
                <li><strong>Automatización Inteligente de Facturas:</strong> Sistema autónomo que procesa facturación entrante via correo electrónico, extrayendo datos clave y actualizando el ERP sin intervención humana, ahorrando +15h semanales al equipo.</li>
                <li><strong>Gestión de Tareas (React.js App):</strong> Desarrollo de una Single Page Application (SPA) implementando Hooks modernos, consumo de APIs y gestión de estado. Código optimizado aplicando patrones limpios.</li>
            </ul>
        </section>

        <section>
            <h2>Educación e Idiomas</h2>
            <table>
                <thead>
                    <tr>
                        <th>Programa / Idioma</th>
                        <th>Institución / Nivel</th>
                        <th>Fecha / Estado</th>
                    </tr>
                </thead>
                <tbody>
                    <tr>
                        <td><strong>Ingeniería de Software</strong></td>
                        <td>Corp. Universitaria Iberoamericana</td>
                        <td>2do Semestre - Actualidad</td>
                    </tr>
                    <tr>
                        <td><strong>Bachiller Académico</strong></td>
                        <td>Colegio Bosa Nova</td>
                        <td>2020</td>
                    </tr>
                    <tr>
                        <td><strong>Español</strong></td>
                        <td>Nativo</td>
                        <td>N/A</td>
                    </tr>
                    <tr>
                        <td><strong>Inglés</strong></td>
                        <td>Técnico (Lectura/Doc)</td>
                        <td>N/A</td>
                    </tr>
                </tbody>
            </table>
        </section>
    </div>

</body>
</html>
