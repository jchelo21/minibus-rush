# Minibús Rush

Juego arcade 3D en el navegador, hecho con Three.js y WebGL. Maneja un minibús por las calles empinadas de La Paz, con el Illimani de fondo: recoge pasajeros, cobra pasajes y esquiva el tráfico. A medida que avanzas, la velocidad aumenta. Si chocas, termina la partida.

**Juega aquí:** [https://jchelo21.github.io/minibus-rush/](https://jchelo21.github.io/minibus-rush/)

![Minibús de Minibús Rush recorriendo una calle de La Paz junto a pasajeros, con el Illimani de fondo](og-preview.jpg)

## Cómo jugar

El minibús avanza solo y puedes cambiar entre tres carriles.

- **Tráfico y obstáculos:** esquiva autos, taxis, buses, carritos de vendedores, conos y baches.
- **Bocina:** haz que los peatones que cruzan la calle se aparten. Cada peatón que se aparta gracias a la bocina suma 15 puntos.
- **Pasajeros:** cada pasajero paga 2,5 Bs y suma 20 puntos.
- **Paradas:** cuando llevas seis pasajeros, ganas un bono de 50 puntos. Al dejarlos en la siguiente parada recibes 150 puntos adicionales y cambias de ruta: Sopocachi, Calacoto, Obrajes, El Alto y Miraflores.
- **Récord:** tu mejor puntaje se guarda en el navegador.

## Controles

- **Computadora:** flechas izquierda y derecha o **A** y **D** para cambiar de carril, **Espacio** para tocar la bocina, **Enter** para iniciar o reiniciar la partida y **P** para pausarla.
- **Celular:** desliza el dedo a la izquierda o a la derecha para cambiar de carril. Toca la pantalla o el botón **Bocina** para tocar la bocina.
- El botón de sonido permite activarlo o silenciarlo.

## Ejecutar en local

Sirve esta carpeta con un servidor web local, por ejemplo `python3 -m http.server 8000`, y abre `http://localhost:8000` en un navegador con WebGL. Three.js está incluido en la carpeta `vendor/`.

Este es un proyecto no oficial, inspirado en La Paz y su transporte público.
