# Smart Car

Programme embarqué d'une voiture radiocommandée, pilotée en Bluetooth depuis un smartphone. La carte est une STM32 Nucleo-L476RG, programmée en C++ avec le framework Arduino.

Projet réalisé en binôme en 1re année de BUT GEII (IUT de Toulouse, 2025-2026), pour la partie informatique embarquée de la SAÉ Smart Car. Le projet suit un cycle en V : cahier d'exigences, analyse fonctionnelle, conception de chaque fonction, puis tests unitaires à l'oscilloscope.

## Ce que fait le programme

Le smartphone affiche une interface [RemoteXY](https://remotexy.com) : un joystick, un bouton de klaxon et un bargraphe. La carte échange avec le téléphone par liaison bluetooth.

| Fonction | Rôle |
|---|---|
| `pwm_propulsion` | Commande le moteur en PWM, en marche avant ou arrière, proportionnellement au joystick.
| `gestion_buzzer` | Radar de recul sonore : 2 bips par seconde à moyenne distance, 4 bips par seconde quand l'obstacle est près, silence quand il est loin. | 
| `gestion_bargraphe` | Convertit la tension batterie en pourcentage de 0 à 100 % affiché sur le smartphone. |

## Mesures

Sortie de commande du buzzer, relevée à l'oscilloscope (voie 2).

Obstacle à moyenne distance, 2 Hz :

![Signal du buzzer à 2 Hz](docs/buzzer-zone-moyenne-2hz.png)

Obstacle près, 4 Hz :

![Signal du buzzer à 4 Hz](docs/buzzer-zone-pres-4hz.png)

