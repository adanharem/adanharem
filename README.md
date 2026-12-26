# Hola, soy Adán 👋

**Desarrollador Full-Stack Junior** · Ingeniería en Sistemas Computacionales · Estado de México

Hago aplicaciones web de principio a fin: interfaz, servidor, base de datos y publicación. Me gustan sobre todo las que se sincronizan en tiempo real y las que usan 3D en el navegador.

**Busco mi primer puesto como desarrollador web o full-stack junior.**

[Portafolio](https://adanharem.github.io/) · [LinkedIn](https://linkedin.com/in/adan-zenea) · [Correo](mailto:adanharem21@gmail.com)

## Proyectos

<table>
  <tr>
    <td width="50%" valign="top">
      <a href="https://dulcehogar.stylecraft.website/"><img src="img/dulce-hogar.png" alt="Casita de jengibre en 3D decorada por dos jugadores"></a>
      <h3>Dulce Hogar</h3>
      <p>Juego 3D en el que dos personas decoran la misma casita de jengibre, cada una desde su dispositivo.</p>
      <p><sub>React · TypeScript · Three.js · PHP · MySQL</sub></p>
      <p><a href="https://dulcehogar.stylecraft.website/">Probar demo</a> · <a href="https://github.com/adanharem/dulce-hogar">Ver código</a></p>
    </td>
    <td width="50%" valign="top">
      <a href="https://stylecraft.website/"><img src="img/stylecraft.png" alt="Editor de playeras con vista 3D"></a>
      <h3>StyleCraft</h3>
      <p>Tienda de playeras personalizadas: las diseñas, las ves en 3D y pagas con Mercado Pago.</p>
      <p><sub>PHP · MySQL · Three.js · Mercado Pago</sub></p>
      <p><a href="https://stylecraft.website/">Probar demo</a> · <a href="https://github.com/adanharem/stylecraft">Ver código</a></p>
    </td>
  </tr>
  <tr>
    <td width="50%" valign="top">
      <a href="https://arenamilenium.stylecraft.website/"><img src="img/arena-milenium.png" alt="Tablero de un concurso con podio y marcador"></a>
      <h3>Arena Milenium</h3>
      <p>Concursos de preguntas en vivo con presentador, tablero proyectado y celulares. Trabajo freelance para Univer Milenium.</p>
      <p><sub>JavaScript · Firestore · Firebase Auth</sub></p>
      <p><a href="https://arenamilenium.stylecraft.website/">Ver sitio</a></p>
    </td>
    <td width="50%" valign="top">
      <a href="https://github.com/adanharem/restaurante-sabor"><img src="img/restaurante-sabor.png" alt="Tablero de pedidos de cocina en vivo"></a>
      <h3>Restaurante Sabor</h3>
      <p>Pedidos, mesas y cocina de un restaurante en tiempo real, con 63 pruebas automatizadas.</p>
      <p><sub>Java · Spring Boot · WebSocket · CockroachDB</sub></p>
      <p><a href="https://github.com/adanharem/restaurante-sabor">Ver código</a></p>
    </td>
  </tr>
</table>

### Cocinando en Movimiento

![Catálogo, comparador de paquetes y panel del negocio](img/cocinando-en-movimiento.png)

Dos apps Android para un [negocio de catering](https://cocinandoenmovimiento.com/), hechas en equipo: los clientes arman su evento y piden una cotización, y el negocio la recibe en su panel. Trabajé sobre todo en la app de clientes, donde hice el comparador de paquetes y el seguimiento de cotizaciones.

<sub>Kotlin · Jetpack Compose · Firebase</sub>

## Problemas que resolví

- **Tiempo real sin WebSockets.** El hosting de Dulce Hogar no los permite, así que cada jugador consulta la versión de la sala cada 850 ms y el servidor aplica los cambios en una transacción para que ninguno se pierda.
- **Pagos que avisan dos veces.** En StyleCraft, el ID del pago identifica al pedido: un segundo aviso no crea otro pedido ni descuenta inventario.
- **Precios alterados desde el navegador.** En StyleCraft y Restaurante Sabor, el servidor calcula el total e ignora el que recibe.

## Con qué trabajo

| Área | Tecnologías |
|---|---|
| Frontend | JavaScript, TypeScript, React, Three.js, Tailwind CSS |
| Backend | PHP, Java, Spring Boot, Spring Security |
| Datos | MySQL, CockroachDB, Firestore |
| Móvil | Kotlin, Jetpack Compose |
| Pruebas y despliegue | JUnit, Selenium, GitHub Actions, Apache, Linux |

También tengo un diplomado de 150 horas en Ciberseguridad y Ciberdefensa.
