.. note::

    ¡Hola! Bienvenido a la Comunidad de Entusiastas de Raspberry Pi, Arduino y ESP32 de SunFounder en Facebook. Sumérgete más a fondo en Raspberry Pi, Arduino y ESP32 junto a otros apasionados.

    **¿Por qué unirte?**

    - **Soporte de Expertos**: Resuelve problemas postventa y supera desafíos técnicos con la ayuda de nuestra comunidad y equipo.
    - **Aprender y Compartir**: Intercambia consejos y tutoriales para mejorar tus habilidades.
    - **Avances Exclusivos**: Accede de forma anticipada a anuncios de nuevos productos y vistas previas exclusivas.
    - **Descuentos Especiales**: Aprovecha descuentos exclusivos en nuestros productos más recientes.
    - **Promociones y Sorteos Festivos**: Participa en sorteos y promociones durante las festividades.

    👉 ¿Listo para explorar y crear con nosotros? ¡Haz clic en [|link_sf_facebook|] y únete hoy mismo!

.. _product_overview:

Descripción General del Producto
==================================

Descripción del Producto
--------------------------

PiDog es un kit de desarrollo de robótica con IA programable de cuerpo cuadrúpedo basado en la plataforma Raspberry Pi, diseñado para creadores, desarrolladores, ingenieros, educadores y estudiantes avanzados de tecnología de 16 años o más.

Con una estructura mecánica de aleación de aluminio, 12 servomotores de engranajes metálicos, una placa de expansión Robot HAT, un módulo de cámara, un sensor ultrasónico de distancia, un sensor de dirección de sonido, un IMU de 6 DOF, sensores táctiles dobles y una placa de luz RGB programable, PiDog ofrece una plataforma ampliable para la ingeniería robótica y el desarrollo de sistemas embebidos.


.. image:: img/pidog_intro.png
   :width: 700
   :align: center
   :alt: Componentes de PiDog etiquetados: sensor ultrasónico de distancia, módulo de cámara de 5 MP, 12 servos de engranajes metálicos, placa de luz RGB de 11 canales, Robot HAT y chasis de aleación de aluminio.

Mediante la programación en Python y bibliotecas de software configurables, los usuarios pueden explorar el control de movimiento cuadrúpedo, la visión por computadora, la integración de sensores, el reconocimiento de voz, la síntesis de voz, la integración de grandes modelos de lenguaje y el desarrollo de agentes de IA. PiDog también admite interacción de voz programable y comportamientos robóticos biomiméticos.

Los usuarios deben ensamblar la estructura mecánica, instalar una Raspberry Pi adquirida por separado, configurar el sistema operativo, calibrar los servomotores y establecer el entorno de desarrollo de software necesario antes de operar el robot.

PiDog está destinado al desarrollo de robótica, la educación técnica, la experimentación con IA y aplicaciones de ingeniería. Para obtener asistencia técnica, escribe a service@sunfounder.com.

Usuarios Previstos y Uso Previsto
-----------------------------------

**Edad Recomendada: 16 Años o Más**

PiDog está destinado a creadores, desarrolladores, ingenieros, educadores, entusiastas de la robótica y estudiantes avanzados de tecnología de 16 años o más.

Está diseñado para:

* Ingeniería robótica y control de movimiento
* Programación en Python y desarrollo de software
* Sistemas embebidos e integración de hardware electrónico
* Visión por computadora y procesamiento de datos de sensores
* Inteligencia artificial e integración de grandes modelos de lenguaje
* Desarrollo de agentes de IA y control robótico inteligente
* Educación técnica avanzada y experimentación

El kit requiere ensamblaje mecánico, conexiones electrónicas, instalación del sistema operativo, configuración de software y calibración de hardware.

Se requiere una computadora de placa única Raspberry Pi, que no está incluida.

PiDog no está destinado al uso por parte de niños menores de 14 años.


Configuración del Producto tal como se Suministra
---------------------------------------------------

PiDog se suministra como un kit de desarrollo de robótica sin ensamblar y contiene componentes mecánicos, módulos electrónicos, servomotores, sensores, cables y accesorios de ensamblaje.

La computadora de placa única Raspberry Pi, la tarjeta microSD y el adaptador de corriente externo deben prepararse por separado.

Los usuarios deben completar el ensamblaje mecánico, la instalación de hardware, la configuración del sistema operativo, la instalación de software y los procedimientos de calibración de servos aplicables antes de operar el robot.

Las aplicaciones de IA requieren software adicional y la configuración de modelos o servicios, según el proyecto seleccionado.


.. image:: img/pidog_package.jpg
   :width: 700
   :align: center
   :alt: Contenido del kit PiDog sin ensamblar: piezas de aleación de aluminio, servomotores, módulos electrónicos, cables y accesorios de ensamblaje.

Especificaciones Técnicas del Producto
----------------------------------------

.. list-table::
    :header-rows: 1
    :widths: 35 65

    * - Parámetro
      - Especificación
    * - Tipo de Producto
      - Kit de Desarrollo de Robótica con IA Programable
    * - Edad Recomendada
      - 16+
    * - Estructura Mecánica
      - Aleación de Aluminio
    * - Configuración del Robot
      - Plataforma Robótica Cuadrúpeda
    * - Actuadores
      - 12 Servomotores de Engranajes Metálicos
    * - Plataforma de Cómputo
      - Raspberry Pi (No Incluida)
    * - Placa de Expansión
      - SunFounder Robot HAT
    * - Lenguaje de Programación
      - Python
    * - Sistema Operativo
      - Raspberry Pi OS (64 bits)
    * - Visión por Computadora
      - Procesamiento de Imágenes Basado en Cámara
    * - Detección de Movimiento
      - IMU de 6 DOF
    * - Detección de Distancia
      - Sensor Ultrasónico
    * - Detección Acústica
      - Sensor de Dirección de Sonido
    * - Entrada Táctil
      - Sensores Táctiles Dobles
    * - Integración de IA
      - LLMs Locales y en Línea Configurables
    * - Integración de Agentes de IA
      - OpenClaw
    * - Ensamblaje Requerido
      - Sí
    * - Configuración de Software Requerida
      - Sí



Flujo de Trabajo de Desarrollo Robótico
-----------------------------------------

El siguiente flujo de trabajo resume el proceso de desarrollo para la plataforma PiDog.

.. image:: img/pidog_development_workflow.png
    :width: 760
    :align: center
    :alt: Flujo de trabajo de desarrollo robótico de PiDog: ensamblaje mecánico, instalación de Raspberry Pi, configuración de Linux y de la red, instalación de software y bibliotecas, calibración de servos y prueba de hardware, y desarrollo de aplicaciones de robótica e IA.

#. **Ensamblaje Mecánico** — Ensambla la estructura mecánica e instala los módulos electrónicos.
#. **Instalación de Raspberry Pi** — Instala la placa Raspberry Pi adquirida por separado.
#. **Configuración de Linux y de la Red** — Instala el sistema operativo y configura la conectividad de red.
#. **Instalación de Software y Bibliotecas** — Configura el entorno de desarrollo de Python e instala las bibliotecas necesarias.
#. **Calibración de Servos y Prueba de Hardware** — Calibra los servomotores y verifica las funciones del hardware.
#. **Desarrollo de Aplicaciones de Robótica e IA** — Desarrolla programas de robótica, visión por computadora, LLM y aplicaciones de agentes de IA.

La secuencia exacta de ensamblaje y calibración sigue el flujo de trabajo real de V1/V2.
